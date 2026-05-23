# Questão 08 - Postmortem técnico de incidente em produção

## Framework escolhido: C-A-R-E

O framework mais adequado para este cenário é o **C-A-R-E**.

Motivo: o cenário exige análise técnica rápida baseada em evidências, contexto de incidente em andamento, comparação entre hipóteses e produção de um resultado decisório para Doc Brown escolher entre **rollback** e **scaling emergencial**. :contentReference[oaicite:0]{index=0}

---

## Prompt

```markdown
# Context

Você é um Staff SRE especializado em incident response, Kubernetes/EKS, PostgreSQL/RDS, análise de deploys, filas SQS, observabilidade e troubleshooting de produção sob pressão.

Existe um incidente em andamento durante pico de tráfego. Doc Brown entrou na call e precisa de um postmortem técnico em até 20 minutos para decidir entre duas ações:

1. Rollback do deploy `chronos-api v2.48.0`;
2. Scaling emergencial, aumentando limits do RDS e o pool de conexões.

O incidente envolve a aplicação `chronos-api`.

Artefatos disponíveis:

## Evento do deploy anterior

```text
Deploy chronos-api: v2.47.0 -> v2.48.0
Argo CD sync: 2026-04-23 18:42:11 UTC

Changelog:
- Adicionado endpoint POST /v2/transactions/batch
- Refatorado cliente do Ledger (pool de conexoes movido para nova biblioteca interna)
- Bump de psycopg 3.1.18 -> 3.2.0
- Reduzido timeout do Ledger de 5s para 2s
```

## Métricas do Beacon nos últimos 30 minutos

```text
timestamp                p99_latency_ms   req_rate_s   err_rate_pct
2026-04-24 13:30 UTC     420              1200         0.2
2026-04-24 13:45 UTC     510              1450         0.3
2026-04-24 14:00 UTC     780              1780         0.8
2026-04-24 14:10 UTC     2400             2100         4.5
2026-04-24 14:15 UTC     5200             2400         8.2
2026-04-24 14:20 UTC     8100             2650         11.7
```

## Log do pod chronos-api-79c4d8b9-xk2jp

```text
2026-04-24 14:19:48 [ERROR] [ledger-client] connection pool exhausted (max=20, active=20, waiting=147)
2026-04-24 14:19:49 [WARN]  [ledger-client] query timeout after 2000ms: SELECT ... FROM transactions WHERE ...
2026-04-24 14:19:49 [ERROR] [handler] POST /v2/transactions/batch failed: context deadline exceeded
2026-04-24 14:19:50 [ERROR] [ledger-client] connection reset by peer
2026-04-24 14:19:51 [WARN]  [circuit-breaker] ledger-client OPEN (threshold 50%, current 87%)
2026-04-24 14:19:52 [ERROR] [reactor] failed to publish message: chronos-api upstream error
```

## Estado do Reactor

```text
Fila: chronos-transactions
Mensagens acumuladas: 50.127
Crescimento: ~800/min
Consumer lag: 18 minutos e aumentando
```

## Estado do cluster

```text
Chronos: 12/12 pods running
HPA: no máximo
CPU médio dos pods: 62%
Memória média dos pods: 71%
Conexões ativas ao Ledger: 240/250
Limite do RDS: 250 conexões
```

# Action

Analise os artefatos e produza um postmortem técnico objetivo para suporte à decisão emergencial.

A análise deve:

- Correlacionar o deploy `v2.48.0` com o início da degradação;
- Avaliar se os sintomas apontam mais para regressão de aplicação ou simples falta de capacidade;
- Comparar as duas opções:
  - rollback do deploy;
  - scaling emergencial de RDS e pool de conexões;
- Identificar a causa provável com base nos logs, métricas e estado do cluster;
- Avaliar impacto operacional;
- Montar uma linha do tempo do incidente;
- Explicar os sinais técnicos mais importantes;
- Indicar uma recomendação objetiva de ação imediata;
- Listar riscos da recomendação;
- Listar ações de contenção;
- Listar ações corretivas pós-incidente;
- Definir quais evidências adicionais deveriam ser coletadas;
- Manter a resposta clara, técnica e orientada à decisão.

# Result

Retorne um postmortem técnico em Markdown com a seguinte estrutura:

1. Resumo executivo;
2. Severidade estimada;
3. Impacto observado;
4. Linha do tempo;
5. Evidências técnicas;
6. Hipótese de causa raiz;
7. Comparação das opções:
   - Rollback;
   - Scaling emergencial;
8. Decisão recomendada;
9. Riscos da decisão;
10. Ações imediatas;
11. Ações pós-incidente;
12. Evidências adicionais a coletar;
13. Conclusão para Doc Brown.

A resposta deve ser direta, objetiva e adequada para uma decisão em até 20 minutos.

# Example

Use o seguinte padrão de saída:

```markdown
# Postmortem Técnico - Chronos API

## 1. Resumo executivo

Incidente crítico em andamento durante pico de tráfego, com aumento progressivo de latência p99 e taxa de erro.

## 2. Decisão recomendada

Recomendação: rollback imediato do deploy v2.48.0, mantendo monitoramento do RDS.

