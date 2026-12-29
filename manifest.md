---
id: MANIFEST
type: meta
title: Manifesto / Índice do produto
status: approved
updated: 2026-12-28
owner: Silvio Ubaldino
---

# Manifesto — Mapa da Documentação

> Ponto de entrada para humanos e IAs. Mantenha sincronizado com os arquivos.

## Estado do produto
- **Produto:** Personal Finance
- **Repos:** context (este) · api (`personal-finance`) · web (`personal-finance-frontend-v2`) · mobile (`personal-finance-mobile`)
- **Fase atual:** Execução — produto em produção (com cobrança via Stripe/RevenueCat); documentação compartilhada em backfill (PROD/REQ/GLO preenchidos; AYDs reais registrados — AYD-002 monitoramento (sem SPEC), AYD-003 análises financeiras (com SPEC nos três repos), AYD-004 import de fatura de cartão (SPEC-001 nos três repos, em implementação), AYD-005 transferência interna (parcialmente implementada, com SPEC no mobile), AYD-005 planejamentos orçado×realizado, AYD-006 categoria de fallback do import, AYD-007 adiantamento de fatura (SPEC-010@api, SPEC-003@web, SPEC-005@mobile), AYD-008 servidor MCP (F1 implementada: SPEC-011@api, SPEC-004@web; F2 em implementação: SPEC-012@api, SPEC-005@web, SPEC-006@mobile; F3: SPEC-013@api, SPEC-006@web, SPEC-007@mobile; F4: SPEC-014@api, SPEC-007@web, SPEC-008@mobile; F5: SPEC-015@api; sentido no cartão: SPEC-021@api), AYD-009 e AYD-010 confirm do import idempotente, atômico e em lote (fase 1 em implementação: SPEC-016@api), AYD-011 limite do cartão e saldo não barram o import (em implementação: SPEC-017@api, SPEC-008@web, SPEC-009@mobile), AYD-012 confirm do import sem resposta e envio que não prende a tela (em implementação: SPEC-010@web, SPEC-011@mobile), AYD-013 crédito/estorno no import (em implementação: SPEC-018@api, SPEC-011@web, SPEC-012@mobile, SPEC-019@api, SPEC-012@web, SPEC-013@mobile), AYD-014 dinheiro em centavos inteiros (em implementação: SPEC-020@api, SPEC-013@web, SPEC-014@mobile); ROAD e ADRs ainda pendentes)

## Grafo de documentos
| Camada | ID | Documento | Status | Refina | Detalhado por |
|--------|----|-----------|--------|--------|----------------|
| Produto      | PROD-001 | Visão & estratégia | draft    | —        | REQ-001 |
| Requisitos   | REQ-001  | Requisitos         | draft    | PROD-001 | AYD-002, AYD-003, AYD-004, AYD-005, AYD-006, AYD-007, AYD-008, AYD-009, AYD-010, AYD-011, AYD-012, AYD-013, AYD-014 |
| Design       | AYD-001  | (exemplo) Feature  | draft    | REQ-001  | SPEC-001@api, SPEC-001@web |
| Design       | AYD-002  | Monitoramento e observabilidade | draft | REQ-001 | — (nenhuma SPEC formal ainda) |
| Design       | AYD-003  | Análises financeiras (visão ao longo do tempo) | draft | REQ-001 | SPEC-002@api, SPEC-002@mobile, SPEC-002@web |
| Design       | AYD-004  | Import de fatura de cartão de crédito | draft | REQ-001 | SPEC-001@api, SPEC-001@web, SPEC-001@mobile |
| Design       | AYD-005  | Transferência interna entre carteiras | draft | REQ-001 | SPEC-003@mobile, SPEC-022@api |
| Design       | AYD-005  | Planejamentos — orçado × realizado (agregação no servidor) | approved | REQ-001 | SPEC-002@api, SPEC-003@web, SPEC-004@mobile, SPEC-005@web, SPEC-006@api, SPEC-022@api, SPEC-014@web, SPEC-023@api |
| Design       | AYD-006  | Categoria de fallback do import (entrada não categorizada) | draft | REQ-001 | — (nenhuma SPEC ainda) |
| Design       | AYD-007  | Adiantamento de fatura de cartão de crédito | draft | REQ-001 | SPEC-010@api, SPEC-003@web, SPEC-005@mobile, SPEC-022@api |
| Design       | AYD-008  | MCP server — IAs externas leem, adicionam, editam e importam (com confirmação) | draft | REQ-001 | SPEC-011@api, SPEC-004@web (F1); SPEC-012@api, SPEC-005@web, SPEC-006@mobile (F2); SPEC-013@api, SPEC-006@web, SPEC-007@mobile (F3); SPEC-014@api, SPEC-007@web, SPEC-008@mobile (F4); SPEC-015@api (F5); SPEC-021@api (sentido no cartão) |
| Design       | AYD-009  | Confirm do import idempotente e atômico | draft | REQ-001 | SPEC-016@api |
| Design       | AYD-010  | Performance do confirm do import (gravação em lote) | draft | REQ-001 | SPEC-016@api |
| Design       | AYD-011  | Limite do cartão e saldo da carteira não barram o import | draft | REQ-001 | SPEC-017@api, SPEC-008@web, SPEC-009@mobile |
| Design       | AYD-012  | Confirm do import com resultado desconhecido (web e mobile) | draft | REQ-001 | SPEC-010@web, SPEC-011@mobile |
| Design       | AYD-013  | Crédito e estorno no import (sentido da linha) | draft | REQ-001 | SPEC-018@api, SPEC-011@web, SPEC-012@mobile, SPEC-019@api, SPEC-012@web, SPEC-013@mobile |
| Design       | AYD-014  | Dinheiro em centavos inteiros | draft | REQ-001 | SPEC-020@api, SPEC-013@web, SPEC-014@mobile |
| Roadmap      | ROAD-001 | Roadmap            | draft    | PROD-001 | — |
| Decisão prod | PDR-001  | (exemplo)          | accepted | —        | — |
| Decisão prod | PDR-002  | Saldo negativo não bloqueia o usuário | accepted | — | — |
| Decisão arq  | ADR-001  | (exemplo)          | accepted | —        | — |
| Arquitetura  | ARCH     | Visão de arquitetura (C4 vivo) | approved | — | — |
| Glossário    | GLO      | Linguagem ubíqua   | approved | —        | — |

