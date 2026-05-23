# Questão 04 - Relatório mensal de transações do Ledger

## Prompt

```markdown
# Task

Criar uma query SQL para PostgreSQL que gere um relatório mensal consolidado de transações do **Ledger**, considerando os últimos 6 meses corridos a partir da data base **2026-04-24**.

O relatório será usado por Jennifer em uma apresentação para Goldie, com foco no crescimento de transações por categoria.

A base possui as seguintes tabelas:

```sql
CREATE TABLE transactions (
  id              BIGSERIAL PRIMARY KEY,
  customer_id     BIGINT NOT NULL REFERENCES customers(id),
  category        VARCHAR(32) NOT NULL,
  amount_cents    BIGINT NOT NULL,
  status          VARCHAR(16) NOT NULL,
  payment_method  VARCHAR(16),
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  completed_at    TIMESTAMPTZ
);

CREATE INDEX idx_transactions_created_at ON transactions(created_at);
CREATE INDEX idx_transactions_status ON transactions(status);
CREATE INDEX idx_transactions_category ON transactions(category);

CREATE TABLE customers (
  id          BIGSERIAL PRIMARY KEY,
  segment     VARCHAR(16) NOT NULL,
  country     CHAR(2) NOT NULL,
  signup_at   TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Categorias existentes em produção:

```text
subscription
one_time
refund
credit_adjustment
```

Regras do relatório:

- Considerar apenas transações com `status = 'completed'`;
- Considerar o recorte dos últimos 6 meses corridos a partir de `2026-04-24`;
- Agrupar os dados por mês no formato `YYYY-MM`;
- Agrupar também por `category`;
- Exibir a quantidade de transações por mês e categoria;
- Exibir o volume total convertido de centavos para reais;
- O campo `amount_cents` está em centavos de real;
- O volume total deve aparecer em reais com 2 casas decimais;
- Ordenar o resultado por mês crescente e categoria crescente.

# Action

Gerar uma query SQL PostgreSQL que:

- Use a tabela `transactions` como fonte principal;
- Filtre somente registros com `status = 'completed'`;
- Aplique filtro de data para os últimos 6 meses corridos a partir de `2026-04-24`;
- Utilize `created_at` como campo de referência temporal;
- Agrupe os dados por mês e categoria;
- Formate o mês usando `TO_CHAR(..., 'YYYY-MM')`;
- Calcule `COUNT(*)` como quantidade de transações;
- Calcule `SUM(amount_cents) / 100.0` como volume total em reais;
- Arredonde o volume total para 2 casas decimais;
- Ordene por mês crescente e categoria crescente;
- Retorne somente a query SQL final em bloco Markdown.

# Goal

Entregar uma query SQL clara, correta e pronta para execução no PostgreSQL, permitindo que Jennifer gere o relatório mensal de crescimento de transações por categoria sem precisar escrever SQL manualmente.

A query deve produzir uma saída com as seguintes colunas:

```text
mes
categoria
quantidade_transacoes
volume_total_reais
```

O resultado esperado deve apoiar a apresentação executiva, trazendo visão consolidada dos últimos 6 meses de transações concluídas no Ledger.
```

---

## Modelo

**GPT-5.5 Thinking** — escolhido por ter boa precisão em SQL, interpretação de regras de negócio e geração de queries PostgreSQL prontas para execução.

---

## Output

```sql
SELECT
  TO_CHAR(DATE_TRUNC('month', created_at), 'YYYY-MM') AS mes,
  category AS categoria,
  COUNT(*) AS quantidade_transacoes,
  ROUND(SUM(amount_cents) / 100.0, 2) AS volume_total_reais
FROM transactions
WHERE status = 'completed'
  AND created_at >= DATE_TRUNC('month', DATE '2026-04-24') - INTERVAL '5 months'
  AND created_at < DATE_TRUNC('month', DATE '2026-04-24') + INTERVAL '1 month'
  AND category IN ('subscription', 'one_time', 'refund', 'credit_adjustment')
GROUP BY
  DATE_TRUNC('month', created_at),
  category
ORDER BY
  DATE_TRUNC('month', created_at) ASC,
  category ASC;
```

---

## Justificativa

O componente **Task** aparece ao definir o cenário do relatório, as tabelas PostgreSQL, as categorias, o período dos últimos 6 meses e as regras de negócio.  
O componente **Action** aparece ao especificar como a query deve ser construída, incluindo filtros, agrupamento, conversão de centavos para reais e ordenação.  
O componente **Goal** aparece ao definir o resultado final esperado: uma query pronta para PostgreSQL com as colunas necessárias para apoiar a apresentação executiva.