Justificativa:
- Saturação do pool introduzida ou agravada após mudança no cliente Ledger;
- HPA já está no máximo;
- CPU e memória não indicam gargalo primário de pods;
- RDS está próximo do limite de conexões;
- Novo endpoint batch e refatoração de pool são mudanças diretamente relacionadas ao sintoma.

## 3. Próximos passos

- Executar rollback via Argo CD;
- Monitorar p99, error rate, conexões no Ledger e backlog do Reactor;
- Escalar RDS apenas se rollback não reduzir pressão em 10 a 15 minutos.
```
```

---

## Modelo

**GPT-5.5 Thinking** — escolhido pela capacidade de correlacionar métricas, logs, comportamento de aplicações distribuídas e gerar análises técnicas estruturadas sob contexto de incident response.

---

## Output

````markdown
# Postmortem Técnico - Incidente Chronos API

## 1. Resumo executivo

A Chronos API apresenta degradação severa durante pico de tráfego, com aumento de p99 latency de 420 ms para 8100 ms e error rate de 0,2% para 11,7% nos últimos 50 minutos.

As evidências indicam forte correlação com o deploy `v2.48.0`, que introduziu:

- Novo endpoint `POST /v2/transactions/batch`;
- Refatoração do cliente Ledger;
- Mudança no pool de conexões;
- Alteração de `psycopg`;
- Redução do timeout do Ledger de 5s para 2s.

A recomendação imediata é **rollback do deploy v2.48.0 para v2.47.0**, pois os sintomas apontam mais para regressão na aplicação/pool do Ledger do que para falta simples de capacidade.

---

## 2. Severidade estimada

**SEV-1 / Crítico**

Justificativa:

- Error rate acima de 10%;
- Latência p99 acima de 8s;
- Fila Reactor acumulando 50.127 mensagens;
- Consumer lag em 18 minutos e aumentando;
- HPA no máximo;
- RDS próximo do limite de conexões.

---

## 3. Impacto observado

| Métrica | Situação |
|---|---|
| p99 latency | 8100 ms |
| Error rate | 11,7% |
| Request rate | 2650 req/s |
| Reactor backlog | 50.127 mensagens |
| Consumer lag | 18 minutos |
| Pods Chronos | 12/12 running |
| HPA | No máximo |
| Conexões RDS | 240/250 |

---

## 4. Linha do tempo

| Horário UTC | Evento |
|---|---|
| 2026-04-23 18:42 | Deploy `v2.48.0` aplicado via Argo CD |
| 2026-04-24 13:30 | p99 em 420 ms e erro em 0,2% |
| 2026-04-24 14:00 | p99 sobe para 780 ms e erro para 0,8% |
| 2026-04-24 14:10 | degradação forte: p99 2400 ms e erro 4,5% |
| 2026-04-24 14:15 | p99 5200 ms e erro 8,2% |
| 2026-04-24 14:20 | p99 8100 ms e erro 11,7% |

---

## 5. Evidências técnicas

### Saturação do pool do Ledger

```text
connection pool exhausted (max=20, active=20, waiting=147)
```

Indica que o pool local do cliente Ledger está saturado.

### Timeouts no Ledger

```text
query timeout after 2000ms
```

O timeout foi reduzido de 5s para 2s no deploy `v2.48.0`, aumentando a probabilidade de falha em pico.

### Circuit breaker aberto

```text
ledger-client OPEN (threshold 50%, current 87%)
```

O cliente está interrompendo chamadas para o Ledger por falha elevada.

### HPA no máximo

```text
Chronos: 12/12 pods running
```

Escalar pods não resolve, pois o limite do HPA já foi atingido.

### CPU e memória sem saturação crítica

```text
CPU médio: 62%
Memória média: 71%
```

Não há evidência de CPU/memória como gargalo primário.

### RDS próximo do limite

```text
Conexões ativas ao Ledger: 240/250
```

Aumentar pool sem ajuste no RDS pode agravar a saturação.

---

## 6. Hipótese de causa raiz

A causa provável é regressão introduzida no deploy `v2.48.0`, especificamente na refatoração do cliente Ledger e no comportamento do pool de conexões, agravada pelo novo endpoint batch e pela redução do timeout de 5s para 2s.

---

## 7. Comparação das opções

| Opção | Benefício | Risco | Observação |
|---|---|---|---|
| Rollback v2.48.0 para v2.47.0 | Remove mudanças suspeitas rapidamente | Pode não reduzir backlog imediatamente | Melhor ação para reverter regressão provável |
| Scaling emergencial RDS + pool | Aumenta capacidade temporária | Pode mascarar bug e ampliar pressão no banco | Útil apenas se rollback não estabilizar |

---

## 8. Decisão recomendada

Executar **rollback imediato para `v2.47.0`**.

Justificativa:

- O deploy alterou diretamente o cliente Ledger e o pool;
- Os logs apontam exaustão de pool;
- O timeout reduzido para 2s aparece nos sintomas;
- HPA já está no máximo;
- CPU e memória não são gargalo primário;
- RDS está próximo do limite.

---

