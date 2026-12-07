# Começando

## Se você só quer conhecer o projeto

Não precisa baixar nada: a aplicação está publicada em [lumina-tesouraria.vercel.app](https://lumina-tesouraria.vercel.app). Crie sua conta, crie o espaço da igreja (ou entre com o código de acesso que alguém da tesouraria te passar) e comece a usar. As páginas [Funcionalidades](Funcionalidades) e [Visão geral](https://github.com/felpsoares-19/lumina/blob/main/docs/visao-geral.md) explicam o sistema sem código.

## Requisitos (para desenvolver)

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

- `LUMINA_STORAGE=memory` (padrão em desenvolvimento): tudo roda em memória com dados sintéticos e voláteis.
- `LUMINA_STORAGE=postgres`: contas, igrejas e o estado financeiro de cada igreja são gravados no PostgreSQL.

## Verificação local registrada

No checkout mais recente, `npm test` passou com 15 testes e `npm run build` foi concluído. Isso comprova a suíte e a build locais daquele checkout; a validação do deployment na Vercel com variáveis configuradas ainda precisa ser feita.
