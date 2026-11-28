# Documentação do SoftTranslations

Esta pasta reúne a documentação do projeto. Os documentos **gerais** ficam aqui,
na raiz de `docs/`, e os documentos de cada Sprint ficam na pasta da própria
Sprint.

## Documentos gerais

| Documento | Conteúdo |
|---|---|
| [Manual de Instalação](./installation_manual.md) | Como instalar, configurar e executar o backend e o frontend |
| [Manual do Usuário](./user_manual.md) | Fluxos de cada perfil de usuário e limitações conhecidas |
| [Modelagem do Banco de Dados](./modelagem_banco.md) | Diagramas, dicionário de tabelas, regras e migrations |
| [Fluxo solicitação–orçamento–projeto](./fluxo_orcamento_projetos.md) | Notas técnicas do fluxo principal do sistema |
| [DoR e DoD](./dor_dod.md) | Checklists de Definition of Ready e Definition of Done |
| [Estratégia de Branch](./estrategia_branch.md) | Branches, fluxo de trabalho e regras de integração |
| [Padrão de Mensagens de Commit](./padrao_commits.md) | Formato dos commits e dos títulos de Pull Request |

A documentação da API está em [`backend/README.md`](../backend/README.md) e a do
aplicativo em [`Front-Geral/README.md`](../Front-Geral/README.md).

## Documentação por Sprint

Cada pasta tem os mesmos documentos: visão geral (`README.md`), `backlog.md`,
`dor.md` e `dod_testes.md`.

| Sprint | Período | Pasta | Documentos |
|---|---|---|---|
| 1 | 07/09/2026 a 27/09/2026 | [`sprint-1/`](./sprint-1/README.md) | [Backlog](./sprint-1/backlog.md), [DoR](./sprint-1/dor.md), [DoD e testes](./sprint-1/dod_testes.md) |
| 2 | 05/10/2026 a 25/10/2026 | [`sprint-2/`](./sprint-2/README.md) | [Backlog](./sprint-2/backlog.md), [DoR](./sprint-2/dor.md), [DoD e testes](./sprint-2/dod_testes.md) |
| 3 | 02/11/2026 a 22/11/2026 | [`sprint-3/`](./sprint-3/README.md) | [Backlog](./sprint-3/backlog.md), [DoR](./sprint-3/dor.md), [DoD e testes](./sprint-3/dod_testes.md) |

O Backlog do Produto está no [README principal](../README.md#backlog); o MVP de
cada Sprint está no `README.md` da respectiva pasta.
