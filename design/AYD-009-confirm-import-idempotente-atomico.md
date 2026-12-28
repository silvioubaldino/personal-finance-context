---
id: AYD-009
type: design
title: Confirm do import idempotente e atômico (fatura e extrato)
status: draft
created: 2026-12-28
updated: 2026-12-28
owner: Silvio Ubaldino
affects: [api]
parents: [REQ-001]
children: [SPEC-016@api]
related: [AYD-004, AYD-006, AYD-007, AYD-008, AYD-010, AYD-011, AYD-012, AYD-013, GLO]
tags: [invoice, statement, import, idempotency, concurrency]
superseded_by: null
---

# AYD-009: Confirm do import idempotente e atômico

> Origem: **U-128**. Altera o AYD-004 (§"Atomicidade da persistência" e §"Contrato" do
> `confirm-invoice`). Performance do mesmo caminho: AYD-010. O que o cliente faz depois de um
> timeout: AYD-012.

## Objetivo

Atende **RF-07** (importar com deduplicação). Confirmar o mesmo import duas ou mais vezes, em
sequência ou em paralelo, tem que dar o mesmo resultado de confirmar uma vez, e o total da
`Invoice` tem que ser sempre a soma dos itens.

**Evidência (prod, 28/12/2026):** PDF com 84 linhas, fatura com 245 itens, depois de reenvios
enquanto o confirm anterior ainda rodava.

## Causa (conferida no código da api)

| # | Defeito | Onde |
|---|---|---|
| 1 | Os hashes existentes são lidos **uma vez**, no início. Requests paralelos não se enxergam | `statement_usecase.go:683` |
| 2 | O índice `idx_movements_idempotency_hash` **não é único**: o banco aceita a duplicata | migration `027` |
| 3 | Cada item (ou série) tem a própria transação. Um abort no meio devolve erro e mantém o que já entrou | `statement_usecase.go:1050` |
| 4 | O total da fatura é gravado como `valor lido antes da transação + delta`. Dois requests leem o mesmo valor e um apaga a soma do outro (*lost update*) | `statement_usecase.go:1085` |
| 5 | O limite usa `credit_limit + delta` no SQL e acumula **todas** as duplicatas, então fatura e limite divergem entre si | `creditcard_repository.go`, `UpdateLimitDelta` |

**Além da issue:**

- `InvoiceRepository.UpdateAmount` lê a linha e regrava **a linha inteira** (`Save`). O defeito 4
  existe em todo caminho que muda o total: lançamento manual, edição, exclusão e sobra de
  quitação. E uma escrita de total pode desfazer um `is_paid` gravado no meio tempo.
- **O `/statements/confirm` (extrato) tem o mesmo problema.** Lê os hashes uma vez, grava linha a
  linha e atualiza o `Balance` da `Wallet` com valor lido **fora** da transação + delta
  (`withBalance`). Duplica item e erra saldo.
- No extrato, linha vinculada a recorrência é gravada **sem olhar o hash** (`Confirm`, caminho
  `RecurrenceID`). Uma linha já importada como avulsa e reenviada com vínculo grava o mesmo hash em
  dois lançamentos: duplica hoje e, com o índice único, derrubaria o import inteiro.
- Duas compras parceladas **idênticas** no mesmo documento: o ordinal que diferencia linhas iguais
  só entra no hash da primeira parcela da série. As demais parcelas da segunda compra colidem com
  as da primeira e são puladas.

## Repos afetados e papéis

| Repo | Papel nesta feature | SPEC gerada |
|------|---------------------|-------------|
| api | Confirm em transação única, serializado por conta; total e saldo por delta no banco; índice único; limpeza das duplicatas. Vale também para o import do MCP (AYD-008, F5) | SPEC-016@api |

Web e mobile não mudam neste AYD; o tratamento do novo erro `409` está no AYD-012.

## Decisões de design

