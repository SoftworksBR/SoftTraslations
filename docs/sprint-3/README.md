# Sprint 3 — Documentação da Sprint

**Período:** 02/11/2026 a 22/11/2026.

**Objetivo:** completar o fluxo financeiro e de acompanhamento do sistema (faturas, comunicação com o cliente, assistente virtual, aprovação de entregas e painel administrativo) e refinar a operação diária da equipe (designação de tradutores, edição de orçamentos e convites).

**Meta da Sprint:** como a equipe não definiu um subconjunto menor, todas as User Stories abaixo são Meta, conforme a regra do Product Owner.

**Capacidade da equipe:** 68 horas de tarefas planejadas (detalhadas na seção [Tarefas da Sprint](./backlog.md#tarefas-da-sprint)), distribuídas entre os 5 integrantes do time, com tarefas de no máximo 4 horas, conforme o guia do Product Owner. A Sprint 3 tem 3 semanas (02/11 a 22/11/2026) e 55 pontos de história.

**Priorização:** as histórias da Sprint 3 são de prioridade Média e Baixa (ranks 19 a 24), pois as histórias de prioridade Alta (ranks 1 a 12) foram entregues nas Sprints 1 e 2. Os refinamentos da seção [Melhorias e refinamentos](./backlog.md#melhorias-e-refinamentos) complementam funcionalidades de prioridade Alta já existentes (designação de tradutores, orçamentos e convites) e foram planejados junto às histórias, para aumentar a qualidade do que o cliente recebe.

Checklists usados: [DoR e DoD](../dor_dod.md). Modelo de dados: [Modelagem do Banco](../modelagem_banco.md). Backlog completo do produto: [README](../../README.md#backlog).

## Documentos desta Sprint

| Documento | Conteúdo |
|---|---|
| [Backlog da Sprint](./backlog.md) | Tarefas com horas e responsáveis, melhorias e Pull Requests |
| [DoR](./dor.md) | Critérios de aceitação, regras de negócio e mensagens de cada história |
| [DoD e testes](./dod_testes.md) | Definition of Done e verificação da Sprint |

## Backlog da Sprint

| Rank | Prioridade | User Story | Estimativa | Entrega (Pull Requests) |
|---:|---|---|---:|---|
| 19 | Média | Como cliente, quero um auxílio de bots para tirar dúvidas pontuais, para obter respostas rápidas sobre serviços, idiomas e prazos sem depender do horário de atendimento. | 13 | #57, #60, #62 |
| 20 | Média | Como financeiro, quero criar a fatura de compra referente ao pagamento de um freelancer, para formalizar o valor devido a ele. | 8 | #61 |
| 21 | Média | Como financeiro, quero criar a fatura de venda de um serviço finalizado, para ter um documento-guia para o sistema externo de nota fiscal. | 8 | #64 |
| 22 | Média | Como gestor, quero controlar as alterações dos projetos, para garantir a rastreabilidade das ações realizadas. | 13 | #65 |
| 23 | Média | Como atendente, quero enviar um email referente ao orçamento, para que o cliente tenha a confirmação do início do projeto. | 8 | #63 |
| 24 | Baixa | Como administrador, quero consultar requisições, orçamentos, ordens de serviço e financeiro, para acompanhar o desempenho do negócio. | 5 | #69 |

**Total estimado:** 55 story points (rank 19 a 24).

## MVP da Sprint 3

1. **Financeiro (itens 20 e 21):** fatura de pagamento ao tradutor e fatura de
   venda ao cliente, em PDF e enviadas por e-mail.
2. **Comunicação com o cliente (itens 19 e 23):** envio do orçamento por
   e-mail com botões para aprovar ou recusar, e assistente virtual na página
   pública para dúvidas pontuais.
3. **Rastreabilidade (item 22):** trilha de auditoria das ações sobre
   solicitações, orçamentos, projetos e etapas.
4. **Acompanhamento (item 24):** painel do administrador com indicadores de
   requisições, orçamentos, projetos e financeiro.
5. **Refinamentos da operação:** aprovação ou reprovação da entrega pelo gestor,
   filtro de tradutores por idioma, edição do orçamento com anexos e oferta da
   etapa a até dois tradutores.