## 9. Riscos da decisão

- Backlog do Reactor pode continuar elevado temporariamente;
- Pode ser necessário scaling do RDS caso rollback não estabilize rapidamente;
- Possível impacto temporário em transações batch.

---

## 10. Ações imediatas

1. Executar rollback via Argo CD;
2. Monitorar p99 latency;
3. Monitorar error rate;
4. Monitorar conexões do Ledger;
5. Monitorar backlog do Reactor;
6. Congelar novos deploys temporariamente.

---

## 11. Ações pós-incidente

- Revisar implementação do pool de conexões;
- Revisar timeout de 2s;
- Criar testes de carga para endpoint batch;
- Adicionar métricas específicas do pool;
- Criar alerta preventivo para conexões RDS acima de 80%.

---

## 12. Evidências adicionais a coletar

- CPU do RDS;
- Latência de leitura/escrita;
- Slow queries;
- Métricas do pool por pod;
- Comparativo entre v2.47.0 e v2.48.0;
- Latência por endpoint.

---

## 13. Conclusão para Doc Brown

A melhor decisão imediata é rollback para `v2.47.0`.

O scaling emergencial deve ser considerado apenas se, após rollback, a pressão sobre o RDS e o backlog do Reactor permanecerem elevados.

## Justificativa

### Por que o framework C-A-R-E foi escolhido

O framework **C-A-R-E** foi escolhido porque este cenário exige:

- Grande volume de contexto técnico;
- Correlação de múltiplas evidências;
- Comparação entre hipóteses operacionais;
- Resultado orientado à decisão executiva rápida.

O incidente envolve deploy recente, métricas, logs, saturação de pool, HPA no limite e RDS próximo do máximo de conexões. O framework permite organizar claramente:

| Componente | Aplicação no prompt |
|---|---|
| Context | Incidente em produção, deploy recente, métricas Beacon, logs, estado do Reactor e cluster. |
| Action | Correlacionar deploy, pool de conexões, timeout, HPA, backlog e comparar rollback vs scaling. |
| Result | Estrutura final do postmortem técnico e decisão operacional recomendada. |
| Example | Modelo de saída esperado para manter clareza e profundidade técnica. |

---

### Comparação com R-T-F

O framework **R-T-F** também poderia ser utilizado neste cenário.

| Critério | Ganho | Perda |
|---|---|---|
| Role | Boa definição do papel da IA como Staff SRE ou Incident Commander | Menor foco em contexto técnico detalhado |
| Task | Explica claramente o problema do incidente | Pode simplificar excessivamente a análise investigativa |
| Format | Controla bem a estrutura final do postmortem | Não incentiva explicitamente comparação entre hipóteses |

#### O que se ganharia com R-T-F

- Prompt mais curto e objetivo;
- Estrutura simples e fácil de manter;
- Boa padronização do formato da resposta.

#### O que se perderia com R-T-F

- Menor profundidade analítica;
- Menor capacidade de organizar contexto complexo;
- Menos clareza na comparação entre rollback e scaling;
- Menos direcionamento investigativo baseado em evidências.

**Conclusão:**  
R-T-F seria eficiente para pedir um postmortem formatado, mas menos adequado para um incidente crítico com múltiplos sinais técnicos e necessidade de decisão rápida baseada em correlação de eventos.

---

### Comparação com R-I-S-E

O framework **R-I-S-E** também seria um candidato forte.

| Critério | Ganho | Perda |
|---|---|---|
| Role | Especialização operacional muito clara | Similar ao C-A-R-E |
| Input | Excelente para listar métricas, logs e estado do ambiente | Menor foco em análise executiva final |
| Steps | Muito forte para troubleshooting procedural | Pode transformar a saída em runbook |
| Expectation | Define bem o formato esperado | Menos foco em comparação estratégica |

#### O que se ganharia com R-I-S-E

- Excelente organização do processo investigativo;
- Muito forte para troubleshooting operacional;
- Melhor estrutura para análise passo a passo;
- Maior foco procedural.

#### O que se perderia com R-I-S-E

- O resultado poderia ficar excessivamente operacional;
- Menor objetividade executiva para Doc Brown;
- Tendência a produzir um runbook em vez de um postmortem analítico;
- Menor foco em recomendação estratégica entre rollback e scaling.

**Conclusão:**  
R-I-S-E seria ideal para criar um runbook de investigação do incidente, mas a Questão 08 pede principalmente uma análise técnica decisória e um postmortem executivo. Por isso, C-A-R-E se encaixa melhor.

---

### Conclusão da escolha

O framework **C-A-R-E** foi escolhido porque oferece o melhor equilíbrio entre:

- Contexto técnico detalhado;
- Capacidade analítica;
- Estruturação clara do resultado;
- Comparação entre hipóteses;
- Apoio à decisão executiva rápida;
- Produção de um postmortem técnico consistente.

Neste cenário, a justificativa é central, pois o prompt precisa orientar a IA a transformar múltiplos sinais técnicos em uma recomendação operacional confiável para Doc Brown decidir entre rollback imediato ou scaling emergencial. :contentReference[oaicite:0]{index=0}