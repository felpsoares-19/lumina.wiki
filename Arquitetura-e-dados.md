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

Quando `LUMINA_STORAGE=postgres`, tudo é persistido no PostgreSQL:

- `lumina_users` — contas (senha com hash bcrypt) e perfil padrão (`tesoureira` ou `fechamento`).
- `lumina_churches` — espaço de cada igreja, com o código de acesso único de 8 caracteres.
- `lumina_memberships` — vínculo entre usuários e igrejas, com o papel exercido no espaço.
- `lumina_state` — snapshot JSONB do estado financeiro de cada igreja (membros, lançamentos, comprovantes, conciliações, trilha de auditoria), gravado após cada operação de escrita.

Em modo `memory` (desenvolvimento e testes), as mesmas estruturas vivem em arrays com dados sintéticos. Como o snapshot financeiro é por igreja, escritas simultâneas muito próximas de duas pessoas diferentes podem se sobrepor — aceitável para o tamanho do uso atual, mas é um limite conhecido.

## Variáveis

As variáveis presentes no exemplo são `DATABASE_URL`, `JWT_SECRET` e `LUMINA_STORAGE`. A API também aceita `PORT` para a porta de desenvolvimento. Consulte [.env.example](https://github.com/felpsoares-19/lumina/blob/main/.env.example) e não publique valores secretos.

A existência de `vercel.json` não comprova que o deployment ou as variáveis da Vercel estejam corretos; sem `JWT_SECRET` a API retorna 503 de propósito, em vez de subir sem segredo.
