# Questão 07 - Runbook para alerta recorrente

## Prompt

```markdown
# Role

Você é um Senior Site Reliability Engineer (SRE) especializado em Kubernetes, Amazon EKS, troubleshooting de produção, observabilidade e incident response.

Seu objetivo é criar runbooks claros, reproduzíveis e operacionais, permitindo que qualquer plantonista execute troubleshooting sem depender de conhecimento tribal do sistema.

# Input

Ambiente:

- Aplicação: Chronos API
- Cluster: Amazon EKS
- Namespace: production
- Réplicas padrão: 6
- HPA:
  - Min replicas: 4
  - Max replicas: 12
  - CPU target: 70%
- Deploy:
  - Argo CD
  - Repositório: hvt/chronos-api
- Dependências:
  - Ledger (PostgreSQL)
  - Reactor (AWS SQS)
- Observabilidade:
  - Métricas em `/metrics`
  - Logs no Beacon
  - Dashboards no Grafana
- Ferramentas disponíveis:
  - kubectl
  - aws cli
  - argocd cli
- Canal de plantão:
  - #oncall-chronos
- Time sênior:
  - @chronos-core
- SLA de resposta:
  - 15 minutos em horário comercial
  - 30 minutos fora do horário comercial

Alerta recorrente:

```text
[CRITICAL] High memory usage on Chronos API pods (>85% for 10min)
```

Problema atual:

- O alerta ocorre aproximadamente 4 vezes por semana;
- O tempo médio de resolução varia entre 30 e 40 minutos;
- Não existe runbook documentado;
- O diagnóstico depende de conhecimento informal do time.

# Steps

Crie um runbook procedural completo cobrindo:

1. Abertura do incidente;
2. Validação inicial do alerta;
3. Verificação do estado dos pods;
4. Coleta de métricas de memória;
5. Verificação do comportamento do HPA;
6. Análise de logs da aplicação;
7. Verificação de reinícios ou OOMKilled;
8. Verificação de saturação do nó Kubernetes;
9. Verificação das dependências:
   - PostgreSQL Ledger;
   - AWS SQS Reactor;
10. Verificação do estado do deploy no Argo CD;
11. Ações mitigatórias possíveis;
12. Critérios objetivos de escalação;
13. Critérios de encerramento do incidente.

Cada etapa deve conter:

- Objetivo;
- Comandos específicos;
- Resultado esperado;
- Interpretação do resultado;
- Próxima ação recomendada.

Inclua:

- Comandos kubectl;
- aws cli;
- argocd cli;
- Exemplos de mensagens para Slack;
- Checklists operacionais;
- Possíveis causas raiz;
- Fluxo procedural ponta a ponta.

# Expectation

Retorne um runbook completo em Markdown profissional contendo:

- Títulos e subtítulos;
- Passos numerados;
- Blocos de comandos;
- Checklists;
- Critérios de decisão;
- Critérios de escalação;
- Critérios de encerramento;
- Boas práticas operacionais;
- Explicação breve das decisões tomadas.

O runbook deve permitir redução de MTTR e padronização do atendimento do incidente.
```

---

## Modelo

**Claude Sonnet 4** — escolhido por gerar documentação operacional clara, procedural e bem estruturada para cenários de SRE e incident response.

---

## Output

````markdown
# Runbook - High Memory Usage on Chronos API Pods

## Objetivo

Padronizar o diagnóstico e resolução do alerta:

```text
[CRITICAL] High memory usage on Chronos API pods (>85% for 10min)
```

---

## 1. Abrir incidente no Slack

### Objetivo

Garantir rastreabilidade do incidente e informar o canal de plantão.

### Ação

Enviar no canal `#oncall-chronos`:

```text
[INCIDENT] Investigando alerta de alto consumo de memória na Chronos API em production.
```

### Resultado esperado

- Canal informado;
- Plantonista identificado;
- Início da investigação registrado.

---

## 2. Validar estado dos pods

### Comando

```bash
kubectl get pods -n production -l app=chronos-api -o wide
```

### Resultado esperado

- Pods em `Running`;
- Sem `CrashLoopBackOff`;
- Sem `OOMKilled`;
- Réplicas próximas do esperado.

### Se houver falha

