# Manual de Operação da Equipe — Clean-Financy

**Última atualização:** <data>

## Quem somos

| Integrante | Papel |
| --- | --- |
| João Mateus Carneiro de Sousa | Coordenador de Mercado |
| João Paulo Cardoso de Abreu Filho | Coordenador de Marketing |
| Luis Guilherme Brito Gomes | Garantia de Qualidade |
| João Emanoel Alves da Silva | Designer |
| Keirryson Raffael Soares Lima | Desenvolvedor Full Stack |

---

## Parte 1 — Como trabalhamos

### Como as tarefas chegam até a equipe?

As demandas chegam pela mentoria e pelas metas de gestão do negócio, como o painel de métricas e este manual.  
Um integrante lê a demanda e repassa para a equipe.  
Depois dividimos o trabalho por papel.  
Também surgem demandas dos testes com clientes, como a decisão de simplificar o cadastro.

### Como decidimos quem faz o quê?

Dividimos o trabalho por papel (tabela acima), para que as frentes andem em paralelo.  
Quando a tarefa não é de nenhum papel específico, a equipe conversa e decide junto quem pega.  
As decisões sobre a prioridade do produto são discutidas e tomadas coletivamente.

### Como sabemos que uma tarefa está pronta? (Definição de Pronto)

Uma tarefa está pronta quando:

- [ ] funciona de verdade (rodamos e vimos funcionando)
- [ ] não quebra o cadastro, o acesso nem o registro de entradas e saídas (checagem de Garantia de Qualidade)
- [ ] a documentação foi atualizada (README, `docs/` ou `metricas/`), se a mudança afetou algo documentado
- [ ] alguém do time, que não seja quem fez, revisou
- [ ] está no repositório do produto no GitHub

### O que fazemos quando alguém trava?

Quem trava chama um colega direto, presencialmente ou por chamada, e a dupla tenta resolver junto.  
Quando a dúvida é de código, registramos a trava no GitHub com o modelo de pedido de ajuda (Parte 2).  
Se ninguém do time souber resolver, escalamos para o mentor em até 1 dia.

### O que ainda não fazemos bem (e vamos mudar)

- **Hoje:** commits e bugs em aberto estão "pendentes de consulta" no painel de métricas, ou seja, não acompanhamos o código de forma regular. **Vamos mudar:** o Luis Guilherme (Garantia de Qualidade) consulta o GitHub e as issues toda semana.
- **Hoje:** a issue da ação prioritária (simplificar cadastro) ainda não foi criada e linkada. **Vamos mudar:** criar a issue e colocar o link no README até 30/11.
- **Hoje:** ativação dos 10 visitantes, NPS atualizado e receita real estão pendentes. **Vamos mudar:** coletar esses dados na próxima rodada de testes até 04/12.
- **Hoje:** quando alguém trava, a ajuda acontece de conversa direta e a solução não fica escrita, então o mesmo problema pode voltar. **Vamos mudar:** travas de código passam a ser registradas no GitHub com o modelo de pedido de ajuda da Parte 2.
---

## Parte 2 — Combinados de comunicação

| Combinado | O acordo da nossa equipe |
| --- | --- |
| Tempo de resposta esperado | Mensagens do grupo são respondidas em poucas horas. |
| Horário em que ninguém precisa responder | Depois das 22h. |
| Qual canal para cada assunto | WhatsApp para avisos e combinados da equipe; GitHub (issues e PRs) para assuntos de código. Travas urgentes: chamada direta com um colega. |
| O que conta como urgente | Bug que impede cadastro, acesso ou registro no sistema. |

### Modelo de pedido de ajuda

```
1. O que eu quero fazer:
2. O que está acontecendo:
3. Onde (arquivo, tela, rota):
4. O que eu já tentei:
5. O que eu preciso de você:
```

O item 4 é obrigatório: separa pedido de ajuda de pedido para alguém fazer no seu lugar.

### Modelo de daily por texto

Todo dia, à noite (antes das 22h, horário de descanso), cada pessoa escreve três linhas no grupo do WhatsApp:

```
ONTEM:
HOJE:
TRAVADO:
```

---

## Onde está o resto da documentação

- Painel de métricas: [`metricas/painel.md`](../metricas/painel.md)
- Decisão coletiva de prioridade: [`metricas/decisao.md`](../metricas/decisao.md)
- ADRs: [`docs/adr/`](adr/)
- Backlog: [`docs/backlog.md`](backlog.md)