| # | Decisão | Por quê |
|---|---|---|
| 1 | **A unidade é o request inteiro.** Uma transação grava itens, faturas criadas, totais, limite e saldo. Falha inesperada desfaz tudo e devolve erro. | Revisa o AYD-004, que tinha granularidade por item. O parcial silencioso é a origem do defeito 3; o MCP já funciona assim. |
| 2 | **Recusa previsível de linha não derruba o import.** Data inválida ou parcela que cai numa fatura futura já paga são apuradas **antes** da gravação e saem em `errors` + `skipped`; o resto entra. Fatura **alvo** já paga continua recusando o request inteiro (`422`), sem gravar nada. | O usuário sabe o que ficou de fora e o reenvio é seguro. |
| 3 | **Um import por vez em cada conta.** O confirm pega um lock transacional por (`user_id`, `credit_card_id`) ou (`user_id`, `wallet_id`) e **só depois** lê os hashes. O segundo request espera, encontra tudo gravado e devolve `created: 0`. | Fecha a corrida sem chave nova no contrato e sem mudar cliente. Lock transacional funciona com pooler de conexões e se solta sozinho em falha. |
| 4 | **Espera limitada a 10 s.** Passou disso, `409 import_in_progress`, sem gravar nada. | Não segura conexão nem deixa o usuário no escuro. |
| 5 | **Total, limite e saldo só mudam por delta no banco** (`amount = amount + :delta`), atualizando só a coluna. Vale para **todos** os caminhos que mexem em `Invoice.amount` e `Wallet.balance`, não só o import. | Corrigir só o import deixaria o lançamento manual feito durante um import apagar a soma dele. |
| 6 | **A fatura é travada e revalidada na transação** (`is_paid`) antes de receber itens. | Sem isso, uma quitação simultânea receberia itens depois de paga. |
| 7 | **Índice único parcial em (`user_id`, `idempotency_hash`)**, criado só depois da limpeza. | Rede de segurança: se o lock falhar, o banco recusa. Não substitui o lock, porque violar o índice abortaria o import inteiro. |
| 8 | **O ordinal da linha passa a compor o hash de todas as parcelas da série.** Séries de ordinal 1 mantêm o hash atual. | Sem isso, o índice único transformaria a colisão de compras idênticas em erro. |

**Descartado:**

- `Idempotency-Key` enviada pelo cliente: não cobre app antigo, nem reabrir o arquivo e importar
  de novo. O hash por linha já identifica o conteúdo.
- Recalcular `amount = Σ itens` a cada confirm: mudaria em silêncio faturas antigas já divergentes.
  O recálculo fica na limpeza, com relatório.

## Contratos (fonte da verdade)

Requests **inalterados**. `POST /v2/statements/confirm-invoice` e `POST /v2/statements/confirm`:

```jsonc
// 200
{
  "created": 80,
  "skipped": 4,
  "already_imported": 3,          // (novo) parte de `skipped` que já existia pelo hash
  "invoice_payments_created": 0,
  "errors": ["..."]               // linhas recusadas antes da gravação
}
```

| Status | `error.type` | Quando | Gravou algo? |
|---|---|---|---|
| `200` | — | Import aplicado, ou nada a aplicar (`created: 0`) | Sim, o que está em `created` |
| `409` | `import_in_progress` *(novo)* | Outro import da mesma conta não terminou em 10 s | Não |
| `4xx` | os já existentes | Pré-condição falhou | Não |
| `5xx` | — | Falha inesperada | Não, tudo desfeito |

**Garantia para os clientes:** reenviar o mesmo payload é sempre seguro. Resposta HTTP de erro
**emitida pela api** significa que nada foi gravado; timeout, queda de rede e `502`/`504` do proxy
não dizem nada sobre o resultado.

`skipped` mantém o sentido atual (inclui itens marcados, séries vinculadas e duplicatas).
`already_imported` conta pela mesma régua: série já importada soma as parcelas restantes.

**Extrato, regras próprias:**

- A checagem do hash vem **antes de todos os caminhos**, inclusive o de recorrência: linha já
  importada é pulada e conta em `already_imported`.
- Linha com `invoice_payment` (AYD-007) entra na mesma transação do import. Recusa por regra
  segue em `errors`, como hoje.
- Limite mensal do plano `free`: entram as linhas até o teto e as demais saem em `errors`, como
  hoje. É recusa previsível, não falha.

**MCP (AYD-008):** o lock é pego antes de calcular o que já existe, na prévia e no
`confirm_write`. `import_in_progress` vira `conflict`. O resto do contrato não muda.

## Modelo de domínio afetado

Nenhuma entidade nova. Invariantes de aceite:

- no máximo um `Movement` por (`user_id`, `idempotency_hash`);
- `Invoice.amount` = soma dos itens da fatura, inclusive a sobra de quitação parcial, também sob
  concorrência;
- o efeito do import em `CreditCard.credit_limit` = soma dos itens criados + deltas dos vínculos.

## Duplicatas já existentes

O índice único não sobe enquanto houver duplicata. Ordem obrigatória:

1. **Publicar** as decisões 1 a 6 e 8, para parar de criar duplicata.
2. **Relatório** (só leitura): grupos com mesmo (`user_id`, `idempotency_hash`), faturas, cartões
   e carteiras afetados, e a diferença de total, limite e saldo.
