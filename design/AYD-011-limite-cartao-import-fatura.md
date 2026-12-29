---
id: AYD-011
type: design
title: Limite do cartão e saldo da carteira não barram o import
status: draft
created: 2026-12-28
updated: 2026-12-29
owner: Silvio Ubaldino
affects: [api, web, mobile]
parents: [REQ-001]
children: [SPEC-017@api, SPEC-008@web, SPEC-009@mobile]
related: [PDR-002, AYD-004, AYD-007, AYD-008, AYD-009, GLO]
tags: [invoice, statement, credit-card, wallet, import, limit]
superseded_by: null
---

# AYD-011: Limite do cartão e saldo da carteira não barram o import

> Origem: **U-130**. Altera o AYD-004 (erro `403` por estouro de limite no `confirm-invoice`) e o
> AYD-008 (mesma recusa no `prepare_invoice_import`). Inclui o equivalente no **extrato**: pagamento
> de fatura recusado por falta de saldo (AYD-007).

## Objetivo

Atende **RF-06** e **RF-07**. A `Invoice` emitida é fato consumado: o banco já aprovou as compras e
pode ele mesmo mostrar limite disponível negativo. O app registra a fatura e **avisa** sobre o
limite, em vez de recusar. O mesmo vale para o pagamento de fatura que já saiu da conta e aparece
no extrato.

## Causa

O `confirm-invoice` reusa a regra do lançamento manual (`CreditCard.HasSufficientLimit`) e aborta
com `403 credit card has insufficient credit limit` em três pontos de `statement_usecase.go`:
vínculo de parcela (`:927`), série parcelada (`:1183`) e item avulso (`:1215`). Hoje a saída é o
usuário editar o limite na mão.

A série agrava o caso: o app soma **todas** as parcelas restantes contra o limite.

**No extrato**, as linhas comuns não checam saldo, mas a linha vinculada a uma fatura chama o mesmo
pagamento do botão (`Invoice.PayInvoice`), que recusa com "insufficient wallet balance". A linha não
entra, embora o banco já tenha debitado. Pode acontecer até com saldo final suficiente, se o
pagamento vier antes dos créditos no arquivo.

## Decisão de produto

> **Proposta, vale com a aprovação deste AYD:** importar sempre, avisar quando o limite ficar
> negativo.

| # | Decisão | Por quê |
|---|---|---|
| 1 | **O import de fatura nunca é recusado por limite**, nem em item avulso, nem em série, nem em vínculo. | O app registra o que já aconteceu. Mesmo princípio do extrato, que não checa saldo da `Wallet`. |
| 2 | **O limite segue sendo consumido** e pode ficar **negativo**. | Reflete o cartão real. Não consumir esconderia o estouro e quebraria a devolução de limite no pagamento. |
| 3 | **Limite negativo depois do import vira `warning`** na resposta do confirm. | O usuário entende o número e corrige o limite cadastrado, se for o caso. |
| 4 | **O lançamento manual continua barrando compra acima do limite.** | Ali o usuário registra uma compra nova e a recusa ainda ajuda. |
| 5 | **Crédito nunca é barrado por limite**, em nenhum caminho. A regra só olha valores negativos. | Com o limite em −500, um estorno de +100 deixa −400 e a regra atual recusaria o que melhora o limite. |
| 6 | **O MCP segue a mesma regra:** `prepare_invoice_import` avisa e o `confirm_write` aplica. `prepare_movements` continua barrando, como o lançamento manual. | O mesmo arquivo tem que dar o mesmo resultado pelo app e pela IA. |
| 7 | **No import do extrato, pagamento de fatura não é recusado por saldo**, na quitação e no adiantamento. A `Wallet` pode ficar negativa, como já acontece com as outras linhas. | O extrato registra o que o banco já fez. |
| 8 | **Pelo botão, pagar ou adiantar fatura também não exige saldo.** | PDR-002. |
| 9 | **Cartão com limite negativo continua editável.** O `PUT` do cartão aceita `credit_limit` negativo só quando é igual ao atual; outro valor negativo é recusado, e a criação segue exigindo valor não negativo. | O `PUT` manda o cartão inteiro: sem isso, nem o nome poderia ser trocado. |

**Descartado:** perguntar "importar mesmo assim?" antes de gravar (a resposta seria sempre sim) e
aumentar sozinho o limite cadastrado (é dado do usuário).

## Repos afetados e papéis

| Repo | Papel nesta feature | SPEC gerada |
|------|---------------------|-------------|
| api | Remove a recusa por limite (fatura) e por saldo (pagamento de fatura no extrato), devolve o aviso, não barra crédito, aceita editar cartão com limite negativo e ajusta o MCP | SPEC-017@api |
| web | Mostra o aviso no resultado do import, exibe limite negativo e deixa editar o cartão nesse estado | SPEC-008@web |
| mobile | Idem web; deixa de descontar a fatura duas vezes no limite disponível | SPEC-009@mobile |

## Contratos (fonte da verdade)

`POST /v2/statements/confirm-invoice`, request inalterado:

```jsonc
// 200
{
  "created": 80,
  "skipped": 4,
  "errors": [],
  "warnings": [                                  // (novo) ausente quando não há aviso
    { "type": "credit_limit_exceeded", "detected": "-350.20" }
  ]
}
```

- `warnings[]` usa o mesmo formato do `/extract` (`type`, `expected?`, `detected?`).
- `detected` é o `credit_limit` **depois** do import. O aviso sai quando ele é menor que zero e o
  import consumiu limite; reenviar uma fatura já importada não repete o aviso.
- **Sai** o `403` por `ErrInsufficientCreditLimit` neste endpoint. Os demais erros não mudam.
- Compatível: cliente antigo ignora `warnings`.

`POST /v2/statements/confirm`: payload e resposta inalterados. Só deixa de sair em `errors` a recusa
por saldo insuficiente da linha com `invoice_payment`; as demais recusas do AYD-007 continuam. Sem
aviso novo: o saldo negativo já aparece na carteira.

`PUT /v2/creditcards/:id`: payload e resposta inalterados. `credit_limit` negativo só é aceito quando
é igual ao valor atual do cartão (decisão 9).

**MCP (AYD-008), `prepare_invoice_import`:** o estouro deixa de ser `invalid_input` e entra em
`warnings` ("O limite disponível do cartão fica em −R$ 350,20 depois deste import"). O valor já
aparece em `effects`.

**Clientes:** texto sugerido no resultado, sem bloquear nem pedir confirmação: "Fatura importada. O
limite disponível deste cartão ficou negativo (−R$ 350,20). Confira o limite cadastrado."

## Modelo de domínio afetado

`CreditCard.credit_limit`, que guarda o limite **disponível**, passa a aceitar valor negativo vindo
do import. `Wallet.balance` já aceita valor negativo pelo extrato. Nenhum campo novo.

## Fluxo cross-repo

```mermaid
sequenceDiagram
  participant C as Cliente (web/mobile/IA)
  participant A as API

  C->>A: confirm-invoice (fatura maior que o limite)
  A->>A: grava itens, soma na fatura, consome limite (fica negativo)
  A-->>C: 200 created, warnings [credit_limit_exceeded]
  C->>C: mostra o resultado com o aviso
```

## Critérios de aceite

```gherkin
Cenário: fatura maior que o limite
  Dado um cartão com R$ 100,00 de limite disponível
  Quando importo uma fatura com R$ 450,20 em compras
  Então o import conclui com todos os itens
  E o limite disponível fica em −R$ 350,20
  E a resposta traz o aviso credit_limit_exceeded

Cenário: série parcelada acima do limite
  Quando a fatura traz a parcela 1/12 de uma compra maior que o limite
  Então a série inteira é criada

Cenário: compra manual acima do limite
  Quando lanço uma compra manual acima do limite disponível
  Então ela é recusada, como hoje

Cenário: estorno com limite negativo
  Dado um cartão com limite disponível negativo
  Quando registro um crédito que não chega a zerar o limite
  Então ele é aceito

Cenário: pagamento de fatura no extrato sem saldo
  Dado uma carteira com R$ 100,00 e uma fatura aberta de R$ 300,00
  Quando importo o extrato com o pagamento de R$ 300,00 vinculado à fatura
  Então a fatura é quitada e a carteira fica em −R$ 200,00

Cenário: pagamento pelo botão sem saldo
  Quando pago a fatura pelo botão com saldo insuficiente
  Então a fatura é quitada e a carteira fica negativa

Cenário: editar cartão com limite negativo
  Dado um cartão com limite disponível de −R$ 350,20
  Quando troco só o nome do cartão
  Então a edição é aceita e o limite não muda

Cenário: import pela IA
  Quando a prévia de prepare_invoice_import estoura o limite
  Então ela é gerada com aviso e o confirm_write aplica
```

## Riscos e mitigações

| Risco | Mitigação |
|---|---|
| Limite negativo por duplicata, não por gasto real | AYD-009 acaba com a duplicata; o aviso deixa o caso visível |
| Tela que supõe limite positivo (barra, percentual, campo de edição) | Cada SPEC de cliente lista onde `credit_limit` aparece e testa com valor negativo |
| Com limite negativo, compras manuais seguintes são barradas | Comportamento atual; o aviso orienta a conferir o limite cadastrado |

## Decisões relacionadas

- **AYD-004:** sai o `403` de limite do `confirm-invoice`; o risco "Estouro de limite" aponta para
  cá.
- **AYD-007:** a linha do extrato segue a regra do `pay`.
- **PDR-002:** saldo negativo não bloqueia nenhuma operação.
- **AYD-008:** limite insuficiente vira aviso no import de fatura.

## Fora de escopo / questões em aberto

- [x] **Q1:** confirmado que a lista de cartões do mobile descontava a fatura duas vezes
      (`credit_limit + invoiceAmount`, com `credit_limit` já líquido das faturas em aberto). O
      mobile passa a mostrar `credit_limit`, como o web (SPEC-009@mobile).
- Separar limite **total** de limite **disponível** no `CreditCard`: resolveria a edição manual
  ambígua, mas é mudança de modelo.
