---
id: AYD-014
type: design
title: Dinheiro em centavos inteiros
status: draft
created: 2026-12-28
updated: 2026-12-29
owner: Silvio Ubaldino
affects: [api, web, mobile]
parents: [REQ-001]
children: [SPEC-020@api, SPEC-013@web, SPEC-014@mobile]
related: [AYD-003, AYD-004, AYD-005, AYD-007, AYD-008, AYD-009, AYD-013, GLO]
tags: [money, contract, migration, mcp]
superseded_by: null
---

# AYD-014: Dinheiro em centavos inteiros

> Mesma regra do CRMaster (`D-009` do `crmaster-context`): dinheiro é inteiro em centavos, com o
> sufixo `_cents` no nome do campo. Lá o sistema nasceu assim; aqui há dados e clientes em produção.
> Por isso a mudança é **aditiva**: os campos atuais continuam iguais e ganham um par `_cents`.
> `AYD-005` aqui vale para os dois docs com esse ID: planejamentos e transferência interna.

## Objetivo

Atende **RNF-05**. Nenhum valor com mais de 2 casas (`3367.5800000000004`) sai da api, em nenhum
cliente, e api, web e mobile calculam o mesmo centavo. Apps já instalados continuam funcionando.

## Causa

O valor é ponto flutuante de ponta a ponta, e `0,1` não existe em binário. Cada soma acumula resíduo.

| Onde | Hoje |
|---|---|
| Banco | `double precision` em `movements`, `recurrent_movements`, `wallets`, `invoices`, `credit_cards`, `estimate_categories` e `estimate_sub_categories` |
| api | `float64`. Saldo, fatura e limite são atualizados por soma no banco (`balance + delta`), então o resíduo **fica gravado** e cresce |
| web | Estado em reais. Cada tela arredonda à sua maneira (`Math.round(x * 100)`, `toFixed`) |
| mobile | Os campos de valor já usam centavos, mas convertem para reais ao enviar e ao receber |
| MCP | Arredonda na saída (`money()`), o que esconde o problema sem corrigir a origem |

Numa simulação de 2.000 somas seguidas de valores com 2 casas, 1.791 resultados saíram com casas a
mais. Arredondar só na resposta não basta: o dado gravado continuaria errado.

## Repos afetados e papéis

| Repo | Papel nesta feature | SPEC gerada |
|------|---------------------|-------------|
| api | Banco, cálculo e contrato em centavos; mantém os campos atuais; MCP e `Agent` seguem em reais, na borda | SPEC-020@api (fases 1 e 2) |
| web | Lê e envia `_cents`; estado e cálculo em centavos; só a formatação divide por 100 | SPEC-013@web (fase 3) |
| mobile | Idem web; invalida o cache persistido | SPEC-014@mobile (fase 3) |

## Decisões de design

| # | Decisão | Por quê |
|---|---|---|
| 1 | **Centavos em todo lugar:** `BIGINT` no banco, `int64` na api, `integer` no contrato, sufixo `_cents`. | Soma de inteiro é exata. O sufixo evita ler centavos como reais, um erro de 100×. |
| 2 | **Contrato aditivo.** Cada campo de dinheiro ganha um par `_cents`; o campo atual continua, calculado a partir dos centavos. | App instalado não se atualiza sozinho. Ele também deixa de receber casas a mais, sem update. |
| 3 | **Sem data para remover os campos atuais.** Remover exige outro AYD. | Manter custa pouco; remover quebra versões antigas do mobile. |
| 4 | **Sem rota `/v3` nem header de versão.** | O par de campos resolve sem duplicar rotas nem criar dois modos de resposta. |
| 5 | **MCP e `Agent` continuam em reais**, com até 2 casas, calculados a partir dos centavos. | Quem lê é um modelo de linguagem: `4590` pode virar "R$ 4.590,00". Schema, instruções e conexões atuais não mudam. |
| 6 | **Banco em duas etapas**, com as colunas antigas e novas sincronizadas por trigger até o fim da transição. | Versão antiga e nova da api convivem no deploy, no rollback e entre os serviços `api` e `api-mcp`. |
| 7 | **Migrar não recalcula saldo.** Cada valor gravado é arredondado sozinho. | Recalcular mudaria saldos que o usuário já conferiu. |
| 8 | **Percentual e razão não mudam** (`percentage`, `progress`, `confidence`). | Não são dinheiro. |