3. **Aprovação do Neto** sobre o relatório. Nada é apagado antes disso.
4. **Limpeza**, com cópia das linhas removidas numa tabela de backup:

| Situação do grupo | Tratamento proposto |
|---|---|
| Cópias idênticas, em fatura aberta ou carteira | Mantém a mais antiga e remove as outras |
| Alguma cópia editada pelo usuário | Não remove. Mantém o hash na mais antiga e zera o das outras |
| Item em fatura já paga | Não remove. Mesmo tratamento, e sai no relatório |

5. **Recalcular** `Invoice.amount` pela soma dos itens nas faturas abertas afetadas.
6. **Limite e saldo:** corrigir só com aprovação caso a caso (ver Q1).
7. **Criar o índice único**, sem bloquear escrita na tabela.

## Fluxo

```mermaid
sequenceDiagram
  participant C as Cliente
  participant A as API
  participant DB as Database

  C->>A: confirm-invoice (1º envio)
  A->>DB: BEGIN + lock (user, cartão)
  C->>A: confirm-invoice (2º envio, mesmo arquivo)
  A->>DB: BEGIN + espera o lock
  A->>DB: lê hashes, grava itens, soma deltas, COMMIT
  A-->>C: 200 created 80
  Note over A,DB: 2º envio recebe o lock e só então lê os hashes
  A-->>C: 200 created 0, already_imported 80
```

## Critérios de aceite

```gherkin
Cenário: confirms simultâneos do mesmo arquivo
  Dado uma fatura de 84 linhas ainda não importada
  Quando 5 confirms iguais chegam ao mesmo tempo
  Então cada linha existe uma única vez
  E o total da fatura é a soma dos itens
  E o limite do cartão foi consumido uma única vez

Cenário: falha no meio da gravação
  Quando a gravação falha depois de parte das linhas
  Então nenhum item, total, limite ou fatura nova é persistido
  E reenviar o mesmo payload importa tudo

Cenário: lançamento manual durante o import
  Dado um import em andamento no cartão
  Quando o usuário lança uma compra na mesma fatura
  Então o total inclui o import e a compra

Cenário: extrato reenviado em paralelo
  Quando 2 confirms do mesmo extrato chegam ao mesmo tempo
  Então cada linha existe uma única vez e o saldo da carteira muda uma única vez

Cenário: linha já importada reenviada com vínculo de recorrência
  Dado uma linha do extrato já importada como lançamento avulso
  Quando ela é reenviada com recurrence_id
  Então ela é pulada e nenhum lançamento é criado ou alterado

Cenário: duas compras parceladas idênticas no mesmo documento
  Então as duas séries são criadas completas
```

## Plano faseado

| Fase | Entrega | Depende de |
|---|---|---|
| 1 | Decisões 1 a 6 e 8 em fatura, extrato e MCP; `already_imported`; `409` | sai junto com o AYD-010 |
| 2 | Relatório e limpeza das duplicatas | 1 e aprovação do Neto |
| 3 | Índice único | 2 |

A fase 1 e a gravação em lote do AYD-010 mexem no mesmo código. Uma transação única com a gravação
linha a linha atual seguraria o lock por minutos, então **as duas saem na mesma entrega**.

## Riscos e mitigações

| Risco | Mitigação |
|---|---|
| Transação longa segurando fatura e cartão | Gravação em lote (AYD-010) |
| Deadlock entre import e lançamento manual | Ordem fixa: lock da conta, faturas por ID, cartão ou carteira |
| Limpeza remove item legítimo | Só remove cópia idêntica com o mesmo hash; relatório, aprovação e backup |
| A IA lê a mesma linha de forma diferente em outro upload e o hash muda | Fora do alcance do hash. O reenvio do **mesmo payload** é seguro; para novo upload, o AYD-012 orienta conferir antes |

## Decisões relacionadas

- **AYD-004:** §"Atomicidade da persistência" passa a apontar para cá.
- **AYD-007 e AYD-008:** contratos mantidos; o import do MCP herda o lock.
- **Nenhum ADR aplicável:** não há serviço nem integração nova.

## Fora de escopo / questões em aberto

- [ ] **Q1: limite dos cartões afetados.** `credit_limit` guarda o limite **disponível** e aceita
      edição manual. Quem já corrigiu na mão ficaria com limite a mais se a limpeza devolvesse o
      valor das duplicatas. Recomendação: listar no relatório e decidir cartão a cartão.
- [ ] **Q2: duas faturas para o mesmo período.** Lançamento manual e import simultâneos ainda podem
      criar a mesma fatura duas vezes, porque só o import pega o lock. Avaliar unicidade por cartão
      e período numa issue própria.
