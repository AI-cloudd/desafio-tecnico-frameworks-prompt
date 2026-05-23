# Questão 06 - Módulo Terraform no padrão interno

## Prompt

```markdown
# Context

Você é um especialista Senior em Terraform, AWS, S3, segurança cloud e padronização de módulos corporativos de IaC.

A empresa possui um padrão interno obrigatório para todos os novos módulos Terraform.

Regras obrigatórias:

- Todos os recursos devem possuir as tags `Owner`, `CostCenter` e `Environment`;
- Todos os nomes de recursos devem iniciar com o prefixo `hvt-`;
- Todo bucket S3 deve possuir criptografia habilitada com SSE-S3 no mínimo;
- Todo bucket S3 deve possuir versionamento ativo;
- Todo bucket S3 deve possuir bloqueio total de acesso público;
- Todo bucket S3 deve possuir logging configurado;
- Todas as variáveis declaradas em `variables.tf` devem possuir `description` e `type`.

O módulo será reutilizado por vários times da empresa, portanto deve ser limpo, padronizado, seguro e fácil de consumir.

# Action

Crie um módulo Terraform reutilizável para provisionar buckets S3 aderentes ao padrão interno da empresa.

O módulo deve conter os seguintes arquivos:

- `main.tf`
- `variables.tf`
- `outputs.tf`
- `README.md`
- `examples/basic/main.tf`

O módulo deve implementar:

- Bucket S3 com nome usando o prefixo `hvt-`;
- Tags obrigatórias em todos os recursos;
- Bloco `locals.common_tags` seguindo o padrão interno;
- Criptografia SSE-S3;
- Versionamento habilitado;
- Block Public Access total;
- Logging configurado;
- Variáveis de entrada com `description` e `type`;
- Outputs úteis como nome do bucket, ARN e domínio regional;
- Exemplo de uso funcional;
- Código Terraform organizado e pronto para consumo por outros times.

# Result

Retorne a resposta em Markdown, separando cada arquivo por título.

A saída deve conter:

1. Estrutura de diretórios do módulo;
2. Conteúdo completo do `main.tf`;
3. Conteúdo completo do `variables.tf`;
4. Conteúdo completo do `outputs.tf`;
5. Conteúdo completo do `README.md`;
6. Conteúdo completo do `examples/basic/main.tf`;
7. Breve explicação das decisões aplicadas;
8. Justificativa de aderência ao padrão interno.

# Example

Use como referência de estilo o módulo de VPC existente na empresa:

```hcl
variable "environment" {
  description = "Nome do ambiente (dev, staging, production)"
  type        = string
}

locals {
  common_tags = {
    Owner       = var.owner
    CostCenter  = var.cost_center
    Environment = var.environment
  }
}

resource "aws_vpc" "this" {
  cidr_block = var.cidr_block
  tags = merge(local.common_tags, {
    Name = "hvt-vpc-${var.environment}"
  })
}
```
```

---

## Modelo

**GPT-5.5 Thinking** — escolhido por gerar módulos Terraform completos, bem estruturados e aderentes a padrões corporativos de IaC.

---

## Output

### Estrutura de diretórios

```text
terraform-aws-s3-bucket/
├── main.tf
├── variables.tf
├── outputs.tf
├── README.md
└── examples/
    └── basic/
        └── main.tf
```

---

### main.tf

```hcl
locals {
  bucket_name = "hvt-${var.bucket_name}-${var.environment}"

  common_tags = {
    Owner       = var.owner
    CostCenter  = var.cost_center
    Environment = var.environment
  }
}

resource "aws_s3_bucket" "this" {
  bucket = local.bucket_name

  tags = merge(local.common_tags, {
    Name = local.bucket_name
  })
}

resource "aws_s3_bucket_versioning" "this" {
  bucket = aws_s3_bucket.this.id

  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "this" {
  bucket = aws_s3_bucket.this.id

  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "AES256"
    }
  }
}

resource "aws_s3_bucket_public_access_block" "this" {
  bucket = aws_s3_bucket.this.id

  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_s3_bucket_logging" "this" {
  bucket = aws_s3_bucket.this.id

  target_bucket = var.logging_target_bucket
  target_prefix = "logs/${local.bucket_name}/"
}
```