### Regra de arredondamento

Uma só, em toda conversão e divisão: **ao centavo mais próximo, com meio centavo se afastando do
zero** (`10.005` → `1001`; `-10.005` → `-1001`). A entrada decimal é arredondada pelo valor
**escrito**, não pelo `float64`, que leria `1.005` como `1.00499…`. Some e subtraia direto em
centavos; arredonde só ao dividir.

## Contratos (fonte da verdade)

### Resposta

Todo campo de dinheiro sai em par, nas rotas `/v2` **e nas legadas** (o web ainda usa `/movements`,
`/wallets`, `/estimate` e `/balance`):

```jsonc
{ "amount": -45.9, "amount_cents": -4590 }   // amount = amount_cents / 100
```

- `_cents` é inteiro, com o mesmo sinal, a mesma obrigatoriedade e o mesmo `null` do campo atual. Campo omitido omite o par.
- `_cents` é a fonte; o campo atual é sempre `_cents / 100`, com no máximo 2 casas.

| Recurso | Campos que ganham o par |
|---|---|
| `Movement`, `RecurrentMovement`, `InternalTransfer` (as duas pontas) | `amount` |
| `Wallet` | `balance`, `initial_balance` |
| `CreditCard` | `credit_limit` |
| `Invoice` | `amount`, `advance_paid_amount`, `remaining_amount`, `advance_payments[].amount` |
| `Estimate` (categoria e subcategoria) | `amount` |
| `/balance/estimate/period` | `expense`, `income`, `period_balance` |
| `/v2/estimate/summary` | `budgeted`, `realized`, `realized_paid`, `consolidated`, `result`, `period_balance` |
| `/v2/dashboard/summary` | `income`, `expense`, `net`, `budgeted`, `realized`, `total`, `amount`, `total_income`, `total_expense` |
| `/v2/statements/extract` | `movements[].amount`, `invoice_meta.total_amount`, `installment_match.amount`, `invoice_payment_match.remaining_amount` |
| `warnings[]` do import com valor | `expected`, `detected` (continuam string, `"35.90"`; o par é inteiro) |

`income` e `expense` só ganham o par quando são número. No `summary` de planejamentos eles também
são nomes de objeto, e ali o par fica nos campos de dentro.

### Requisição

Onde hoje se envia `amount`, `initial_balance` ou `credit_limit`, passa a valer também o par:

| Enviado | Resultado |
|---|---|
| Só `_cents` | Vale `_cents` |
| Só o campo atual | Convertido pela regra de arredondamento; nunca recusado por ter mais de 2 casas |
| Os dois, com o mesmo valor em centavos | Aceito |
| Os dois, com valores diferentes | `400`, sem gravar nada |
| `_cents` com fração, string ou fora de ±(2^53 − 1) | `400` |

- `_cents` segue as regras do campo atual: obrigatoriedade, sinal e **zero**. Num `PUT` em que
  `amount: 0` significa "não alterar", `amount_cents: 0` também significa.
- Clientes novos enviam **só** `_cents`.

### O que não muda

- **MCP (AYD-008):** nomes, schemas, tools, instruções e textos. `amount` com mais de 2 casas segue
  recusado. Prévia criada antes do deploy continua confirmável (`args` e snapshots seguem em reais),
  e o histórico da "Atividade da IA" não é migrado.
- **Hash de idempotência do import (AYD-004, AYD-009):** o texto que entra no hash continua com o
  valor em 2 casas (`-45.90`), agora montado a partir dos centavos. Para valores com até 2 casas, o
  hash é o mesmo de hoje. Se mudasse, reimportar um arquivo antigo duplicaria tudo.
- **Tolerâncias do import**, agora exatas: 1 centavo no total da fatura, 5 centavos no vínculo de
  parcela, inclusive nos dois casos.
- **Extração por IA:** o modelo devolve reais e a api converte na entrada.
- **`GET /me/export`:** segue só em reais, sem o par, com no máximo 2 casas.
- **Parcelamento no MCP:** R$ 100,00 em 3x segue virando 3 × R$ 33,33, com o aviso atual.

