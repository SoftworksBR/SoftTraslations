# Backlog da Sprint 3

**Período:** 02/11/2026 a 22/11/2026. Visão geral, Meta e histórias em [`README.md`](./README.md); critérios de aceitação em [`dor.md`](./dor.md); fechamento em [`dod_testes.md`](./dod_testes.md).

## Tarefas da Sprint

Tarefas técnicas, estimadas em horas, criadas no primeiro dia da Sprint. A planilha de tarefas (`Sprint_3_Tarefas.xlsx`) é a fonte do acompanhamento diário.

### US1 (rank 19) — Como cliente, quero um auxílio de bots para tirar dúvidas pontuais, para obter respostas rápidas sobre serviços, idiomas e prazos sem depender do horário de atendimento.

| Tarefa | Responsável | Horas | Início | Entrega | Previsão |
|---|---|---:|---|---|---|
| Integrar agente ao front da aplicação | Igor | 4h | 10/11 | 11/11 | 11/11 |
| Implementar agente de auxílio na landingpage | Igor | 6h | 06/11 | 10/11 | 11/11 |

### US2 (rank 20) — Como financeiro, quero criar a fatura de compra referente ao pagamento de um freelancer, para formalizar o valor devido a ele.

| Tarefa | Responsável | Horas | Início | Entrega | Previsão |
|---|---|---:|---|---|---|
| Criar fatura de pagamento em pdf | Tiago | 5h | 08/11 | 09/11 | 10/11 |
| Enviar fatura para email do freelancer | Tiago | 3h | 06/11 | 09/11 | 09/11 |

### US3 (rank 21) — Como financeiro, quero criar a fatura de venda de um serviço finalizado, para ter um documento-guia para o sistema externo de nota fiscal.

| Tarefa | Responsável | Horas | Início | Entrega | Previsão |
|---|---|---:|---|---|---|
| Criar fatura de pagamento em pdf | Igor | 5h | 14/11 | 15/11 | 16/11 |
| Enviar fatura para email do cliente | Igor | 3h | 14/11 | 15/11 | 16/11 |

### US4 (rank 22) — Como gestor, quero controlar as alterações dos projetos, para garantir a rastreabilidade das ações realizadas.

| Tarefa | Responsável | Horas | Início | Entrega | Previsão |
|---|---|---:|---|---|---|
| Criar a função do gestor de aprovar ou reprovar entrega do freelancer | Guilherme | 4h | 10/11 | 16/11 | 14/11 |
| Colocar comentarios se reprovar | Guilherme | 4h | 10/11 | 16/11 | 14/11 |

### US5 (rank 23) — Como atendente, quero enviar um email referente ao orçamento, para que o cliente tenha a confirmação do início do projeto.

| Tarefa | Responsável | Horas | Início | Entrega | Previsão |
|---|---|---:|---|---|---|
| enviar pdf do orçamento aprovado pro cliente | Igor | 3h | 12/11 | 14/11 | 14/11 |

### US6 (rank 24) — Como administrador, quero consultar requisições, orçamentos, ordens de serviço e financeiro, para acompanhar o desempenho do negócio.

| Tarefa | Responsável | Horas | Início | Entrega | Previsão |
|---|---|---:|---|---|---|
| Melhorar dashboard (já tem de frelancers ocupados, colocar os projetos) | Mariana | 4h | 10/11 | 21/11 | 14/11 |

### Melhorias e refinamentos

Itens pedidos durante a Sprint a partir do uso do sistema e das revisões da equipe.

| Tarefa | Responsável | Horas | Início | Entrega | Previsão |
|---|---|---:|---|---|---|
| Permitir o cliente selecionar +de um idioma na tradução | Fábio | 1h | 10/11 | 10/11 | 10/11 |
| Gestor poder selecionar + de um tradutor por tarefa (isso é um convite pro tradutor) | Mariana | 6h | — | — | — |
| Tradutor poder recusar convite de serviço (e se aceitar bloquear os outros convites dos outros tradutores) | Fábio | 4h | 05/11 | 05/11 | 05/11 |
| Atendente poder arterar o orçamento (preço, adicionar arquivos posteriores) | Mariana | 8h | — | — | — |
| na hora do gestor designar tradutor pra tarefa filtrar por caracteristicas do orçamento (tipo de tradução, idioma, proeficiência) | Mariana | 5h | 16/11 | 21/11 | 19/11 |
| Na hora do cliente selecionar idioma mudar para lista com pesquisa ao inves de selecionar itens como esta (como o cara falou que tem idioma pra caramba tipo 8 Inglês diferentes) | Igor | 3h | 16/11 | 17/11 | 16/11 |

**Total de horas planejadas na Sprint:** 68h.

## Entregas relacionadas às melhorias

| Melhoria | Pull Request |
|---|---|
| Seleção de vários idiomas de destino em uma solicitação | #67 |
| Filtros nas solicitações | #68 |
| Tradutor aceita ou recusa o convite de uma etapa | #59 |
| Filtro de tradutores por idioma na designação de etapas | #70 |
| Atendente altera o orçamento e anexa documentos depois de criado | #71 |
| Gestor convida um tradutor adicional por etapa (colaborador com aceite) | #72 |
| Etapa oferecida a até dois tradutores: o primeiro que aceitar fica com ela e a recusa de um não tira a oferta do outro | #77 |