## Ordem de leitura para a IA
1. `_meta/conventions.md` (regras, ciclo de vida, propagação) →
2. esta tabela →
3. a camada relevante para a tarefa (ver `CLAUDE.md`).

## Diagrama de relações
```
PROD-001
   ├─ REQ-001 ─ AYD-001 (exemplo) ─┬─ SPEC-001@api
   │                               ├─ SPEC-001@web
   │                               └─ SPEC-001@mobile
   │                                 (1 SPEC por repo = spec + plano no mesmo doc)
   │          ├ AYD-002 (monitoramento, real) ─ (sem SPEC ainda)
   │          ├ AYD-003 (análises financeiras, real) ─┬─ SPEC-002@api
   │          │                                       ├─ SPEC-002@mobile
   │          │                                       └─ SPEC-002@web
   │          ├ AYD-004 (import de fatura de cartão, real, em implementação) ─┬─ SPEC-001@api
   │          │                                                              ├─ SPEC-001@web
   │          │                                                              └─ SPEC-001@mobile
   │          ├ AYD-005 (transferência interna, real, parcialmente implementada) ─ SPEC-003@mobile
   │          ├ AYD-005 (planejamentos orçado×realizado, real, approved) ─┬─ SPEC-002@api    (fase 2)
   │          │  │                                                        ├─ SPEC-003@web    (fase 3)
   │          │  │                                                        ├─ SPEC-004@mobile (fase 3)
   │          │  │                                                        ├─ SPEC-005@web    (fase 3.5)
   │          │  │                                                        └─ SPEC-006@api    (fase 4)
   │          │  └ compartilha a definição de "realizado" com AYD-003
   │          ├ AYD-006 (categoria de fallback do import, real, em design) ─ (sem SPEC ainda)
   │          │  └ causa raiz da divergência registrada em AYD-003
   │          ├ AYD-007 (adiantamento de fatura, real) ─┬─ SPEC-010@api
   │          │  │                                     ├─ SPEC-003@web
   │          │  │                                     └─ SPEC-005@mobile
   │          │  └ revisa as camadas de "itens que não pertencem à fatura" do AYD-004
   │          ├ AYD-008 (servidor MCP: ler/adicionar/editar/importar com confirmação, F5 em contrato) ─┬─ SPEC-011@api (F1)
   │          │  │                                                                              ├─ SPEC-004@web (F1)
   │          │  │                                                                              ├─ SPEC-012@api (F2)
   │          │  │                                                                              ├─ SPEC-005@web (F2)
   │          │  │                                                                              ├─ SPEC-006@mobile (F2)
   │          │  │                                                                              ├─ SPEC-013@api (F3)
   │          │  │                                                                              ├─ SPEC-006@web (F3)
   │          │  │                                                                              ├─ SPEC-007@mobile (F3)
   │          │  │                                                                              ├─ SPEC-014@api (F4)
   │          │  │                                                                              ├─ SPEC-007@web (F4)
   │          │  │                                                                              ├─ SPEC-008@mobile (F4)
   │          │  │                                                                              ├─ SPEC-015@api (F5)
   │          │  │                                                                              └─ SPEC-021@api (sentido no cartão)
   │          │  └ reusa os recortes de "realizado" de AYD-003/AYD-005
   │          ├ AYD-009 (confirm do import idempotente e atômico) ─ SPEC-016@api (fase 1)
   │          │  └ revisa a atomicidade do AYD-004; mesma entrega do AYD-010
   │          ├ AYD-010 (performance do confirm do import) ─ SPEC-016@api
   │          ├ AYD-011 (limite e saldo não barram o import) ─┬─ SPEC-017@api
   │          │  │                                             ├─ SPEC-008@web
   │          │  │                                             └─ SPEC-009@mobile
   │          │  └ revisa as recusas do AYD-004, AYD-007 e AYD-008
   │          ├ AYD-012 (confirm sem resposta, web e mobile) ─┬─ SPEC-010@web
   │          │  │                                             └─ SPEC-011@mobile
   │          │  └ o reenvio depende de AYD-009 e AYD-010
   │          ├ AYD-013 (crédito/estorno no import) ─┬─ SPEC-018@api
   │          │  │                                    ├─ SPEC-011@web
   │          │  │                                    ├─ SPEC-012@mobile
   │          │  │                                    ├─ SPEC-019@api (fase 4)
   │          │  │                                    ├─ SPEC-012@web (fase 5)
   │          │  │                                    └─ SPEC-013@mobile (fase 5)
   │          │  └ revisa o fallback do AYD-006 e a categoria da fatura no AYD-008
   │          └ AYD-014 (dinheiro em centavos inteiros) ─┬─ SPEC-020@api
   │             │                                       ├─ SPEC-013@web
   │             │                                       └─ SPEC-014@mobile
   │             └ todo campo de dinheiro dos contratos ganha um par `_cents`
   └─ ROAD-001
(PDR / ADR / ARCH / GLO referenciados transversalmente por todos)
 ARCH = topologia vigente (C4 vivo); atualizado quando entra/sai serviço ou integração.
```
