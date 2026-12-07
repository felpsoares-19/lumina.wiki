# Segurança e limitações

## Bloqueadores atuais

1. **Cadastro e autorização:** o endpoint de cadastro é público e aceita o papel enviado pelo cliente. Qualquer pessoa pode escolher `fechamento`, que permite marcar lançamentos como transferidos e concluir o mês. A atribuição de papel precisa ser restrita a um administrador/invitação confiável antes de expor a aplicação.
2. **Dados financeiros voláteis:** lançamentos, membros, comprovantes, conciliações e auditoria ficam em memória. Podem se perder em reinícios e não se comportam como uma base compartilhada entre instâncias. Não use dados reais.
3. **Deployment não confirmado:** a configuração de Vercel existe, mas isso não prova que a versão publicada esteja funcionando, protegida ou corretamente configurada.
4. **Dependências:** a auditoria local de 7 de dezembro de 2026 reportou 8 vulnerabilidades no lockfile; 2 eram em dependências de produção (`react-router` e `react-router-dom`), uma moderada e uma alta. Consulte `npm audit` novamente antes de corrigir, pois o estado muda; nenhuma correção automática foi aplicada.

## Boas práticas para desenvolvimento

- Trabalhe somente com dados fictícios enquanto persistência e autorização não forem resolvidas.
- Não versione `.env`, tokens, chaves, credenciais, comprovantes, dumps nem dados financeiros.
- Defina `JWT_SECRET` forte e exclusivo fora do repositório quando estiver configurando ambiente de produção.
- Não assuma que configurar PostgreSQL torna os dados financeiros duráveis: o código atual usa o banco para contas de usuário, não para lançamentos e comprovantes.
- Depois das correções, teste acesso não autenticado, atribuição de papéis, persistência após reinício, restauração de backup, upload e autorização das rotas.

Este texto é uma revisão documental do código disponível, não uma auditoria formal ou garantia de segurança.
