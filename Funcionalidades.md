# Funcionalidades e estado de implementação

O código na branch `main` tem frontend React/Vite e API Express para os fluxos abaixo, persistidos em PostgreSQL quando `LUMINA_STORAGE=postgres`.

| Área | O que há no código | Ressalva |
|---|---|---|
| Espaços de igreja | Criar espaço (gera código de acesso de 8 caracteres) e entrar com código; dados isolados por igreja. | Perfil (`tesoureira`/`fechamento`) é escolhido no cadastro; o código controla a qual igreja a pessoa pertence. |
| Dashboard | Resumo mensal, gráficos e lançamentos recentes. | — |
| Lançamentos | Criar, editar, buscar, filtrar e revisar entradas/despesas; validar campos e alertar sobre possíveis duplicidades. | — |
| Membros | Consultar, cadastrar e atualizar membros, com situação. | — |
| Comprovantes | Enviar, listar e vincular comprovantes a lançamentos. | Conteúdo em base64 dentro do snapshot; ainda sem validação de tipo/tamanho no servidor nem storage dedicado. |
| Relatórios | Consultar totais e agrupamento por categoria; exportar CSV no navegador e imprimir. | A impressão depende do navegador; não há geração de PDF server-side nem endpoint CSV na API. |
| Conciliação | Comparar total informado, diferença, transferências pendentes e registrar fechamento, com trilha de auditoria. | — |
| Contas | Cadastro e login com senha protegida por hash bcrypt; tokens JWT de 8h com dois papéis. | Sem rate limit no login nem gestão administrativa de contas. |

A transferência para o PROMESSA MAIS continua manual; esta reconstrução não integra automaticamente com o sistema oficial.

Para detalhes da avaliação exploratória da interface anterior, consulte o [estudo de caso no repositório](https://github.com/felpsoares-19/lumina/blob/main/docs/estudo-de-caso.md).
