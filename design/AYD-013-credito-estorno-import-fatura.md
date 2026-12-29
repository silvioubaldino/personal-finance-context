---
id: AYD-013
type: design
title: Crédito e estorno no import (sentido da linha)
status: draft
created: 2026-12-28
updated: 2026-12-28
owner: Silvio Ubaldino
affects: [api, web, mobile]
parents: [REQ-001]
children: [SPEC-018@api, SPEC-011@web, SPEC-012@mobile, SPEC-019@api, SPEC-012@web, SPEC-013@mobile]
related: [AYD-003, AYD-004, AYD-005, AYD-006, AYD-007, AYD-008, AYD-009, GLO]
tags: [invoice, statement, import, ai, category]
superseded_by: null
---

# AYD-013: Crédito e estorno no import

> Origem: **U-132**. Complementa o AYD-004 (Decisão 5: compra negativa, estorno positivo).
> **A causa não foi confirmada:** o diagnóstico (fase 1) não reproduziu a troca de sinal. As
> decisões 1 a 4 entram como prevenção.
> A regra do sentido vale para **fatura e extrato**; a conferência pelo total, só para fatura.
> `AYD-005` aqui é o de planejamentos (orçado × realizado).

## Objetivo

Atende **RF-07**. Uma linha de crédito na fatura (estorno, devolução) tem que entrar como crédito:
`amount` positivo, abatendo o total da `Invoice` e devolvendo limite do `CreditCard`. No extrato, uma
entrada tem que somar no `Balance` da `Wallet`.

**Evidência:** numa fatura do Inter, uma linha impressa com `+ R$` foi gravada com
`is_income = false`.

## Causa: duas hipóteses, não uma

A issue aponta o sinal lido pelo modelo. O código mostra uma segunda possibilidade: `Movement` **não
tem** `is_income`. O campo vem da `Category`, e a leitura pelo MCP devolve o valor em módulo com o
`is_income` da categoria (`internal/mcp/tools_read.go:102`). Então `is_income = false` não prova que
o sinal foi lido errado.

| | Hipótese | Como aconteceria | Como distinguir no registro gravado |
|---|---|---|---|
| **H1** | Sinal errado na extração | O sinal depende só do modelo (`gemini_vision_gateway.go:76`), sem checagem. No Inter, a coluna "Beneficiário" traz um `-` logo antes do `+ R$` | `amount` **negativo** |
| **H2** | Sinal certo, categoria de despesa | O histórico busca só pela descrição e a IA de categorias recebe a lista **sem** `is_income`. Um estorno herda a categoria da compra | `amount` **positivo** |

O efeito também muda. Em H1 o total da fatura e o limite ficam errados em **duas vezes** o valor. Em
H2 os dois estão certos, e a dúvida é só como a linha aparece e é agregada.

O extrato tem a **mesma fragilidade**: o sinal também depende só do modelo e a categoria também é
sugerida sem olhar o sentido. Não há caso relatado, mas o erro lá troca entrada por saída no saldo.

## Repos afetados e papéis

| Repo | Papel nesta feature | SPEC gerada |
|------|---------------------|-------------|
| api | Diagnóstico; sentido decidido por regra a partir do texto impresso; aviso de possível sinal trocado; categoria coerente com o sentido no import do app e do MCP | SPEC-018@api (fases 1 a 3), SPEC-019@api (fase 4) |
| web | Mostra o aviso e deixa trocar o sentido da linha na revisão; envia `source_type` no classify e filtra as categorias pelo tipo de import | SPEC-011@web (fase 3), SPEC-012@web (fase 5) |
| mobile | Idem web | SPEC-012@mobile (fase 3), SPEC-013@mobile (fase 5) |

## Fase 1: diagnóstico

1. Ler o `amount` do registro real: negativo indica H1, positivo indica H2.
2. Criar um **PDF sintético** no layout do Inter, com dados fictícios: coluna "Beneficiário" com
   `-`, uma compra e um crédito `+ R$`. A fatura real não entra em repositório.
3. Rodar o `/extract` 10 vezes e registrar quantas trocam o sinal. Repetir com um extrato sintético
   com entradas e saídas.
4. Anotar o resultado aqui e seguir a tabela:

| Resultado | Segue com |
|---|---|
| H1 | Decisões 1 a 4 |
| H2 | Q1 (decisão de produto). As decisões 1 a 4 ficam como prevenção, a critério do Neto |
| Nenhuma reproduz | Decisões 3 e 4, que protegem sem depender da causa |

### Resultado do diagnóstico (28/12/2026)

A troca de sinal **não foi reproduzida**. Com PDFs sintéticos (fatura no layout do Inter, curta e
com 10 linhas, e extrato com 10 linhas), o `gemini-3.5-flash-lite` trocou o sinal em 0 de 60
leituras com os prompts antigos e em 0 de 60 com os novos, com a mesma qualidade de extração. As
rodadas usaram a Gemini API direto, não o Vertex AI de produção. H1 não está descartada e H2 não
está confirmada: falta ler o `amount` do registro real (Q3).

