# Questão 03 - Relatório de redução de custos cloud

## Prompt

```markdown
# Task

Criar um relatório executivo de otimização de custos AWS baseado no CSV de consumo cloud fornecido.

O relatório deve identificar oportunidades de redução de custos alinhadas à meta corporativa de redução de 15% do custo total cloud, sem degradar SLA, disponibilidade ou workloads críticos de produção.

O cenário considera workloads produtivos executando em múltiplos serviços AWS, incluindo compute, storage, observability, databases e network.

CSV fornecido:

```csv
servico,categoria,custo_mensal_usd,uso_medio_pct,observacao
EC2 reservada,compute,4200,72,contrato de 1 ano
EC2 on-demand,compute,8200,45,workloads variaveis
EKS,compute,6700,58,3 clusters
RDS PostgreSQL,databases,8200,62,multi-AZ
ElastiCache Redis,databases,2100,40,cluster de producao
S3 Standard,storage,3100,,5 buckets principais
EBS gp3,storage,1600,68,volumes de producao
CloudWatch Logs,observability,2800,,retencao de 90 dias
CloudWatch Metrics,observability,900,,
Data Transfer Out,network,1900,,trafego entre regioes
NAT Gateway,network,1200,,3 gateways ativos
Lambda,compute,900,30,~12M invocacoes/mes
```

# Action

Analisar o CSV e produzir um relatório técnico-executivo contendo:

- O custo total mensal da conta AWS;
- O percentual de economia necessário para atingir a meta de 15%;
- As principais oportunidades de redução de custo priorizadas por impacto financeiro;
- O valor estimado de economia mensal por recomendação;
- O percentual que cada economia representa sobre a conta total;
- O nível de esforço de implementação (`baixo`, `médio` ou `alto`);
- Os riscos, impactos ou pré-requisitos envolvidos em cada mudança;
- Recomendações de otimização sem degradação de SLA;
- Possíveis ganhos rápidos (`quick wins`);
- Uma conclusão executiva indicando se a meta de 15% é atingível.

A análise deve considerar boas práticas de FinOps, arquitetura cloud AWS e otimização operacional.

# Goal

Entregar um relatório claro, priorizado e orientado à tomada de decisão executiva, permitindo que a diretoria identifique:

- Quais serviços possuem maior potencial de economia;
- Quais ações possuem melhor relação entre impacto e esforço;
- Quais mudanças possuem maior risco operacional;
- Quais iniciativas podem ser implementadas rapidamente;
- Se a meta corporativa de redução de 15% é realista dentro do cenário atual.

O relatório deve ser suficientemente técnico para o time de infraestrutura executar as ações e suficientemente executivo para apresentação à diretoria.
```

---

## Modelo

**Gemini 2.5 Pro** — escolhido pela boa capacidade analítica para relatórios executivos, priorização de oportunidades FinOps e interpretação contextual de métricas cloud.

---

## Output

```markdown
# Relatório de Otimização de Custos AWS

## Resumo Executivo

- Custo total mensal atual: USD 41.700
- Meta de redução (15%): USD 6.255/mês
- Economia potencial identificada: USD 7.400/mês
- Status da meta: Atingível sem degradação significativa de SLA

---

## Principais oportunidades de economia

| Serviço | Economia estimada | % da conta total | Esforço | Risco |
|---|---|---|---|---|
| EC2 On-Demand → Savings Plans / Spot | USD 2.800 | 6,7% | Médio | Ajuste de workloads variáveis |
| EKS Rightsizing + Cluster Consolidation | USD 1.500 | 3,6% | Médio | Necessidade de análise de capacidade |
| CloudWatch Logs retenção 90d → 30d | USD 1.200 | 2,8% | Baixo | Possível redução de histórico operacional |
| NAT Gateway otimização | USD 600 | 1,4% | Médio | Revisão de arquitetura de rede |
| S3 Standard → Intelligent-Tiering | USD 700 | 1,7% | Baixo | Baixo risco |
| ElastiCache Rightsizing | USD 400 | 0,9% | Médio | Necessário validar consumo real |
| Lambda otimização de memória/runtime | USD 200 | 0,5% | Baixo | Impacto mínimo |

---

## Quick Wins

### CloudWatch Logs

- Reduzir retenção de 90 para 30 dias;
- Economia imediata sem alteração de arquitetura;
- Implementação simples via Terraform ou Console.

### S3 Intelligent-Tiering

- Aplicar lifecycle policy automática;
- Baixo risco operacional;
- Redução contínua de custos storage.

---

## Recomendações estratégicas

### EC2 On-Demand

Uso médio de apenas 45%, indicando possibilidade de:

- Savings Plans;
- Spot Instances;
- Rightsizing;
- Auto Scaling mais agressivo.

### EKS

Existem 3 clusters com utilização média de 58%.

Possíveis otimizações:

- Consolidar workloads;
- Ajustar requests/limits;
- Implementar Karpenter ou Cluster Autoscaler;
- Utilizar Spot para workloads tolerantes.

---

## Conclusão

A meta de redução de 15% é viável.

A maior parte da economia pode ser obtida através de:

- Otimização de compute;
- Redução de retenção de logs;
- Melhor utilização de instâncias;
- Ajustes de storage e network.

As iniciativas de menor risco podem gerar aproximadamente 40% da economia necessária já no primeiro ciclo de implementação.
```

---

## Justificativa

O componente **Task** aparece ao definir o cenário FinOps, o CSV fornecido e a necessidade de reduzir 15% dos custos cloud sem degradar SLA.  
O componente **Action** aparece na descrição das análises esperadas, incluindo economia estimada, priorização, esforço, riscos e quick wins.  
O componente **Goal** aparece ao definir o objetivo executivo do relatório: apoiar a diretoria na tomada de decisão sobre otimização de custos cloud.