# Começando

## Requisitos

Instale Node.js e npm. O repositório inclui `package-lock.json`, então prefira `npm ci` para instalar as dependências de forma reproduzível.

## Instalação e execução

Na raiz do repositório:

```bash
npm ci
npm run dev
```

O comando `npm run dev` inicia a API em `http://localhost:3001` e o servidor Vite em `http://localhost:5173`. O Vite encaminha as requisições `/api` para a API local.

Também é possível iniciar os processos separadamente, em dois terminais:

```bash
npm run dev:api
npm run dev:web
```

Para validar a suíte e gerar os arquivos da build:

```bash
npm test
npm run build
```

O projeto também oferece `npm run preview` para servir localmente a build do Vite.

## Configuração

`.env.example` lista as variáveis básicas. A API usa `JWT_SECRET` em produção e exige `DATABASE_URL` quando `LUMINA_STORAGE=postgres`. Não coloque valores secretos no GitHub: crie variáveis locais ou configure-as no ambiente de execução.

O modo padrão `LUMINA_STORAGE=memory` usa dados sintéticos e voláteis. Mesmo no modo PostgreSQL, o banco está ligado ao cadastro de contas; as operações financeiras ainda ficam em memória. Não use dados reais.

## Verificação local registrada

No checkout baseado no commit de cadastro de contas do Vibe, `npm test` passou com 14 testes e `npm run build` foi concluído. Isso comprova apenas a suíte e a build locais daquele checkout; não valida persistência financeira, segurança em produção ou deployment na Vercel.
