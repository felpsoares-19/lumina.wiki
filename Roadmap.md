# Roadmap

Minha prioridade é impedir perda de dados e atribuição indevida de permissões antes de qualquer piloto com informações reais.

## P0 — antes de uso real

- Persistir membros, lançamentos, comprovantes, conciliação e auditoria em banco, com migrações e testes de recuperação.
- Impedir que usuários novos escolham o perfil `fechamento`; usar convite/aprovação e administração segura de contas.
- Revisar dependências vulneráveis e credenciais, configurar variáveis seguras e validar o deployment.
- Testar a aplicação com banco de teste após reinício e em múltiplas instâncias.

## P1 — completar e validar fluxos

- Tornar comprovantes duráveis e validar tipo/tamanho no servidor.
- Validar exportação CSV, impressão/PDF e conciliação com dados sintéticos.
- Testar linguagem, quantidade de passos e acessibilidade com a tesoureira.

## P2 — continuidade

- Implementar backup/restauração testados, auditoria consultável e gestão de usuários.
- Continuar a avaliação de acessibilidade e usabilidade em celular.

O [roadmap detalhado e estimativas](https://github.com/felpsoares-19/lumina/blob/main/docs/roadmap.md) é a fonte atualizada no repositório.
