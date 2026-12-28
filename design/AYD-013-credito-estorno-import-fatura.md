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
children: []
related: [AYD-003, AYD-004, AYD-005, AYD-006, AYD-007, AYD-008, AYD-009, GLO]
tags: [invoice, statement, import, ai, category]
superseded_by: null
---

# AYD-013: Crédito e estorno no import

> Origem: **U-132**. Complementa o AYD-004 (Decisão 5: compra negativa, estorno positivo).
> **A causa ainda não está confirmada:** a fase 1 é diagnóstico e decide quais correções entram.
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
| api | Diagnóstico; sentido decidido por regra a partir do texto impresso; aviso de possível sinal trocado | ainda sem SPEC |
| web | Mostra o aviso e deixa trocar o sentido da linha na revisão | ainda sem SPEC |
| mobile | Idem web (hoje a edição preserva o sinal e não há como trocar) | ainda sem SPEC |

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

## Decisões de design

| # | Decisão | Por quê |
|---|---|---|
| 1 | **O modelo transcreve, a api decide.** Os prompts de fatura, extrato e detecção passam a pedir também o valor **como impresso**, com sinal e marcador (`amount_text`). | Copiar texto é mais confiável que interpretar sinal, e a regra em código é testável. |
| 2 | **`+` explícito junto ao valor é crédito, sempre**, em fatura e extrato. No extrato, `-` junto ao valor é débito. Nos demais casos, vale o `amount` do modelo. | É o critério da issue. Na fatura o `-` **não** vira regra: há banco que usa `-` para crédito e o Inter tem um `-` que nem é do valor. |
| 3 | **Na fatura, o total impresso denuncia sinal trocado.** Se a diferença entre a soma e o total declarado é o dobro do valor de **uma única** linha, a api avisa e aponta a linha. | Independe de banco e usa a conferência que já existe (AYD-004 e AYD-007). |
| 4 | **O aviso nunca corrige sozinho.** O usuário troca o sentido num toque, na revisão. | Coincidência de valor é possível. Mesmo princípio do AYD-004: marcar, não decidir em silêncio. |
| 5 | **Linhas de pagamento não mudam.** O AYD-007 já as normaliza para positivo e as filtra. | Evita sobreposição de regra. |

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

**Confirm e classify:** contrato inalterado. O sentido trocado pelo usuário vai no próprio `amount`.

**Clientes, na revisão:**

- toda linha editável tem o seletor de sentido, que troca o sinal: "Compra" ou "Crédito/estorno" na
  fatura, "Saída" ou "Entrada" no extrato. Linha vinculada a pagamento de fatura não tem o seletor;
- trocar o sentido limpa a categoria sugerida automaticamente e mantém a escolhida pelo usuário;
- na fatura, a linha apontada fica destacada: "Esta linha pode ser um crédito. Confira na fatura."

**MCP (AYD-008):** inalterado. Quem lê o arquivo é a IA do usuário, que já manda `is_income` por
linha.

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
```

## Plano faseado

| Fase | Repo | Entrega |
|---|---|---|
| 1 | api | Diagnóstico e registro da causa |
| 2 | api | `amount_text`, regra do sinal em fatura e extrato, e testes |
| 3 | api, web, mobile | `possible_sign_error` e seletor de sentido na revisão |

## Riscos e mitigações

| Risco | Mitigação |
|---|---|
| O modelo também erra o `amount_text` | O total impresso é a segunda barreira e a revisão é a terceira |
| Corrigir o sinal muda o hash: reimportar cria a linha certa **ao lado** da errada já gravada | Linhas já gravadas se corrigem editando o lançamento; a nota de release avisa |
| Campo a mais no prompt piora a extração | Rodar os testes de extração existentes antes e depois |

## Decisões relacionadas

- **AYD-004:** mantém a Decisão 5; ganha o aviso novo.
- **AYD-005 e AYD-006:** estorno em categoria de despesa abate a despesa, e a agregação usa
  `is_income`, nunca o sinal.

## Fora de escopo / questões em aberto

- [ ] **Q1 (produto): que categoria um estorno recebe?** Hoje há três respostas: o histórico dá a
      categoria da compra (abate a despesa), a falta de categoria cai em "Sem categoria (receita)"
      (vira receita, AYD-006) e o MCP só aceita categoria de entrada numa linha de crédito
      (AYD-008). **Recomendação:** no import de fatura, estorno fica em categoria de despesa e
      abate o gasto, inclusive no fallback, com a interface mostrando o sentido pelo sinal. Muda o
      AYD-006 e o AYD-008, então espera decisão. Já estava aberta no AYD-004 ("Estorno positivo é
      classificado como receita").
- [ ] **Q2 (produto): sugestão de categoria no extrato que contraria o sentido da linha.** O MCP já
      descarta a sugestão do histórico nesse caso (AYD-008); o app não. **Recomendação:** o app fazer
      igual, caindo no fallback por sinal do AYD-006.
