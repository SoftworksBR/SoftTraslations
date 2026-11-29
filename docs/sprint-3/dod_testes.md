# Definition of Done e testes da Sprint 3

Cada entrega foi revisada por Pull Request e passou pelos testes automatizados (backend), pelo lint e pela checagem de tipos (frontend). Os itens abaixo resumem a conferência final de fechamento.

- [x] Backend: testes automatizados passando
- [x] Frontend: lint e checagem de tipos sem erros
- [x] Migrações sobem do zero até uma única versão (head)
- [x] Rotas protegidas exigem login; só as rotas públicas previstas ficam abertas
- [x] Modelagem do banco documentada
- [x] Estratégia de branch e padrão de commits documentados
- [x] Manual do Usuário atualizado com as funcionalidades da Sprint
- [x] `main` atualizada com a versão final da `develop`

## Verificação

- **Backend:** testes automatizados (pytest); na integração do PR #77 foram 267 testes passando, e o lint (ruff) não apontou erros novos.
- **Frontend:** `npm run lint` e `npx tsc --noEmit` sem erros.
- **Banco:** migrações aplicam do zero até uma única versão (head).
- **Teste manual:** fluxo completo na demonstração, por perfil (cliente, atendimento, gestor, tradutor, financeiro e administrador).
