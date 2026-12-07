# Roadmap

Minha prioridade agora é validar o sistema no ar com as variáveis configuradas antes de qualquer piloto com informações reais.

## P0 — antes de uso real

- [x] Persistir contas, igrejas, membros, lançamentos, comprovantes, conciliação e auditoria em PostgreSQL.
- [x] Espaços de igreja com código de acesso (convite) e dados isolados por igreja.
- [ ] Configurar as variáveis na Vercel (`JWT_SECRET`, `LUMINA_STORAGE=postgres`, `DATABASE_URL`) e validar o fluxo completo no deploy.
- [ ] Testar a aplicação com banco de teste (caminho PostgreSQL) após reinício.
- Revisar dependências vulneráveis e credenciais.

## P1 — completar e validar fluxos

- Rate limit no login e gestão de contas (desativar acesso, redefinir senha).
- Validar exportação CSV, impressão/PDF e conciliação com dados sintéticos.
- Testar linguagem, quantidade de passos e acessibilidade com a tesoureira.

## P2 — continuidade

- Implementar backup/restauração testados, auditoria consultável e gestão de usuários.
- Comprovantes em storage dedicado, com validação de tipo/tamanho no servidor.
- Continuar a avaliação de acessibilidade e usabilidade em celular.

O [roadmap detalhado e estimativas](https://github.com/felpsoares-19/lumina/blob/main/docs/roadmap.md) é a fonte atualizada no repositório.