## Decisões de design

| # | Decisão | Por quê |
|---|---|---|
| 1 | **O modelo transcreve, a api decide.** Os prompts de fatura, extrato e detecção passam a pedir também o valor **como impresso**, com sinal e marcador (`amount_text`). | Copiar texto é mais confiável que interpretar sinal, e a regra em código é testável. |
| 2 | **`+` explícito junto ao valor é crédito, sempre**, em fatura e extrato. No extrato, `-` junto ao valor é débito. Nos demais casos, vale o `amount` do modelo. | É o critério da issue. Na fatura o `-` **não** vira regra: há banco que usa `-` para crédito e o Inter tem um `-` que nem é do valor. |
| 3 | **Na fatura, o total impresso denuncia sinal trocado.** Se a diferença entre a soma e o total declarado é o dobro do valor de **uma única** linha, a api avisa e aponta a linha. | Independe de banco e usa a conferência que já existe (AYD-004 e AYD-007). |
| 4 | **O aviso nunca corrige sozinho.** O usuário troca o sentido num toque, na revisão. | Coincidência de valor é possível. Mesmo princípio do AYD-004: marcar, não decidir em silêncio. |
| 5 | **Linhas de pagamento não mudam.** O AYD-007 já as normaliza para positivo e as filtra. | Evita sobreposição de regra. |
| 6 | **Estorno na fatura fica em categoria de despesa.** Sem categoria escolhida, o fallback de toda linha de fatura é "Sem categoria" (despesa), seja qual for o sinal. Vale para o app e para o MCP. | Estorno é redução de despesa: a agregação usa `is_income` e o valor positivo abate o gasto. |
| 7 | **No extrato, sugestão que contraria o sentido é descartada**, do histórico ou da IA. Sem outra sugestão, vale o fallback por sinal do AYD-006. | Uma entrada com categoria de despesa aparece e é agregada como saída. O MCP já faz assim. |

## Contratos (fonte da verdade)

`POST /v2/statements/extract`. `amount` continua sendo o campo que vale, já corrigido pela regra, em
fatura e extrato. Um aviso novo, só na fatura:

```jsonc
{
  "warnings": [
    {
      "type": "possible_sign_error",   // (novo)
      "movement_index": 12,            // (novo) posição em movements[], a partir de 0
      "expected": "35.90",             // valor da linha com o sentido trocado
      "detected": "-35.90"             // valor da linha como extraída
    }
  ]
}
```

- `amount_text` é interno, entre o modelo e a api. Não sai na resposta e não vai para log.
- Sai no máximo **um** `possible_sign_error`, junto com o `total_amount_mismatch`. Duas ou mais
  linhas candidatas: só o `total_amount_mismatch`.
- Linhas com `excluded: true` não são candidatas.
- `movement_index` é opcional no formato comum de aviso; os outros tipos não o usam.

**`POST /v2/statements/classify`** ganha um campo opcional:

```jsonc
{ "source_type": "invoice", "movements": [ ... ] }   // (novo) "statement" | "invoice"
```

| `source_type` | Categorias que a api pode sugerir |
|---|---|
| `invoice` | só `is_income = false`, qualquer que seja o sinal |
| `statement` | só as de `is_income` igual ao sentido do `amount` |
| ausente | sem filtro, como hoje (clientes antigos) |

- Histórico incompatível conta como "sem histórico" e a linha segue para a IA, que passa a receber
  o `is_income` das categorias. Sugestão incompatível da IA volta sem categoria.
- Valor desconhecido: `400`.

**Confirm e confirm-invoice:** payload inalterado. O sentido trocado pelo usuário vai no próprio
`amount`. No `confirm-invoice`, linha sem `category_id` recebe "Sem categoria" (despesa) também
quando o `amount` é positivo. `category_id` enviado continua aceito como veio.

**Clientes, na revisão:**

- toda linha editável tem o seletor de sentido, que troca o sinal: "Compra" ou "Crédito/estorno" na
  fatura, "Saída" ou "Entrada" no extrato. Linha vinculada a pagamento de fatura não tem o seletor;
- trocar o sentido limpa a categoria sugerida automaticamente e mantém a escolhida pelo usuário;
- na fatura, a linha apontada fica destacada enquanto mantiver o sentido extraído. Compra: "Esta linha
  pode ser um crédito. Confira na fatura." Crédito: "Esta linha pode ser uma compra. Confira na
  fatura.";
- o seletor de categoria mostra só categorias de despesa na fatura e, no extrato, só as do sentido da
  linha;
- o `classify` é chamado com o `source_type` do import em revisão.

**MCP (AYD-008):** entradas inalteradas. Em `prepare_invoice_import`, `category_id`, histórico e
fallback passam a usar categoria de despesa em toda linha, também com `is_income: true`.
`prepare_statement_import` não muda.

## Modelo de domínio afetado

