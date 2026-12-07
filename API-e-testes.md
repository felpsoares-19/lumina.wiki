# API e testes

## Endpoints principais

| Método | Rota | Finalidade |
|---|---|---|
| `GET` | `/api/health` | Verifica a API e o modo de armazenamento. |
| `POST` | `/api/auth/register` | Cria conta; atualmente permite informar o papel no cadastro. |
| `POST` | `/api/auth/login` | Autentica e retorna token. |
| `GET` | `/api/auth/me` | Retorna usuário autenticado. |
| `GET` | `/api/dashboard` | Resumo do dashboard. |
| `GET`, `POST`, `PATCH` | `/api/members` | Consulta, criação e atualização de membros. |
| `GET`, `POST`, `PATCH` | `/api/transactions` | Consulta, criação, atualização e filtros de lançamentos. |
| `PATCH` | `/api/transactions/:id/transfer` | Marca ou desmarca transferência ao sistema oficial. |
| `GET`, `POST`, `PATCH` | `/api/receipts` | Consulta, envio e vínculo de comprovantes. |
| `GET` | `/api/reports` | Resumo de relatório por período. |
| `GET`, `POST` | `/api/reconciliation` | Consulta e conclusão da conciliação. |

As rotas protegidas usam `Authorization: Bearer <token>`. O perfil `fechamento` altera o estado de transferência e conclui o fechamento; consulte a ressalva de cadastro na página [Segurança e limitações](Seguranca-e-limitacoes). O contrato/resumo está em [docs/api-contract.md](https://github.com/felpsoares-19/lumina/blob/main/docs/api-contract.md).

A exportação CSV é feita pela interface no navegador; não há rota CSV na API. A opção de imprimir depende do navegador, sem geração server-side de PDF.

## Suíte

Execute:

```bash
npm test
```

Há testes de API/RBAC em `tests/api.test.js` e testes de regras financeiras em `tests/finance.test.js`. A suíte registrada no checkout mais recente passou com 14 testes. Como os testes usam stores em memória, não demonstram persistência ou comportamento do banco PostgreSQL para dados financeiros.
