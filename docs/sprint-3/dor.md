# DoR da Sprint 3 — critérios de aceitação por User Story

Cada história entrou na Sprint com o checklist do [DoR](../dor_dod.md#dor--definition-of-ready) cumprido: descrição clara, critérios de aceitação escritos, regras de negócio claras, estimativa, sem dependência bloqueadora e modelo de dados disponível ([Modelagem do Banco](../modelagem_banco.md)). Os critérios abaixo foram verificados na demonstração.

| Rank | User Story | Critérios de aceitação | Regras de negócio | Mensagens |
|---:|---|---|---|---|
| 19 | Bot de dúvidas | O visitante abre o chat na página pública, faz perguntas sobre serviços, idiomas e preços e recebe resposta. | O assistente só responde sobre os serviços; a chave do Gemini fica só no backend. | Aviso de erro se o assistente estiver indisponível. |
| 20 | Fatura de pagamento ao freelancer | O financeiro cria a fatura com descrição e valor, gera o PDF e envia ao e-mail do tradutor. | Número de fatura único; valor positivo; vínculo opcional com projeto e etapa. | Confirmação de envio; erro de e-mail não configurado. |
| 21 | Fatura de venda ao cliente | A fatura é gerada em PDF a partir do orçamento aprovado e enviada ao e-mail do cliente. | Uma fatura por orçamento; só orçamento aprovado gera fatura. | Confirmação de envio; erro se já existe fatura. |
| 22 | Controle das alterações (aprovar/reprovar entrega) | O gestor aprova ou reprova a entrega de uma etapa; ao reprovar, informa o motivo, que o tradutor vê. As ações ficam registradas na trilha de auditoria. | Só o gestor decide; a reprovação exige comentário; a etapa volta a "em andamento". | Confirmação da decisão; erro se o comentário estiver vazio. |
| 23 | E-mail do orçamento | O atendente envia o PDF do orçamento ao cliente, com botões para aprovar ou recusar. | O link de decisão vale só para o orçamento enviado. | Confirmação de envio; erro se o e-mail do cliente falhar. |
| 24 | Painel do administrador | O administrador vê indicadores de requisições, orçamentos, projetos e financeiro, e o resumo de projetos. | Só o administrador acessa o painel. | Mensagem de carregamento e de falha por bloco. |

Artefatos relacionados: telas por perfil descritas no [Manual do Usuário](../user_manual.md), dados em [Modelagem do Banco](../modelagem_banco.md), estratégia de testes em [DoR e DoD](../dor_dod.md) (testes automatizados, lint, checagem de tipos e teste manual da demonstração).
