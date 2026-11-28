
# SoftTranslations

## Gerenciamento de serviços de tradução

O SoftTranslations é uma aplicação desenvolvida pela equipe **SoftworksBR**
em parceria com a **Aliança Traduções**, no projeto de Aprendizagem por
Projetos Integrados (API) da Fatec São José dos Campos, 2026-2. O produto
organiza as solicitações de tradução e o fluxo de trabalho interno de uma
agência de tradução. O projeto inclui um frontend responsivo em Expo/React
Native (web e dispositivos móveis) e uma API FastAPI.

---
## 📖 Sumário

- [Sobre o Projeto](#about)
- [Descrição do Desafio](#challenge)
- [Recursos disponíveis](#available-features)
- [Backlog do Produto](#backlog)
- [Cronograma de evolução](#timeline)
- [Sprints](#sprints)
- [Tecnologias Utilizadas](#tecnologies)
- [Estrutura do Projeto](#structure)
- [Como executar, usar e testar](#run)
- [Manuais e documentação](#documents)
- [Autores](#authors)

---

## <span id="about">Sobre o Projeto</span>

O sistema organiza solicitações públicas, propostas de orçamento e projetos
com etapas de trabalho. O acesso interno é separado por perfis de
administrador, atendimento, gestor de projetos e tradutor freelancer.

## <span id="challenge">Descrição do Desafio</span>

**Parceiro:** Aliança Traduções. **Desafio:** desenvolvimento da base de um
sistema de gestão da tradução (TBMS, *Translation Business Management System*)
para uma agência de tradução.

**A dor do parceiro:** um TBMS é o sistema principal, usado pela maioria dos
colaboradores e freelancers de uma agência. Existem poucos no mercado e menos
ainda nacionais; as opções mais completas são muito caras, e por isso as
agências costumam desenvolver os próprios sistemas. A Aliança Traduções quer um
sistema completo, com uma base que comporte todas as funcionalidades desejadas,
tendo a Plunet, um dos principais TBMS do mercado, como referência.

**Requisitos não funcionais do desafio:** Manual de Instalação e Manual do
Usuário (obrigatórios, no Git); documentação da API; modelagem do banco de
dados; aplicação para plataforma móvel em TypeScript, React e React Native,
com banco relacional e NoSQL acessados por ORM.

## <span id="available-features">Recursos disponíveis</span>

- Formulário público para envio de solicitação de tradução, com vários idiomas
  de destino e anexos, e assistente virtual (chat) para tirar dúvidas.
- Consulta de solicitações, com filtros, e criação, edição e envio do
  orçamento por e-mail (PDF) pelo atendimento; o cliente aprova ou recusa pelo
  link recebido.
- Fatura de venda ao cliente e fatura de pagamento ao tradutor, em PDF e por
  e-mail.
- Criação de projeto a partir de orçamento aprovado e associação a trilhas de
  workflow; cadastro de etapas reutilizáveis e trilhas.
- Designação de tradutores por etapa, com filtro por idiomas, aceite ou
  recusa do tradutor e oferta da etapa a até dois tradutores (o primeiro que
  aceitar fica com ela).
- Entrega de arquivos pelo tradutor e aprovação ou reprovação da entrega pelo
  gestor.
- Painel do administrador com indicadores, e gerenciamento de contas internas.
- Trilha de auditoria das ações (MongoDB).

O [Manual do Usuário](docs/user_manual.md) registra os fluxos de cada perfil e
as limitações conhecidas; o [Manual de Instalação](docs/installation_manual.md)
descreve como executar o projeto.

---

# 📋 <span id="backlog">Backlog do Produto</span>

> **Estimativa:** esforço relativo em story points (sequência de Fibonacci), definido pelo Product Owner a partir da complexidade de cada história e das estimativas de horas das tarefas de cada Sprint.

O backlog abaixo é o planejamento do produto, não uma lista de recursos
garantidamente implementados. Consulte a seção [Recursos disponíveis](#available-features)
e os manuais para entender o que pode ser utilizado hoje.

| Rank | Prioridade | User Story | Estimativa | Sprint |
|---:|---|---|---:|---|
| 1 | Alta | Como administrador, quero cadastrar os funcionários internos, informando seus dados e o perfil de acesso, para organizar o acesso da equipe ao sistema. | 5 | Sprint 1 |
| 2 | Alta | Como gestor de projeto, quero pré-cadastrar um freelancer com seus dados básicos, para convidá-lo a completar o cadastro e se juntar à equipe de prestadores. | 5 | Sprint 1 |
| 3 | Alta | Como freelancer, quero completar meu cadastro informando tipo (tradutor/revisor/formatador/intérprete), habilidades, idiomas e documentos comprobatórios, para finalizar minha entrada na base de prestadores. | 8 | Sprint 1 |
| 4 | Alta | Como freelancer, quero que meu cadastro seja ativado automaticamente quando eu completar minhas informações, para acessar o sistema sem esperar uma aprovação manual. | 3 | Sprint 1 |
| 5 | Alta | Como atendimento, quero cadastrar empresas clientes com seus departamentos e contatos, para organizar quem solicita os serviços. | 5 | Sprint 1 |
| 6 | Alta | Como gestor de projeto, quero cadastrar e editar modelos de workflow reutilizáveis, com suas etapas e o tipo de freelancer necessário em cada uma, para agilizar a montagem de novos projetos. | 8 | Sprint 1 |
| 7 | Alta | Como administrador, quero cadastrar tabelas de preço por par de idioma e itens adicionais, para uso na montagem de orçamentos. | 5 | Sprint 1 |
| 8 | Alta | Como atendimento, quero criar um orçamento a partir de uma Requisição ou solicitação do cliente, para formalizar o pedido de serviço. | 8 | Sprint 2 |
| 9 | Alta | Como atendimento, quero registrar a aprovação do orçamento pelo cliente, para gerar a ordem de serviço. | 5 | Sprint 2 |
| 10 | Alta | Como gestor de projeto, quero definir as etapas de uma ordem de serviço a partir de um modelo de workflow, para estruturar o projeto. | 8 | Sprint 2 |
| 11 | Alta | Como gestor de projeto, quero selecionar ou atribuir freelancers para cada etapa, escolhendo entre atribuição automática (melhor posicionado ou primeiro a aceitar) ou manual (requisitar disponibilidade ou atribuição direta), para adequar o método a cada caso. | 13 | Sprint 2 |
| 12 | Alta | Como freelancer, quero visualizar e aceitar os trabalhos disponibilizados a mim, para saber o que preciso executar. | 5 | Sprint 2 |
| 13 | Média | Como freelancer, quero entregar o arquivo referente à minha etapa, para concluir minha parte do trabalho. | 5 | Sprint 2 |
| 14 | Média | Como gestor de projeto, quero que o sistema encaminhe automaticamente o trabalho para o freelancer da próxima etapa assim que uma etapa for entregue, para manter o fluxo sem intervenção manual. | 8 | Sprint 2 |
| 15 | Média | Como gestor de projeto, quero verificar todas as etapas concluídas antes de enviar o resultado final ao cliente, para garantir que nada ficou pendente. | 3 | Sprint 2 |
| 16 | Média | Como freelancer, quero ter acesso apenas à etapa em que fui alocado, para preservar a confidencialidade das demais partes do projeto. | 3 | Sprint 2 |
| 17 | Média | Como atendimento, quero ajustar manualmente o valor final de um orçamento sem alterar a tabela de preço padrão, para atender casos específicos. | 3 | Sprint 2 |
| 18 | Média | Como gestor de projeto, quero visualizar a lista de ordens de serviço sem freelancer atribuído e já atribuídas, para acompanhar a distribuição do trabalho. | 3 | Sprint 2 |
| 19 | Média | Como cliente, quero um auxílio de bots para tirar dúvidas pontuais, para obter respostas rápidas sobre serviços, idiomas e prazos sem depender do horário de atendimento. | 13 | Sprint 3 |
| 20 | Média | Como financeiro, quero criar a fatura de compra referente ao pagamento de um freelancer, para formalizar o valor devido a ele. | 8 | Sprint 3 |
| 21 | Média | Como financeiro, quero criar a fatura de venda de um serviço finalizado, para ter um documento-guia para o sistema externo de nota fiscal. | 8 | Sprint 3 |
| 22 | Média | Como gestor, quero controlar as alterações dos projetos, para garantir a rastreabilidade das ações realizadas. | 13 | Sprint 3 |
| 23 | Média | Como atendente, quero enviar um email referente ao orçamento, para que o cliente tenha a confirmação do início do projeto. | 8 | Sprint 3 |
| 24 | Baixa | Como administrador, quero consultar requisições, orçamentos, ordens de serviço e financeiro, para acompanhar o desempenho do negócio. | 5 | Sprint 3 |
--- 

## 📅 <span id="timeline">Cronograma de evolução</span>

```mermaid
timeline
    title Evolução do SoftTranslations
    Sprint 1 : Fundação da plataforma
             : Cadastro de funcionários e freelancers
             : Empresas, workflows e tabela de preços
    Sprint 2 : Orçamento e ordem de serviço
             : Projetos, etapas e designação de tradutores
             : Entrega de arquivos e acesso por perfil
    Sprint 3 : Faturas, e-mail do orçamento e assistente virtual
             : Auditoria e painel do administrador
             : Aprovação de entregas e oferta a dois tradutores
```

## 🏃 <span id="sprints">Sprints</span>

| Sprint | Período | Objetivo | Documentação |
|---|---|---|---|
| 1 | 07/09/2026 a 27/09/2026 | Fundação da plataforma e solicitações | [Documentação da Sprint 1](docs/sprint-1/README.md) — [Backlog](docs/sprint-1/backlog.md), [DoR](docs/sprint-1/dor.md) e [DoD e testes](docs/sprint-1/dod_testes.md) |
| 2 | 05/10/2026 a 25/10/2026 | Configurações, cadastros, orçamento, projetos e distribuição do trabalho | [Documentação da Sprint 2](docs/sprint-2/README.md) — [Backlog](docs/sprint-2/backlog.md), [DoR](docs/sprint-2/dor.md) e [DoD e testes](docs/sprint-2/dod_testes.md) |
| 3 | 02/11/2026 a 22/11/2026 | Financeiro, comunicação, rastreabilidade e painel | [Documentação da Sprint 3](docs/sprint-3/README.md) — [Backlog](docs/sprint-3/backlog.md), [DoR](docs/sprint-3/dor.md) e [DoD e testes](docs/sprint-3/dod_testes.md) |


---

## 💻 <span id="tecnologies">Tecnologias Utilizadas</span>
<h4 align="center">
  <a href="https://www.typescriptlang.org/"><img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white"></a>
  <a href="https://reactnative.dev/"><img src="https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB"></a>
  <a href="https://expo.dev/"><img src="https://img.shields.io/badge/Expo-000020?style=for-the-badge&logo=expo&logoColor=white"></a>
  <a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"></a>
  <a href="https://fastapi.tiangolo.com/"><img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white"></a>
  <a href="https://www.postgresql.org/"><img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white"></a>
  <a href="https://www.mongodb.com/"><img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white"></a>
  <a href="https://git-scm.com/"><img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white"></a>
  <a href="https://github.com/"><img src="https://img.shields.io/badge/GitHub-121011?style=for-the-badge&logo=github&logoColor=white"></a>
</h4>

| Camada | Tecnologias |
| --- | --- |
| Frontend (web e móvel) | TypeScript, React, React Native, Expo e Expo Router |
| Backend | Python 3.13, FastAPI, SQLAlchemy 2 (ORM assíncrono), Alembic, Pydantic |
| Banco relacional | PostgreSQL |
| Banco NoSQL | MongoDB (auditoria e logs técnicos) |
| Assistente virtual | Google Gemini, por meio do Google ADK |
| Qualidade | pytest, ruff, ESLint e checagem de tipos do TypeScript |
| Versionamento | Git e GitHub, com Pull Requests e revisão de código |

---

## 🗂️ <span id="structure">Estrutura do Projeto</span>

```text
SoftTraslations/
├── backend/                 API FastAPI
│   ├── alembic/versions/    migrações do banco relacional
│   ├── src/
│   │   ├── routes/          endpoints
│   │   ├── controllers/     entrada e saída das rotas
│   │   ├── services/        regras de negócio
│   │   ├── repositories/    acesso ao banco
│   │   ├── models/          tabelas (SQLAlchemy)
│   │   ├── schemas/         validação e respostas (Pydantic)
│   │   └── agents/          assistente virtual
│   └── tests/               testes automatizados
├── Front-Geral/             aplicativo Expo / React Native
│   ├── app/                 telas por perfil (atendente, gestor, tradutor, admin)
│   ├── components/          componentes reutilizáveis
│   └── services/            chamadas à API
└── docs/                    documentação (geral na raiz; sprint-1/, sprint-2/ e sprint-3/)
```

---

## ▶️ <span id="run">Como executar, usar e testar</span>

O passo a passo completo, com Windows e Linux, está no
[Manual de Instalação](docs/installation_manual.md). Em resumo, com PostgreSQL
em execução e um banco `soft_translations_db` criado:

```bash
# Backend (porta 8000)
cd backend
uv sync
cp .env.example .env        # preencha DATABASE_URL, SECRET_KEY e o admin inicial
uv run alembic upgrade head
uv run uvicorn src.main:app --reload

# Frontend (em outro terminal)
cd Front-Geral
npm install
npm run web                 # ou: npx expo start --lan, para o Expo Go
```

- **Usar:** entre com a conta de administrador criada na primeira
  inicialização e siga o [Manual do Usuário](docs/user_manual.md). A
  documentação interativa da API fica em `http://localhost:8000/docs`.
- **Testar o backend:** `cd backend && uv run pytest` e `uv run ruff check .`
- **Testar o frontend:** `cd Front-Geral && npm run lint && npx tsc --noEmit`

---

## 📚 <span id="documents">Manuais e Documentação</span>

Pasta de documentação: [`docs/`](docs/) (índice em [`docs/README.md`](docs/README.md)).

**Documentos gerais**

- [Manual de Instalação](docs/installation_manual.md)
- [Manual do Usuário](docs/user_manual.md)
- [Modelagem do Banco de Dados](docs/modelagem_banco.md)
- [Documentação do backend e da API](backend/README.md)
- [Notas técnicas do fluxo solicitação–orçamento–projeto](docs/fluxo_orcamento_projetos.md)
- [Checklists de DoR e DoD](docs/dor_dod.md)
- [Estratégia de Branch](docs/estrategia_branch.md)
- [Padrão de Mensagens de Commit](docs/padrao_commits.md)

**Documentação por Sprint** (cada pasta tem visão geral, backlog, DoR e DoD)

| Sprint | Visão geral | Backlog | DoR | DoD e testes |
|---|---|---|---|---|
| 1 | [README](docs/sprint-1/README.md) | [backlog](docs/sprint-1/backlog.md) | [dor](docs/sprint-1/dor.md) | [dod_testes](docs/sprint-1/dod_testes.md) |
| 2 | [README](docs/sprint-2/README.md) | [backlog](docs/sprint-2/backlog.md) | [dor](docs/sprint-2/dor.md) | [dod_testes](docs/sprint-2/dod_testes.md) |
| 3 | [README](docs/sprint-3/README.md) | [backlog](docs/sprint-3/backlog.md) | [dor](docs/sprint-3/dor.md) | [dod_testes](docs/sprint-3/dod_testes.md) |

---

## 👥 <span id="authors">Autores</span>

<div align="center">
  <table>
    <tr>
      <th>Foto</th>
      <th>Membro</th>
      <th>Função</th>
      <th>Github</th>
      <th>Linkedin</th>
    </tr>
    <tr>
      <td><img src="https://github.com/IgorAndrade2024.png?size=80" width="64" alt="Igor Mateus de Andrade"></td>
      <td>Igor Mateus de Andrade</td>
      <td>Scrum Master</td>
      <td><a href="https://github.com/IgorAndrade2024/"><img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white"></a></td>
      <td><a href="https://www.linkedin.com/in/igor-andrade-b3b434327"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white"></a></td>
    </tr>
        <tr>
      <td><img src="https://github.com/mariana-lins.png?size=80" width="64" alt="Mariana Lins"></td>
      <td>Mariana Lins</td>
      <td>Product Owner</td>
      <td><a href="https://github.com/mariana-lins/"><img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white"></a></td>
      <td><a href="https://www.linkedin.com/in/mariana-lins8/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white"></a></td>
    </tr>
    <tr>
      <td><img src="https://github.com/guiih0412.png?size=80" width="64" alt="Guilherme Henrique"></td>
      <td>Guilherme Henrique</td>
      <td>Desenvolvedor</td>
      <td><a href="https://github.com/guiih0412"><img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white"></a></td>
      <td><a href="https://www.linkedin.com/in/guilherme-henrique-36b3a0220/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white"></a></td>
    </tr>
    <tr>
      <td><img src="https://github.com/HelionLight.png?size=80" width="64" alt="Tiago Bertolini"></td>
      <td>Tiago Bertolini</td>
      <td>Desenvolvedor</td>
      <td><a href="https://github.com/HelionLight"><img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white"></a></td>
      <td><a href="https://www.linkedin.com/in/tiago-bortolini-772b162b6/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white"></a></td>
    </tr>
    <tr>
      <td><img src="https://github.com/FabioNawa.png?size=80" width="64" alt="Fábio Nawa"></td>
      <td>Fábio Nawa</td>
      <td>Desenvolvedor</td>
      <td><a href="https://github.com/FabioNawa"><img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white"></a></td>
      <td><a href="https://www.linkedin.com/in/f%C3%A1biohnawa/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white"></a></td>
    </tr>
  </table>
</div>
