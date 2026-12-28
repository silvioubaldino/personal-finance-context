---
id: AYD-012
type: design
title: Confirm do import com resultado desconhecido (timeout nos clientes)
status: draft
created: 2026-12-28
updated: 2026-12-28
owner: Silvio Ubaldino
affects: [mobile, web]
parents: [REQ-001]
children: [SPEC-010@web, SPEC-011@mobile]
related: [AYD-004, AYD-007, AYD-009, AYD-010, GLO]
tags: [invoice, statement, import, ux, timeout]
superseded_by: null
---

# AYD-012: Confirm do import com resultado desconhecido

> Origem: **U-131**. A issue é do mobile, mas o **web foi conferido e se comporta igual**. A
> garantia de reenvio seguro vem do AYD-009 e o tempo do servidor, do AYD-010.

## Objetivo

Atende **RF-07**. Quando o app não recebe a resposta do confirm, ele **não sabe** se gravou. A
interface tem que dizer isso, levar o usuário a conferir e só oferecer reenvio quando for seguro.
Vale para fatura e extrato.

Enquanto o envio está em andamento, o usuário **não fica preso na revisão**: pode navegar e é
avisado quando terminar. A versão é leve, só nos clientes: a requisição continua síncrona e vive
enquanto o app ou a aba estiverem abertos.

## Causa (conferida no código)

| Cliente | Hoje |
|---|---|
| mobile | Aborta em 60 s (`src/lib/api/statements.ts:129`). O botão só trava com `isPending` (`StatementReviewScreen.tsx:961`). O timeout vira um toast de erro comum e o botão volta: convite a reenviar |
| web | Mesmo limite de 60 s (`lib/api/statements.ts:109` e `:126`, `hooks/use-statement-import.ts:281`). O toast diz "Erro na confirmação" e o botão volta. O fetch nem é abortado |

Nos dois, o servidor continua gravando. Não há retry automático de mutation: quem reenvia é o
usuário.

**No web, o extrato tem um agravante:** itens associados a recorrência são atualizados e pagos por
chamadas separadas, em paralelo ao `/confirm`. Um reenvio repete essas chamadas, que o AYD-009 não
cobre.

## Repos afetados e papéis

| Repo | Papel nesta feature | SPEC gerada |
|------|---------------------|-------------|
| mobile | Envia sem prender a tela, avisa o desfecho, mostra o estado "sem resposta" e controla o reenvio | SPEC-011@mobile |
| web | Idem, avisa antes de fechar a aba e não repete recorrência já processada | SPEC-010@web |
| api | Nada além do AYD-009 | — |

## Decisões de design

| # | Decisão | Por quê |
|---|---|---|
| 1 | **Três desfechos: sucesso, falha e desconhecido.** Desconhecido nunca aparece como erro. | "Erro" faz o usuário reenviar; a verdade é "não sei". |
| 2 | **No desconhecido, a ação principal é conferir** a fatura ou a carteira, com os dados recarregados do servidor. | É o que responde à dúvida. |
| 3 | **Reenvio só depois do AYD-009 em produção.** Até lá, o confirm daquela revisão fica bloqueado após um desfecho desconhecido. Depois, "Tentar de novo" vira ação secundária e manda **o mesmo payload**. | Reenviar hoje duplica. Com o AYD-009, devolve `created: 0`. |
| 4 | **O estado sobrevive a sair da tela.** A revisão guardada volta como "sem resposta", não como nova. | Senão, fechar e abrir burla o bloqueio. |
| 5 | **O timeout do cliente fica em 60 s.** | O alvo do servidor é 10 s (AYD-010). Aumentar só prolongaria a espera. |
| 6 | **Sem retry automático.** | Reenvio é ação do usuário, com texto claro. |
| 7 | **O envio pertence ao app, não à tela de revisão.** Sair da revisão não cancela nem perde o desfecho. No web, inclui as chamadas de recorrência do extrato. | O usuário não precisa esperar no spinner. |
| 8 | **Um aviso global anuncia o desfecho** (sucesso, falha ou desconhecido) em qualquer tela e leva ao lugar certo. A recarga dos dados acontece mesmo fora da revisão. | Quem saiu da tela precisa saber o que aconteceu. |
| 9 | **App ou aba fechados durante o envio viram "sem resposta".** "Enviando" é gravado na revisão antes da requisição; no web, fechar ou recarregar a aba pede confirmação. | A requisição morre junto com o processo e ninguém recebe a resposta. |
| 10 | **Um import por vez no cliente.** Não se começa outro enquanto um está enviando; um sem resposta precisa ser resolvido ou descartado antes. | Evita enviar o mesmo arquivo de novo e perder a revisão guardada. |

## Contratos (fonte da verdade)

Nenhum endpoint novo. Classificação comum aos dois clientes, feita por status e tipo de falha,
nunca pela mensagem:

| Resposta do confirm | Desfecho | Interface |
|---|---|---|
| `200` | sucesso | Resultado atual. Com `created: 0` e `already_imported > 0`: "Este import já estava salvo" |
| `400`, `401`, `403`, `404`, `422` | falha | Mostra o erro e libera corrigir e enviar de novo |
| `409 import_in_progress` | em andamento | Mesma tela do desconhecido, com "Ainda estamos processando" |
| Timeout do cliente, queda de rede, resposta ilegível, qualquer `5xx` | **desconhecido** | Tela abaixo |

Todo `5xx` cai em desconhecido porque o cliente não distingue o erro da api do `502`/`504` do
proxy.

**Antes do AYD-009**, um `403` ou `422` no meio do import também pode ter gravado parte. Na fase 1,
falhas com esses status recarregam os dados e pedem para conferir antes de reenviar.

