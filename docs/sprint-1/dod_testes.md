# Definition of Done e testes da Sprint 1

O checklist geral está em [`dor_dod.md`](../dor_dod.md). Os itens abaixo resumem a conferência de fechamento da Sprint 1, cujas histórias estão em [`backlog.md`](./backlog.md).

## Definition of Done da Sprint

- [x] Cada entrega foi integrada por Pull Request na `develop`
- [x] Telas e CRUDs básicos funcionando com a API
- [x] Migrações do banco versionadas (Alembic)
- [x] Rotas protegidas exigem login e respeitam o perfil do usuário
- [x] Cadastros da Sprint disponíveis: funcionários internos, freelancer (pré-cadastro e conclusão), empresas, workflows e tabela de preços
- [x] Backlog e MVP da Sprint documentados

## Verificação

- **Testes automatizados** do backend (pytest) cobrindo autenticação e os cadastros da Sprint.
- **Teste manual** de cada cadastro, por perfil (administrador, gestor, atendimento e freelancer), na demonstração da Sprint.
