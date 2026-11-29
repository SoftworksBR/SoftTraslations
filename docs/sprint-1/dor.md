# DoR da Sprint 1 — critérios de aceitação por User Story

Cada história entrou na Sprint com o checklist do [DoR](../dor_dod.md#dor--definition-of-ready) cumprido: descrição clara, critérios de aceitação escritos, regras de negócio claras, estimativa e sem dependência bloqueadora. As histórias estão em [`backlog.md`](./backlog.md).

| ID | Rank | User Story | Critérios de aceitação | Regras de negócio | Mensagens |
|---|---:|---|---|---|---|
| S1-1 | 1 | Cadastro de funcionários internos | O administrador cadastra um Gestor, um Atendente ou outro Administrador informando nome, e-mail, perfil e senha inicial; o usuário entra e vê o menu do seu perfil. | Só o administrador cadastra; o e-mail é único em todo o sistema; o usuário novo entra ativo. | Confirmação de cadastro; erro de e-mail repetido. |
| S1-2 | 2 | Pré-cadastro do freelancer | O gestor informa nome, sobrenome e e-mail do freelancer; ele aparece na lista de tradutores com a conta pendente. | Só o gestor pré-cadastra; o e-mail é único; o freelancer pendente ainda não recebe trabalho. | Confirmação de pré-cadastro; erro de e-mail repetido. |
| S1-3 | 3 | Conclusão do cadastro pelo freelancer | O freelancer pendente entra e completa o perfil: data de nascimento, telefone, especialização, valor por hora, apresentação e idiomas de origem e de destino. | Data de nascimento (AAAA-MM-DD) e telefone são obrigatórios; os idiomas vêm da lista cadastrada pelo administrador. | Confirmação de perfil salvo; erro de data em formato inválido. |
| S1-4 | 4 | Ativação do cadastro | Ao salvar o perfil, a conta deixa de ser pendente e o freelancer passa a acessar as telas de tradutor. | A ativação é automática; não há aprovação manual. | Confirmação de cadastro concluído. |
| S1-5 | 5 | Cadastro de empresas clientes | O atendimento cadastra uma empresa cliente com seus dados e contatos e a encontra na lista. | Só o atendimento gerencia clientes; o CNPJ, quando informado, é único. | Confirmação de cadastro; erro de empresa já cadastrada. |
| S1-6 | 6 | Modelos de workflow | O gestor cadastra etapas reutilizáveis, monta uma trilha com ao menos uma etapa e consegue editar e excluir. | A trilha exige nome e ao menos uma etapa; a ordem das etapas é mantida. | Confirmação de salvamento; erro de trilha sem etapas. |
| S1-7 | 7 | Tabela de preços | O administrador cadastra o preço por palavra de um serviço para um par de idiomas e o vê na lista. | Só o administrador altera preços; origem e destino devem ser diferentes; só idiomas e serviços ativos; uma entrada por serviço e par de idiomas. | Confirmação de preço salvo; erro de combinação já existente. |

Artefatos relacionados: modelo de dados em [Modelagem do Banco](../modelagem_banco.md) e telas por perfil no [Manual do Usuário](../user_manual.md).