```bash
kubectl describe pod <POD_NAME> -n production
```

---

## 3. Validar consumo de memória dos pods

### Comando

```bash
kubectl top pods -n production | grep chronos-api
```

### Resultado esperado

- Consumo abaixo de 85% do limite configurado.

### Interpretação

- Se vários pods estiverem acima de 85%, continuar investigação;
- Se apenas um pod estiver alto, verificar logs e eventos específicos desse pod.

---

## 4. Verificar eventos de OOMKilled ou Eviction

### Comando

```bash
kubectl get events -n production --sort-by=.metadata.creationTimestamp
```

### Procurar por

- `OOMKilled`;
- `Evicted`;
- `MemoryPressure`;
- `BackOff`;
- `Unhealthy`.

---

## 5. Verificar HPA

### Comando

```bash
kubectl get hpa -n production
kubectl describe hpa chronos-api -n production
```

### Resultado esperado

- HPA ativo;
- Réplicas dentro do range `4-12`;
- Sem erro de leitura de métricas.

---

## 6. Validar saturação dos nodes

### Comando

```bash
kubectl top nodes
```

### Resultado esperado

- Nodes abaixo de 85% de memória;
- Sem sinais de `MemoryPressure`.

---

## 7. Analisar logs da aplicação

### Comando

```bash
kubectl logs -n production deploy/chronos-api --tail=200
```

### Procurar por

- Memory leaks;
- Loops de processamento;
- Timeouts;
- Erros de conexão;
- Exceções repetidas;
- Falhas relacionadas ao Ledger ou Reactor.

---

## 8. Verificar dependência Ledger PostgreSQL

### Comando

```bash
kubectl logs -n production deploy/chronos-api --tail=500 | grep -iE "postgres|ledger|timeout|connection|pool"
```

### Resultado esperado

- Sem aumento de timeouts;
- Sem falha de conexão;
- Sem exaustão de pool.

---

## 9. Verificar fila Reactor SQS

### Comando

```bash
aws sqs get-queue-attributes \
  --queue-url <QUEUE_URL> \
  --attribute-names ApproximateNumberOfMessages ApproximateNumberOfMessagesNotVisible ApproximateAgeOfOldestMessage
```

### Resultado esperado

- Sem backlog anormal;
- Idade da mensagem mais antiga dentro do padrão operacional.

---

## 10. Verificar estado do Argo CD

### Comando

```bash
argocd app get chronos-api
```

### Resultado esperado

- Status `Synced`;
- Status `Healthy`.

---

## 11. Ações mitigatórias possíveis

- Reiniciar pods afetados se o problema estiver isolado;
- Aumentar temporariamente réplicas;
- Validar rollback se houver deploy recente;
- Escalar para `@chronos-core` se houver risco de indisponibilidade.

---

## 12. Critérios de escalação

Escalar para `@chronos-core` se:

- Pods com `OOMKilled` recorrente;
- HPA atingiu 12 réplicas;
- Nodes acima de 90% de memória;
- Erros persistentes no PostgreSQL;
- Backlog crescente no Reactor;
- Alerta permanecer ativo por mais de 15 minutos.

Mensagem sugerida:

```text
[@chronos-core] Escalação necessária: alerta de memória alta na Chronos API continua ativo.
```

---

## 13. Critérios de encerramento

Encerrar incidente somente quando:

- Consumo de memória abaixo de 70% por 15 minutos;
- Nenhum novo `OOMKilled`;
- HPA estabilizado;
- Logs sem erros críticos;
- Beacon sem novos alertas.

Mensagem de encerramento:

```text
[RESOLVED] Incidente de alto consumo de memória na Chronos API resolvido.
```

## Justificativa

O componente **Role** aparece ao definir a IA como Senior SRE especialista em Kubernetes, EKS, observabilidade e incident response.
O componente **Input** aparece ao detalhar o ambiente Chronos, namespace, HPA, Argo CD, dependências, ferramentas, canal de plantão e alerta recorrente.
O componente **Steps** aparece ao exigir o runbook procedural com diagnóstico, comandos, verificações, ações mitigatórias, escalação e encerramento.
O componente **Expectation** aparece ao definir o formato esperado do runbook, com Markdown profissional, checklists, critérios de decisão e objetivo de reduzir MTTR.