---

### variables.tf

```hcl
variable "bucket_name" {
  description = "Nome lógico do bucket S3. O prefixo hvt- e o ambiente serão adicionados automaticamente."
  type        = string
}

variable "environment" {
  description = "Nome do ambiente (dev, staging, production)."
  type        = string
}

variable "owner" {
  description = "Responsável pelo recurso."
  type        = string
}

variable "cost_center" {
  description = "Centro de custo associado ao recurso."
  type        = string
}

variable "logging_target_bucket" {
  description = "Nome do bucket S3 que receberá os logs de acesso."
  type        = string
}
```

---

### outputs.tf

```hcl
output "bucket_name" {
  description = "Nome do bucket S3 criado."
  value       = aws_s3_bucket.this.bucket
}

output "bucket_arn" {
  description = "ARN do bucket S3 criado."
  value       = aws_s3_bucket.this.arn
}

output "bucket_id" {
  description = "ID do bucket S3 criado."
  value       = aws_s3_bucket.this.id
}

output "bucket_regional_domain_name" {
  description = "Nome de domínio regional do bucket S3."
  value       = aws_s3_bucket.this.bucket_regional_domain_name
}
```

---

### README.md

````markdown
# Terraform AWS S3 Bucket Module

Módulo Terraform reutilizável para criação de buckets S3 seguindo o padrão interno da empresa.

## Recursos criados

- Bucket S3 com prefixo `hvt-`
- Versionamento habilitado
- Criptografia SSE-S3
- Block Public Access total
- Logging configurado
- Tags obrigatórias:
  - Owner
  - CostCenter
  - Environment

## Exemplo de uso

```hcl
module "ledger_backups_bucket" {
  source = "../../"

  bucket_name           = "ledger-backups"
  environment           = "production"
  owner                 = "sre"
  cost_center           = "finops-001"
  logging_target_bucket = "hvt-s3-access-logs-production"
}
```

## Inputs

| Nome | Descrição | Tipo | Obrigatório |
|---|---|---|---|
| bucket_name | Nome lógico do bucket | string | sim |
| environment | Ambiente | string | sim |
| owner | Responsável | string | sim |
| cost_center | Centro de custo | string | sim |
| logging_target_bucket | Bucket destino dos logs | string | sim |

## Outputs

| Nome | Descrição |
|---|---|
| bucket_name | Nome do bucket criado |
| bucket_arn | ARN do bucket |
| bucket_id | ID do bucket |
| bucket_regional_domain_name | Domínio regional do bucket |


## Justificativa

O componente **Context** aparece ao definir o cenário corporativo de IaC, incluindo padrões obrigatórios da empresa como uso de tags (`Owner`, `CostCenter`, `Environment`), prefixo `hvt-`, criptografia, versionamento, logging e bloqueio de acesso público em buckets S3.  

O componente **Action** aparece ao solicitar explicitamente a criação de um módulo Terraform reutilizável contendo os arquivos `main.tf`, `variables.tf`, `outputs.tf`, `README.md` e `examples/basic/main.tf`, além da implementação de boas práticas de segurança e padronização.  

O componente **Result** aparece ao definir como a resposta deve ser entregue: estrutura de diretórios, arquivos completos em Markdown, explicações das decisões técnicas e aderência ao padrão interno da empresa.  

O componente **Example** aparece ao fornecer o módulo de VPC existente como referência de estilo, demonstrando o padrão esperado de uso de `locals.common_tags`, `merge()` e nomenclatura padronizada dos recursos Terraform. :contentReference[oaicite:0]{index=0}