Nenhum. O sentido da linha é o sinal de `Movement.amount`; `is_income` continua sendo da `Category`.

## Fluxo cross-repo

```mermaid
sequenceDiagram
  participant C as Cliente
  participant A as API
  participant AI as Gemini Vision

  C->>A: extract (fatura)
  A->>AI: prompt de fatura
  AI-->>A: amount + amount_text ("+ R$ 35,90")
  A->>A: "+" explícito vira crédito
  A->>A: confere soma x total impresso
  A-->>C: movements, warnings (possible_sign_error?)
  C->>C: usuário confere e troca o sentido, se preciso
  C->>A: confirm-invoice (amount com o sentido final)
```

## Critérios de aceite

```gherkin
Cenário: causa registrada
  Então este AYD traz o resultado do diagnóstico com o PDF sintético

Cenário: linha com + no layout do Inter
  Dado o texto do valor "+ R$ 35,90" e o modelo devolvendo amount negativo
  Então a linha sai do extract com amount 35.90
  E, confirmada, abate a fatura e devolve limite

Cenário: extrato com sinal explícito
  Dado linhas de extrato com "+ R$ 50,00" e "- R$ 20,00" e o modelo trocando os sinais
  Então elas saem do extract com amount 50.00 e -20.00

Cenário: "-" que não é do valor
  Dado uma compra com "-" na coluna ao lado e valor "R$ 80,00"
  Então ela continua como despesa

Cenário: total denuncia sinal trocado
  Dado que a soma diverge do total impresso em exatamente o dobro de uma única linha
  Então sai possible_sign_error apontando essa linha
  E o valor dela não é alterado

Cenário: usuário troca o sentido
  Quando marco uma linha como "Crédito/estorno" na revisão
  Então ela é enviada com amount positivo

Cenário: crédito que pode ser compra
  Dado possible_sign_error apontando uma linha com amount positivo
  Então a revisão mostra "Esta linha pode ser uma compra. Confira na fatura."

Cenário: estorno sem categoria na fatura
  Dado uma linha de fatura com amount positivo e sem categoria
  Quando confirmo o import
  Então ela é gravada em "Sem categoria" (despesa) e abate o gasto do período

Cenário: histórico que contraria o sentido no extrato
  Dado uma entrada cuja descrição tem histórico em categoria de despesa
  Quando o classify roda com source_type "statement"
  Então a categoria do histórico não é sugerida

Cenário: sugestão para estorno na fatura
  Dado um estorno cuja descrição tem histórico em categoria de despesa
  Quando o classify roda com source_type "invoice"
  Então a categoria do histórico é sugerida

Cenário: estorno na fatura pelo MCP
  Quando a IA manda uma linha com is_income true e uma categoria de despesa em prepare_invoice_import
  Então a prévia é aceita
  E uma categoria de receita é recusada com invalid_input
```

## Plano faseado

| Fase | Repo | Entrega |
|---|---|---|
| 1 | api | Diagnóstico e registro da causa |
| 2 | api | `amount_text`, regra do sinal em fatura e extrato, e testes |
| 3 | api, web, mobile | `possible_sign_error` e seletor de sentido na revisão |
| 4 | api | Decisões 6 e 7: `source_type` no classify, fallback da fatura e MCP |
| 5 | web, mobile | `source_type` no classify e seletor de categoria por tipo de import |

**Ordem de deploy:** na fase 3, o web vai antes da api, porque o web anterior mostra o nome cru de um
aviso desconhecido. Na fase 5, a api com a fase 4 vai primeiro.

## Riscos e mitigações

| Risco | Mitigação |
|---|---|
| O modelo também erra o `amount_text` | O total impresso é a segunda barreira e a revisão é a terceira |
| Corrigir o sinal muda o hash: reimportar cria a linha certa **ao lado** da errada já gravada | Linhas já gravadas se corrigem editando o lançamento; a nota de release avisa |
| Campo a mais no prompt piora a extração | Rodar os testes de extração existentes antes e depois |

## Decisões relacionadas

- **AYD-004:** mantém a Decisão 5; ganha o aviso novo e o `source_type` no classify.
- **AYD-006:** o fallback por sinal passa a valer só para o extrato.
- **AYD-008:** o import de fatura pelo MCP segue a Decisão 6.
- **AYD-005 e AYD-006:** estorno em categoria de despesa abate a despesa, e a agregação usa
  `is_income`, nunca o sinal.

## Fora de escopo / questões em aberto

- [x] **Q1, decidida em 28/12/2026:** estorno na fatura fica em categoria de despesa (Decisão 6).
- [x] **Q2, decidida em 28/12/2026:** sugestão que contraria o sentido da linha é descartada no
      extrato (Decisão 7).
- [ ] **Q3: causa da U-132.** Falta ler o `amount` do registro real e repetir as rodadas do
      diagnóstico com o modelo de produção no Vertex AI.
- **Fora de escopo:** recategorizar estornos já gravados em "Sem categoria (receita)". Quem quiser
  corrige editando o lançamento.
