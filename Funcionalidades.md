# Funcionalidades e estado de implementação

O código na branch `main` tem frontend React/Vite e API Express para os fluxos abaixo. A existência de telas e rotas não confirma que estejam prontas para uso real ou que o deployment esteja operacional.

| Área | O que há no código | Ressalva |
|---|---|---|
| Dashboard | Resumo mensal, gráficos e lançamentos recentes. | Dados de negócio vêm do store em memória. |
| Lançamentos | Criar, editar, buscar, filtrar e revisar entradas/despesas; validar campos e alertar sobre possíveis duplicidades. | Alterações não são persistidas em PostgreSQL. |
| Membros | Consultar, cadastrar e atualizar membros. | O store é volátil. |
| Comprovantes | Enviar, listar e vincular comprovantes a lançamentos. | Conteúdo em base64 é mantido em memória; não é armazenamento durável. |
| Relatórios | Consultar totais e agrupamento por categoria; exportar CSV no navegador e imprimir. | A impressão depende do navegador; não há geração de PDF server-side nem endpoint CSV na API. |
| Conciliação | Comparar total informado, diferença, transferências pendentes e registrar fechamento. | A operação depende de dados em memória e precisa de persistência antes de uso real. |
| Contas | Cadastro e login; tokens com dois papéis (`tesoureira`, `fechamento`). | Cadastro público e autoescolha de papel: risco de autorização descrito em [Segurança e limitações](Seguranca-e-limitacoes). |

A transferência para o PROMESSA MAIS continua manual; esta reconstrução não integra automaticamente com o sistema oficial.

Para detalhes da avaliação exploratória da interface anterior, consulte o [estudo de caso no repositório](https://github.com/felpsoares-19/lumina/blob/main/docs/estudo-de-caso.md).
