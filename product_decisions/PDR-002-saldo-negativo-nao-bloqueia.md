---
id: PDR-002
type: pdr
title: Saldo negativo não bloqueia o usuário
status: accepted
created: 2026-12-29
updated: 2026-12-29
owner: Silvio Ubaldino
parents: []
related: [REQ-001, AYD-005, AYD-007, AYD-011, GLO]
tags: [wallet, balance]
superseded_by: null
---

# PDR-002: Saldo negativo não bloqueia o usuário

> Append-only: nunca reescreva. Decisão nova = novo PDR que substitui este.

## Contexto / problema de produto

A v2 da api recusava pagar, transferir e quitar ou adiantar `Invoice` quando a `Wallet` não tinha
`Balance` para cobrir. O app só registra o que o usuário já fez no banco, e o `Balance` dele pode
estar desatualizado. As rotas antigas, usadas pelo web, não bloqueavam `Movement`.

## Decisão

Nenhuma operação é recusada por `Balance` insuficiente, em nenhum cliente nem pelo MCP. A `Wallet`
fica negativa.

O limite do `CreditCard` não muda: o lançamento manual acima do limite continua recusado (AYD-011,
decisão 4).

## Trade-offs

- **Ganho:** o usuário registra tudo na ordem que quiser, e web e mobile se comportam igual.
- **Custo:** um valor digitado errado não é mais barrado pelo saldo; aparece como `Wallet` negativa.

## Impacto em métricas

Menos lançamentos recusados.

## Alternativas descartadas

- Bloquear com opção de "lançar mesmo assim": um passo a mais, sem proteger dinheiro de verdade.
