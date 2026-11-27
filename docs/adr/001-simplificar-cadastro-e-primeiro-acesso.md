# ADR 001 — Simplificar o cadastro e o primeiro acesso antes de criar novas funcionalidades

Data: 25/11/2026
Status: aceita

## Contexto

No teste com 10 visitantes, só 4 voltaram ao sistema (retenção de 40%) e 6 não voltaram (60%). Apenas 3 disseram que pagariam e 3 que recomendariam. No teste inicial com 5 pessoas, a ativação foi de 60% e o NPS foi de -20. Ainda não sabemos por que os visitantes não retornam, e a Clean-Financy promete ser simples para quem não tem tempo nem conhecimento técnico.

## Decisão

A equipe decidiu priorizar a simplificação do cadastro, a melhoria das orientações do primeiro acesso e a investigação dos motivos de não retorno dos visitantes. Bugs críticos que impeçam acesso ou registro financeiro têm prioridade sobre tudo isso.

## Consequências

+ Ataca o problema que mais aparece nos dados (6 de 10 não voltaram).
+ Está alinhada à proposta de valor: simplicidade para o pequeno comerciante.
+ Gera um novo teste para comparar ativação, retenção e NPS antes e depois.
− Adia funcionalidades do Plano Pro (relatórios completos, histórico estendido, lembretes), que poderiam justificar a cobrança.
− A causa do não retorno ainda não foi confirmada: com 10 visitantes, podemos estar corrigindo o problema errado.
− Exige uma nova rodada de testes e conversa com quem não voltou, o que consome tempo da equipe.
