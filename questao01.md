# Questão 01 - Dockerfile para o Lift

## Prompt

```markdown
# Role

Você é um Senior DevOps Engineer especializado em Docker, containers, plataformas cloud e padronização de ambientes produtivos para aplicações Python.

# Task

Crie um `Dockerfile` profissional para containerizar uma API Python/Flask chamada **Lift**.

A aplicação possui a seguinte estrutura:

```text
lift/
├── app.py
├── requirements.txt
├── lib/
│   ├── auth.py
│   └── storage.py
└── tests/
    └── test_app.py
```

O projeto utiliza as seguintes dependências:

```txt
Flask==3.0.0
gunicorn==21.2.0
requests==2.31.0
python-dotenv==1.0.0
psycopg2-binary==2.9.9
```

Em produção, a aplicação é executada utilizando Gunicorn:

```bash
gunicorn --bind 0.0.0.0:8080 --workers 4 app:app
```

A aplicação depende obrigatoriamente das seguintes variáveis de ambiente em runtime:

```env
DATABASE_URL
API_KEY
```

O Dockerfile deve seguir boas práticas modernas de DevOps e containers.

# Format

Retornar:

- Um `Dockerfile` completo e pronto para produção;
- Um arquivo `.dockerignore`;
- Explicação breve das boas práticas utilizadas.
```

---

## Modelo

**GPT-5.5 Thinking** — escolhido por ter boa capacidade de estruturar respostas técnicas, aplicar boas práticas DevOps e gerar arquivos prontos para uso.

---

## Output

### Dockerfile

```Dockerfile
FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1

WORKDIR /app

RUN apt-get update && apt-get install -y --no-install-recommends \
    gcc \
    libpq-dev \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .

RUN pip install --upgrade pip \
    && pip install -r requirements.txt

COPY . .

RUN useradd --create-home --shell /bin/bash appuser \
    && chown -R appuser:appuser /app

USER appuser

EXPOSE 8080

CMD ["gunicorn", "--bind", "0.0.0.0:8080", "--workers", "4", "app:app"]
```

### .dockerignore

```dockerignore
.git
.gitignore
__pycache__
*.pyc
*.pyo
*.pyd
.pytest_cache
.env
.venv
venv
tests
Dockerfile
README.md
```

### Boas práticas utilizadas

- Uso de imagem base leve com `python:3.12-slim`;
- Instalação mínima de pacotes do sistema;
- Uso de cache eficiente copiando primeiro o `requirements.txt`;
- Remoção do cache do `apt`;
- Execução da aplicação com usuário não-root;
- Uso de Gunicorn para ambiente produtivo;
- Porta `8080` exposta explicitamente;
- Arquivos desnecessários excluídos com `.dockerignore`.

---

## Justificativa

O componente **Role** aparece ao definir a IA como Senior DevOps Engineer especializado em Docker e produção.  
O componente **Task** aparece na descrição da API Flask, dependências, comando Gunicorn e variáveis obrigatórias.  
O componente **Format** aparece ao exigir Dockerfile, `.dockerignore` e explicação breve das boas práticas.