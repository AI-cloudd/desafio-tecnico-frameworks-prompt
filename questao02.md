# Questão 02 - Script de backup do Ledger

## Prompt

```markdown
# Role

Você é um DBA Senior especializado em PostgreSQL, automação Linux, rotinas de backup, AWS S3 e práticas de SRE.

# Task

Crie um script Bash para realizar backup automático diário do banco PostgreSQL **Ledger**.

O ambiente possui as seguintes informações:

```text
Host: ledger-db.internal.hvt.io
Porta: 5432
Banco: ledger_prod
Usuário de backup: backup_user
Senha: variável de ambiente PGPASSWORD
Região AWS: us-east-1
Sistema Operacional: Ubuntu 22.04 LTS
Diretório local de backup: /var/backups/ledger
Espaço disponível no diretório: 80 GB
Tamanho médio atual do dump compactado: aproximadamente 12 GB
Bucket S3: hvt-ledger-backups
Arquivo de log: /var/log/ledger-backup.log
Retenção no S3: 30 dias
```

A senha do banco **não deve ser escrita diretamente no script**. Ela será disponibilizada em runtime pela variável de ambiente `PGPASSWORD`, populada pelo AWS Secrets Manager via IAM Role da instância EC2.

# Format

O script deve:

- Validar se os comandos `pg_dump`, `gzip` e `aws` estão disponíveis;
- Validar se a variável `PGPASSWORD` está definida;
- Criar o diretório `/var/backups/ledger`, caso não exista;
- Gerar o dump com `pg_dump`;
- Compactar o dump com `gzip`;
- Nomear o arquivo com data e hora da execução;
- Enviar o arquivo compactado para o bucket S3 `hvt-ledger-backups`;
- Remover do S3 backups com mais de 30 dias;
- Registrar cada etapa da execução em `/var/log/ledger-backup.log` com timestamp;
- Retornar exit code `0` em caso de sucesso;
- Retornar exit code diferente de `0` em caso de falha;
- Ser seguro para execução via cron diária.
```

---

## Modelo

**Claude Sonnet 4** — escolhido por gerar scripts operacionais bem estruturados, com boa clareza em automação Bash, segurança e documentação.

---

## Output

```bash
#!/usr/bin/env bash

set -euo pipefail

DB_HOST="ledger-db.internal.hvt.io"
DB_PORT="5432"
DB_NAME="ledger_prod"
DB_USER="backup_user"
AWS_REGION="us-east-1"
BACKUP_DIR="/var/backups/ledger"
S3_BUCKET="hvt-ledger-backups"
LOG_FILE="/var/log/ledger-backup.log"
RETENTION_DAYS="30"

TIMESTAMP="$(date +'%Y%m%d_%H%M%S')"
BACKUP_FILE="${BACKUP_DIR}/${DB_NAME}_${TIMESTAMP}.sql.gz"

log() {
  echo "$(date +'%Y-%m-%d %H:%M:%S') - $1" | tee -a "$LOG_FILE"
}

fail() {
  log "ERROR: $1"
  exit 1
}

command -v pg_dump >/dev/null 2>&1 || fail "pg_dump não encontrado"
command -v gzip >/dev/null 2>&1 || fail "gzip não encontrado"
command -v aws >/dev/null 2>&1 || fail "AWS CLI não encontrado"

[ -n "${PGPASSWORD:-}" ] || fail "Variável PGPASSWORD não definida"

mkdir -p "$BACKUP_DIR"

log "Iniciando backup do banco ${DB_NAME}"

pg_dump \
  -h "$DB_HOST" \
  -p "$DB_PORT" \
  -U "$DB_USER" \
  -d "$DB_NAME" \
  | gzip > "$BACKUP_FILE"

log "Backup gerado em ${BACKUP_FILE}"

aws s3 cp "$BACKUP_FILE" "s3://${S3_BUCKET}/${DB_NAME}/" --region "$AWS_REGION"

log "Backup enviado para S3"

aws s3 ls "s3://${S3_BUCKET}/${DB_NAME}/" --region "$AWS_REGION" | while read -r line; do
  FILE_DATE=$(echo "$line" | awk '{print $1}')
  FILE_NAME=$(echo "$line" | awk '{print $4}')

  if [ -n "$FILE_NAME" ]; then
    FILE_EPOCH=$(date -d "$FILE_DATE" +%s)
    LIMIT_EPOCH=$(date -d "${RETENTION_DAYS} days ago" +%s)

    if [ "$FILE_EPOCH" -lt "$LIMIT_EPOCH" ]; then
      aws s3 rm "s3://${S3_BUCKET}/${DB_NAME}/${FILE_NAME}" --region "$AWS_REGION"
      log "Backup antigo removido do S3: ${FILE_NAME}"
    fi
  fi
done

log "Backup finalizado com sucesso"

exit 0
```

---

## Justificativa

O componente **Role** aparece ao definir a IA como DBA Senior com especialidade em PostgreSQL, automação Linux, AWS S3 e SRE.  
O componente **Task** aparece na descrição do backup diário do Ledger, incluindo host, banco, usuário, diretório, bucket, retenção e uso de `PGPASSWORD`.  
O componente **Format** aparece na lista de requisitos que o script deve cumprir, como validações, logs, envio ao S3, retenção e exit codes.