## Modelo de domínio afetado

Nenhuma entidade nova. Colunas novas, todas `BIGINT`:

| Tabela | Colunas |
|---|---|
| `movements`, `recurrent_movements`, `invoices`, `estimate_categories`, `estimate_sub_categories` | `amount_cents` |
| `wallets` | `balance_cents`, `initial_balance_cents` |
| `credit_cards` | `credit_limit_cents` |

`balance_cents` e `credit_limit_cents` aceitam nulo, como as colunas atuais. As demais são `NOT NULL`.

### Transição do banco

A primeira migration cria as colunas, a trigger e preenche os dados existentes, na mesma transação.
Em todo `INSERT` e `UPDATE`, a trigger decide pelo que mudou:

| O que a escrita mudou | Trigger preenche |
|---|---|
| `_cents` (api nova), com ou sem a coluna antiga | coluna antiga = `_cents / 100` |
| Só a coluna antiga (api anterior) | `_cents` = valor arredondado, e a coluna antiga fica com esse mesmo valor |

Um protótipo dessa trigger no Postgres 16 manteve as colunas iguais em insert, update e
`balance + delta`, vindos dos dois lados. `3367.5800000000004` virou `336758` e `3367.58`.

## Regras dos clientes (web e mobile)

- Estado, soma, comparação e campos de valor em centavos. Dividir por 100 só ao formatar o texto ou
  desenhar a escala de um gráfico.
- Um único formatador recebe centavos. Sem `toFixed`, `parseFloat` ou `* 100` em dinheiro fora dele.
- **Dados salvos no aparelho estão em reais e precisam de tratamento:**
  - mobile: subir o `CACHE_BUSTER` do cache de consultas, senão a tela lê `_cents` inexistente;
  - web: versionar o rascunho do formulário de movimentação (`finance-movement-form`);
  - ambos: import em revisão salvo pela versão anterior é convertido ao abrir. Um envio já feito e
    sem resposta (AYD-012) é reenviado com o **payload original**, sem conversão.

## Fluxo cross-repo

```mermaid
sequenceDiagram
  participant Old as App antigo
  participant New as Web/mobile novo
  participant AI as IA externa (MCP)
  participant A as API
  participant DB as Postgres

  Old->>A: amount: -45.9
  New->>A: amount_cents: -4590
  AI->>A: amount: 45.9 (reais)
  A->>A: converte na borda para -4590
  A->>DB: amount_cents = -4590, balance_cents - 4590
  DB->>DB: trigger mantém as colunas antigas
  A-->>Old: balance: 3367.58 (ignora balance_cents)
  A-->>New: balance: 3367.58, balance_cents: 336758
  A-->>AI: balance: 3367.58
```

## Critérios de aceite

```gherkin
Cenário: soma sem resíduo
  Dado uma Wallet com saldo 0
  Quando registro 1000 Movements pagos de R$ 0,10
  Então balance_cents é 10000 e balance é 100

Cenário: resíduo já gravado
  Dado uma Wallet com balance 3367.5800000000004 antes da migração
  Quando a migração roda
  Então a api responde balance 3367.58 e balance_cents 336758

Cenário: app antigo
  Quando um cliente envia só amount -45.9
  Então o Movement é gravado com amount_cents -4590
  E a resposta mantém todos os campos de antes, com os mesmos tipos

Cenário: valores em conflito
  Quando envio amount 10 e amount_cents 1001
  Então a resposta é 400 e nada é gravado

Cenário: centavo com fração
  Quando envio amount_cents 10.5
  Então a resposta é 400

Esquema do Cenário: arredondamento da entrada em reais
  Quando envio só amount <amount>
  Então amount_cents é <cents>
  Exemplos:
    | amount             | cents  |
    | 1.005              | 101    |
    | -1.005             | -101   |
    | 3367.5800000000004 | 336758 |

Cenário: api anterior e nova ao mesmo tempo
  Dado a migração aplicada e uma instância da api anterior ativa
  Quando cada versão soma R$ 10,00 no saldo da mesma Wallet
  Então as duas leem o mesmo saldo, com os R$ 20,00

Cenário: reimportar arquivo antigo
  Dado um extrato importado antes da mudança
  Quando importo o mesmo arquivo depois dela
  Então nenhuma linha é duplicada

Cenário: MCP em reais
  Quando a IA chama list_wallets
  Então balance sai em reais, com no máximo 2 casas
  E nenhuma tool tem campo _cents

Cenário: prévia do MCP criada antes do deploy
  Dado uma prévia pendente dentro do prazo
  Quando a IA confirma depois do deploy
  Então a escrita é aplicada com o valor da prévia

Cenário: atualização do mobile com cache antigo
  Dado o app com consultas salvas pela versão anterior
  Quando abro a versão nova
  Então nenhum valor aparece como NaN, vazio ou zero indevido

Cenário: import em revisão na troca de versão
  Dado uma revisão salva com uma linha de R$ 45,90
  Quando abro a versão nova
  Então a linha continua em R$ 45,90
```

