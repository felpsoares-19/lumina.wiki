# Arquitetura e dados

## Componentes

- `src/`: interface React 18, React Router, componentes e páginas.
- `api/`: API HTTP construída com Express; é também o ponto de entrada configurado para a Vercel.
- `tests/`: testes com Vitest e Supertest.
- `scripts/dev.mjs`: inicia API e Vite juntos no desenvolvimento.
- `vercel.json`: configura build Vite, diretório `dist` e rewrites de `/api`.

## Fluxo local

O frontend usa Vite em `localhost:5173`; chamadas `/api` são encaminhadas para Express em `localhost:3001`. Em implantação, `vercel.json` encaminha `/api/*` para `api/index.js`.

## Armazenamento

Há uma distinção essencial no código atual:

- **Contas de usuário:** quando `LUMINA_STORAGE=postgres`, o módulo de storage usa PostgreSQL para a tabela de usuários e autenticação.
- **Dados financeiros:** membros, lançamentos, comprovantes, conciliações e trilha de auditoria ainda usam uma store em memória com dados sintéticos. Não são persistidos no PostgreSQL.

Por isso, os dados financeiros podem desaparecer ao reiniciar e não são compartilhados com segurança entre instâncias serverless. Configurar `DATABASE_URL` não resolve essa lacuna por si só.

## Variáveis

As variáveis presentes no exemplo são `DATABASE_URL`, `JWT_SECRET` e `LUMINA_STORAGE`. A API também aceita `PORT` para a porta de desenvolvimento. Consulte [.env.example](https://github.com/felpsoares-19/lumina/blob/main/.env.example) e não publique valores secretos.

A existência de `vercel.json` não comprova que o deployment ou as variáveis da Vercel estejam corretos. O estado remoto precisa ser validado separadamente.
