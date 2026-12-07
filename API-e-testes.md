# API e testes

## Endpoints principais

| Método | Rota | Finalidade |
|---|---|---|
| `GET` | `/api/health` | Verifica a API e o modo de armazenamento. |
| `POST` | `/api/auth/register` | Cria conta (nome, e-mail, senha de no mínimo 8 caracteres, perfil). |
| `POST` | `/api/auth/login` | Autentica e retorna token. |
| `GET` | `/api/auth/me` | Retorna usuário autenticado, incluindo espaço e perfil. |
| `POST` | `/api/church` | Cria o espaço de igreja e gera o código de acesso (uma vez por usuário). |
| `POST` | `/api/church/join` | Vincula o usuário a um espaço existente pelo código de acesso. |
| `GET` | `/api/church` | Retorna o espaço do usuário (nome e código). |
| `GET` | `/api/dashboard` | Resumo do dashboard. |
| `GET`, `POST`, `PATCH` | `/api/members` | Consulta, criação e atualização de membros. |
| `GET`, `POST`, `PATCH` | `/api/transactions` | Consulta, criação, atualização e filtros de lançamentos. |
| `PATCH` | `/api/transactions/:id/transfer` | Marca ou desmarca transferência ao sistema oficial. |
| `GET`, `POST`, `PATCH` | `/api/receipts` | Consulta, envio e vínculo de comprovantes. |
| `GET` | `/api/reports` | Resumo de relatório por período. |
| `GET`, `POST` | `/api/reconciliation` | Consulta e conclusão da conciliação. |

As rotas protegidas usam `Authorization: Bearer <token>` (JWT de 8h). As rotas de dados exigem vínculo com um espaço de igreja: sem vínculo retornam `409 NO_CHURCH`; o perfil `fechamento` altera o estado de transferência e conclui o fechamento. O contrato/resumo completo está em [docs/api-contract.md](https://github.com/felpsoares-19/lumina/blob/main/docs/api-contract.md).

A exportação CSV é feita pela interface no navegador; não há rota CSV na API. A opção de imprimir depende do navegador, sem geração server-side de PDF.

## Suíte

Execute:

```bash
npm test
```

Há testes de API/RBAC em `tests/api.test.js` e testes de regras financeiras em `tests/finance.test.js` — 15 testes, incluindo o fluxo de espaço de igreja (criar, entrar com código, dados compartilhados e bloqueios `NO_CHURCH`/`ALREADY_IN_CHURCH`/código inválido). Em modo `memory`, os testes não exercitam o caminho PostgreSQL; falta cobri-lo com banco de teste.