O mesmo valor deve aparecer igual, até o centavo, em web, mobile e MCP.

## Plano faseado

| Fase | Repo | Entrega | Dá para voltar? |
|---|---|---|---|
| 1 | api | Migration: colunas `_cents`, trigger e preenchimento. Antes, relatório de linhas com fração de centavo | Sim, a api anterior segue funcionando |
| 2 | api | Cálculo em centavos, contrato em par, MCP e `Agent` na borda, `swagger.yaml`. **Corrige o problema para todos os clientes** | Sim, para a versão da fase 1 |
| 3 | web, mobile | Passam a usar `_cents`, em qualquer ordem entre si | Sim, cada um sozinho |
| 4 | api | Remove a trigger e as colunas `double precision` | **Não.** Só com aprovação do Neto e backup |

**Ordem de deploy:** a fase 3 só sai com a fase 2 em produção. Depois dela, a api não pode voltar para
antes da fase 2, porque ignoraria `amount_cents` e gravaria zero. A fase 4 exige `api` **e**
`api-mcp` na versão da fase 2, sem perspectiva de rollback.

## Riscos e mitigações

| Risco | Mitigação |
|---|---|
| Ler centavos como reais, ou o contrário (erro de 100×) | Sufixo `_cents`, tipo próprio para dinheiro na api e testes de contrato por rota |
| Uma rota ou consulta SQL fica de fora | Teste que percorre as respostas e falha se houver campo de dinheiro sem par ou com mais de 2 casas |
| Saldo diferir da soma dos lançamentos em centavos, em dados antigos com fração | O relatório da fase 1 mostra quantas linhas existem **antes** de migrar. O preenchimento muda cada valor em no máximo meio centavo |
| Hash do import mudar | Teste com hashes gerados antes da mudança |
| Durante o deploy da fase 1, a api anterior pode falhar em algumas consultas já preparadas, por causa das colunas novas | Deploy em horário de pouco uso |

## Alternativas descartadas

| Alternativa | Por que não |
|---|---|
| Só arredondar na resposta | O resíduo segue gravado e cresce; os clientes seguem calculando em float |
| `NUMERIC(…,2)` no banco | Resolve o banco, mas não o JSON nem o JavaScript, que só têm float |
| Trocar o significado de `amount` para centavos | App antigo mostraria valores 100× maiores |
| Converter as colunas de uma vez, sem transição | Quebra a versão anterior da api durante o deploy e impede rollback |

## Decisões relacionadas

- **AYD-003 e AYD-005:** as definições de "realizado" não mudam, só a unidade.
- **AYD-004, AYD-007, AYD-009 e AYD-013:** payloads ganham o par `_cents`; as regras não mudam.
- **AYD-008:** contrato inalterado.

## Fora de escopo / questões em aberto

- [x] **Q1, decidida em 29/12/2026:** assinatura e cupom ficam fora. Os preços já são
      `DECIMAL(10,2)` no banco e não entram em somas de saldo.
- [ ] **Q2: linhas antigas com fração de centavo.** Falta contar em produção (fase 1). Se houver
      muitas, decidir se vale recalcular o saldo das `Wallet`s afetadas, com aviso ao usuário.
- **Fora de escopo:** outras moedas, moedas sem centavos, migrar o web das rotas legadas para `/v2`,
  distribuir o resto da divisão entre parcelas.
