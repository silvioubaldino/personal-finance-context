---
id: AYD-010
type: design
title: Performance do confirm do import (gravação em lote)
status: draft
created: 2026-12-28
updated: 2026-12-28
owner: Silvio Ubaldino
affects: [api]
parents: [REQ-001]
children: [SPEC-016@api]
related: [AYD-002, AYD-004, AYD-008, AYD-009, AYD-012, ARCH, GLO]
tags: [invoice, statement, import, performance]
superseded_by: null
---

# AYD-010: Performance do confirm do import

> Origem: **U-129**. Sai na mesma entrega da fase 1 do AYD-009, que põe o import inteiro numa
> transação única.

## Objetivo

Atende **RF-07**. Uma fatura de 100 linhas tem que confirmar bem abaixo do timeout do app (60 s).

**Evidência (prod):** `POST /v2/statements/confirm-invoice` levou de 2 a mais de 5 minutos numa
fatura de 84 linhas, com um `504` no limite de 300 s do Cloud Run.

## Causa

- Grava linha a linha (`statement_usecase.go:701`), com cerca de 14 idas ao banco por linha: busca
  da fatura com preloads, transação, insert, update da fatura, update e releitura do cartão.
- Antes disso, `rejectPaidInvoices` (`:694`) já busca a fatura de cada item uma vez.
- Uma consulta simples apareceu com ~196 ms no log.

A conta fecha com o sintoma: 84 linhas × 14 idas × 196 ms ≈ **230 s**. Itens parcelados pesam mais,
porque cada parcela da série repete a busca da fatura. O problema é o **número de idas**; a
latência multiplica.

O `/statements/confirm` tem o mesmo desenho: uma transação por linha, com releitura da carteira e
contagem do limite do plano.

## Repos afetados e papéis

| Repo | Papel nesta feature | SPEC gerada |
|------|---------------------|-------------|
| api | Carrega o contexto uma vez, decide em memória e grava em lote; mede o confirm; verifica a região do banco | SPEC-016@api |

Sem mudança para web e mobile. O MCP usa o mesmo caminho e ganha junto (o serviço dele tem timeout
de 60 s).

## Decisões de design

| # | Decisão | Por quê |
|---|---|---|
| 1 | **Três etapas: carregar, decidir, gravar.** Só a primeira e a última falam com o banco. | O número de idas deixa de depender do número de linhas. |
| 2 | **Carregar uma vez, dentro do lock do AYD-009:** cartão ou carteira, hashes existentes, faturas do cartão no intervalo coberto pelos itens e suas parcelas, séries vinculadas e, no extrato, ocorrências das recorrências vinculadas e uso do plano. | Substitui as buscas por item e a passada do `rejectPaidInvoices`. |
| 3 | **Gravar em lote:** faturas que faltam, movimentos, valores das parcelas vinculadas, um delta por fatura e um delta no cartão ou na carteira. | Um insert por bloco em vez de um por linha. |
| 4 | **As regras não mudam.** Itens fora da fatura, competência futura, vínculo de parcela, dedup, categoria de fallback e posicionamento de parcela dão o mesmo resultado de hoje. | É refatoração de I/O. As exceções são as dos AYD-009 e AYD-011. |
| 5 | **O confirm continua síncrono.** | Com o alvo abaixo, fila e polling seriam complexidade sem ganho. |

**Descartado:** aumentar o timeout do Cloud Run ou do app (esconde o problema e prolonga o lock) e
paralelizar as linhas (piora a corrida do AYD-009).

## Contratos (fonte da verdade)

Endpoints e payloads **inalterados** (delta de resposta no AYD-009). Este AYD fixa o alvo:

| Métrica | Alvo |
|---|---|
| Idas ao banco por confirm de fatura ou de extrato, fora linhas de pagamento de fatura | **≤ 20**, iguais para 10 ou 100 linhas (blocos de insert à parte: 1 a cada 500 movimentos) |
| Confirm de fatura com 100 linhas, p95 no servidor | **≤ 10 s** |
| Confirm de extrato com 100 linhas, p95 no servidor | **≤ 10 s**, fora linhas de pagamento de fatura |

O teto de idas vale mesmo na latência atual: 20 × 196 ms ≈ 4 s. Assim o alvo **não depende** de
mudar o banco de região. Linhas de `invoice_payment` no extrato seguem uma a uma, porque são poucas
e têm regra própria (AYD-007).

## Região do banco x Cloud Run

**Hipótese, não confirmada.** A issue aponta o Cloud Run em `europe-west1`. O banco é Neon (ver
ARCH), mas a região dele não está registrada nos repos. Os 196 ms também podem ser conexão fria,
suspensão do Neon ou consulta pesada. Verificar assim:

1. Ler a região do projeto no console do Neon e a do serviço no Cloud Run.
2. Medir `SELECT 1` com conexão quente a partir do Cloud Run (p50 e p95).
3. Registrar as duas regiões e a medida em `architecture.md`.

| Resultado | Encaminhamento |
|---|---|
| Regiões distantes | Decisão de mover um dos dois num **ADR** próprio; afeta todas as rotas, não só o import |
| Mesma região, latência alta | Investigar conexão fria, pooler e suspensão do banco |
| Mesma região, latência baixa | O número do log era da consulta. Encerrar a hipótese |

## Observabilidade

Seguindo o AYD-002: duração do confirm por tipo (`invoice` ou `statement`), número de linhas por
import e tempo de espera pelo lock. Sem descrição, valor ou ID de usuário em rótulo de métrica.

## Fluxo

```mermaid
flowchart LR
  A["Carregar<br/>lock, cartão, hashes, faturas, séries"] --> B["Decidir em memória<br/>dedup, exclusões, vínculos, parcelas, deltas"]
  B --> C["Gravar em lote<br/>faturas, movimentos, deltas"]
  C --> D["COMMIT"]
```

## Critérios de aceite

```gherkin
Cenário: número de consultas constante
  Quando confirmo um import de 10 linhas e outro de 100 linhas, de fatura ou de extrato
  Então as duas usam no máximo 20 idas ao banco, fora os blocos de insert

Cenário: fatura grande com parcelas
  Dado uma fatura de 100 linhas, 20 delas em 12 vezes
  Quando confirmo o import
  Então termina em até 10 s no ambiente de produção

Cenário: mesmo resultado de antes
  Dado os cenários de aceite de import já existentes na api
  Então todos passam sem mudança de expectativa, salvo o definido nos AYD-009 e AYD-011

Cenário: região registrada
  Então architecture.md traz as regiões da API e do Database e a latência medida
```

## Riscos e mitigações

| Risco | Mitigação |
|---|---|
| Reescrita muda regra de fatura sem querer | Os testes de aceite do import (SPEC-009@api) passam antes e depois |
| Série longa gera milhares de movimentos | Insert em blocos na mesma transação |
| Regra duplicada entre o lote e o lançamento manual | O cálculo de período e de parcelas continua nas funções de domínio atuais |

## Decisões relacionadas

- **AYD-009:** mesma entrega; transação e lock são definidos lá.
- **AYD-012:** o timeout de 60 s dos clientes depende deste alvo.
- **ADR:** só se a verificação de região levar a mover banco ou serviço.

## Fora de escopo / questões em aberto

- [ ] **Q1:** região do Neon (verificação acima). Precisa de acesso ao console.
- Tempo do `/extract` e do `/classify`, dominado pelo modelo.
