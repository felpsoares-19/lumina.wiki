# Segurança e limitações

## O que já está resolvido

1. **Persistência:** contas, igrejas e dados financeiros são gravados no PostgreSQL (tabelas `lumina_users`, `lumina_churches`, `lumina_memberships`, `lumina_state`), com gravação após cada operação de escrita.
2. **Convite e isolamento:** o acesso aos dados exige entrar no espaço da igreja com o código de acesso de 8 caracteres. Sem o código, as rotas de dados retornam 409. Escolher o perfil `fechamento` no cadastro não dá acesso a dados de nenhuma igreja — o perfil só define o que a pessoa faz *dentro* do espaço.
3. **Credenciais:** senhas com hash bcrypt, queries com SQL parametrizado, sessões JWT de 8h e `JWT_SECRET` obrigatório (a API retorna 503 sem ele).

## Limitações atuais

1. **Sem rate limit no login nem gestão de contas** — não há como desativar acesso nem redefinir senha via administrador ainda.
2. **Snapshot por igreja:** escritas simultâneas muito próximas de pessoas diferentes podem se sobrepor; aceitável para o uso atual.
3. **Deployment a validar:** as variáveis (`JWT_SECRET`, `LUMINA_STORAGE=postgres`, `DATABASE_URL`) precisam estar configuradas na Vercel e o fluxo completo testado no ar.
4. **Dependências:** a auditoria local reportou 8 vulnerabilidades no lockfile; 2 eram em dependências de produção (`react-router` e `react-router-dom`), uma moderada e uma alta. Consulte `npm audit` novamente antes de corrigir; nenhuma correção automática foi aplicada.

## Boas práticas

- Não versione `.env`, tokens, chaves, credenciais, comprovantes, dumps nem dados financeiros.
- Defina `JWT_SECRET` forte e exclusivo fora do repositório; gere com `openssl rand -hex 32`.
- Não compartilhe a `DATABASE_URL` — ela dá acesso total ao banco.
- Ao validar, teste acesso não autenticado, código de espaço inválido, persistência após reinício e autorização das rotas.

Este texto é uma revisão documental do código disponível, não uma auditoria formal ou garantia de segurança.