**Textos de referência** (cada cliente adapta aos seus idiomas):

- Título: "Ainda não temos a confirmação"
- Fatura: "A importação pode ainda estar sendo processada. Confira a fatura antes de tentar de
  novo."
- Extrato: "A importação pode ainda estar sendo processada. Confira os lançamentos da carteira
  antes de tentar de novo."
- Ação principal: "Ver fatura" ou "Ver lançamentos"
- Ação secundária, só na fase 2: "Tentar de novo", com "Itens já salvos não serão duplicados"

**Envio em andamento:** a revisão reaberta volta como "Enviando", com confirmar, edição e
descarte bloqueados.

**Aviso global**, com o app ou a aba abertos:

| Desfecho | Aviso leva a |
|---|---|
| sucesso | fatura ou lançamentos |
| falha | revisão, com o erro e liberada para corrigir |
| desconhecido ou em andamento (`409`) | revisão no estado "sem resposta" |

**Dados recarregados** no sucesso e no desconhecido: movimentações, faturas, cartões e carteiras.
Hoje o mobile não recarrega cartões ao importar fatura, e o web não recarrega faturas e cartões
quando só há itens novos.

**Reenvio não é novo upload.** A segurança do AYD-009 vale para o mesmo payload. Ler o arquivo de
novo pode gerar descrições diferentes e escapar do hash. Por isso a revisão é preservada e a tela
não sugere importar o arquivo outra vez.

**Recorrência no web:** o reenvio não repete atualização e pagamento já concluídos, e "já está
paga" conta como concluído.

## Fluxo cross-repo

```mermaid
stateDiagram-v2
  [*] --> Revisao
  Revisao --> Enviando: confirmar
  Enviando --> Enviando: sair e voltar
  Enviando --> SemResposta: app ou aba fechados
  Enviando --> Sucesso: 200
  Enviando --> Revisao: 4xx (falha)
  Enviando --> SemResposta: timeout, rede, 5xx, 409
  SemResposta --> Conferencia: ver fatura ou lançamentos
  Conferencia --> SemResposta: voltar
  SemResposta --> Enviando: tentar de novo (fase 2)
  SemResposta --> [*]: descartar revisão
  Sucesso --> [*]
```

## Critérios de aceite

```gherkin
Cenário: timeout no confirm de fatura
  Quando o confirm passa de 60 s sem resposta
  Então o app mostra "Ainda não temos a confirmação", não um erro
  E a ação principal abre a fatura com dados recarregados
  E o botão de confirmar não volta ao estado normal

Cenário: timeout no confirm de extrato
  Então o comportamento é o mesmo, levando aos lançamentos da carteira

Cenário: navegar durante o envio
  Dado um confirm em andamento
  Quando saio da revisão para outra tela
  Então o envio continua
  E um aviso global informa o desfecho quando terminar
  E no sucesso os dados são recarregados

Cenário: reabrir a revisão durante o envio
  Dado um confirm em andamento
  Quando volto para a revisão
  Então ela aparece como "Enviando", com confirmar, edição e descarte bloqueados

Cenário: falha fora da revisão
  Dado que saí da revisão durante o envio
  Quando o confirm falha com 4xx
  Então o aviso leva de volta à revisão, com os itens preservados

Cenário: app ou aba fechados durante o envio
  Dado um confirm em andamento
  Quando o app é encerrado ou a aba é fechada, e eu volto depois
  Então a revisão está no estado sem resposta

Cenário: fechar a aba durante o envio (web)
  Dado um confirm em andamento
  Quando tento fechar ou recarregar a aba
  Então o navegador pede confirmação

Cenário: sair e voltar para a revisão
  Dado um import sem resposta
  Quando fecho e reabro a revisão
  Então ela continua no estado sem resposta

Cenário: reenvio seguro (fase 2)
  Dado um import que foi salvo mas ficou sem resposta
  Quando toco em "Tentar de novo"
  Então nenhum item é duplicado
  E o app informa que o import já estava salvo

Cenário: erro definitivo (fase 2)
  Quando a api responde 422
  Então o app mostra o erro e permite corrigir e reenviar
```

## Plano faseado

| Fase | Entrega | Depende de |
|---|---|---|
| 1 | Envio que não prende a tela, aviso global, desfecho desconhecido, conferência, reenvio bloqueado, estado persistido e recarga, em web e mobile | nada; pode sair já |
| 2 | "Tentar de novo", `409` e `already_imported` | AYD-009 fase 1 e AYD-010 em produção |

As duas fases saem na mesma entrega de web e mobile. **Ordem de deploy: a api com o AYD-009 e o
AYD-010 vai para produção antes dos clientes**; por isso o reenvio bloqueado da decisão 3 não chega a
ser implementado.

## Riscos e mitigações

| Risco | Mitigação |
|---|---|
| Versão antiga do mobile continua reenviando | AYD-009 protege no servidor, sem depender do cliente |
| Na fase 1, o import falhou de verdade e o usuário fica preso | "Descartar revisão" continua disponível; o texto manda conferir antes de recomeçar |

## Decisões relacionadas

- **AYD-009:** garantia de reenvio, `409 import_in_progress` e `already_imported`.
- **AYD-010:** alvo de tempo que sustenta os 60 s.

## Fora de escopo / questões em aberto

- [ ] **Q1:** o web poderia mandar a recorrência dentro do `/confirm` (`recurrence_id`, que a api já
      aceita e o mobile já usa), tudo numa transação só. Recomendado, em SPEC própria do web.
- **Fora de escopo:** fila ou worker na api, push ou notificação do sistema, barra de progresso e
  acompanhar o envio com o app ou a aba fechados.
- Consultar o andamento do import por endpoint: desnecessário com o alvo do AYD-010.
