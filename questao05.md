# Questão 05 - Modernizar deployment legado

## Prompt

```markdown
# Before

Existe um Deployment Kubernetes legado da aplicação **Chronos API**, criado há três anos, que não segue mais os padrões atuais de produção da empresa.

Manifest atual:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: chronos-api
  namespace: production
spec:
  replicas: 1
  selector:
    matchLabels:
      app: chronos-api
  template:
    metadata:
      labels:
        app: chronos-api
    spec:
      containers:
      - name: api
        image: chronos-api:latest
        ports:
        - containerPort: 8080
        env:
        - name: DB_PASSWORD
          value: "P@ssw0rd2023!"
        - name: JWT_SECRET
          value: "hvt-jwt-prod-secret"
```

Problemas identificados no manifest atual:

- Apenas 1 réplica, sem alta disponibilidade;
- Uso da tag `latest`, sem versionamento de imagem;
- Secrets sensíveis expostos diretamente no manifest;
- Ausência de `resources.requests` e `resources.limits`;
- Ausência de `livenessProbe`;
- Ausência de `readinessProbe`;
- Ausência de `securityContext`;
- Container rodando potencialmente como root;
- Ausência de estratégia explícita de rolling update;
- Ausência de labels padronizadas;
- Ausência de ServiceAccount dedicada;
- Ausência de boas práticas de produção.

# After

Gerar uma versão modernizada do manifest Kubernetes para a aplicação **Chronos API**, seguindo padrões atuais de produção.

A versão modernizada deve incluir:

- Alta disponibilidade com múltiplas réplicas;
- Imagem versionada, sem uso de `latest`;
- Secrets fora do Deployment, referenciados via `Secret`;
- `resources.requests` e `resources.limits`;
- `livenessProbe`;
- `readinessProbe`;
- `securityContext` no pod e no container;
- Execução como usuário não-root;
- `allowPrivilegeEscalation: false`;
- Filesystem somente leitura quando possível;
- Remoção de capabilities Linux desnecessárias;
- Estratégia de rolling update;
- Labels recomendadas pelo Kubernetes;
- ServiceAccount dedicada;
- Configuração preparada para produção;
- Manifest em YAML válido e pronto para aplicação.

# Bridge

Transformar o Deployment legado em um conjunto de manifests modernos e seguros, explicando as principais mudanças realizadas e como elas resolvem os riscos existentes.

A resposta deve entregar:

- Um `Secret` Kubernetes para `DB_PASSWORD` e `JWT_SECRET`;
- Um `ServiceAccount` dedicado;
- Um `Deployment` modernizado;
- Um `Service` para expor a aplicação internamente na porta `8080`;
- Explicação breve das melhorias aplicadas;
- YAML formatado em blocos Markdown;
- Justificativa mostrando como o framework B-A-B foi aplicado.
```

---

## Modelo

**Claude Sonnet 4** — escolhido por gerar manifests Kubernetes bem estruturados, com boa aplicação de práticas de segurança, alta disponibilidade e padronização YAML.

---

## Output

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: chronos-api-secrets
  namespace: production
  labels:
    app.kubernetes.io/name: chronos-api
    app.kubernetes.io/component: api
type: Opaque
stringData:
  DB_PASSWORD: "REPLACE_ME"
  JWT_SECRET: "REPLACE_ME"
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: chronos-api-sa
  namespace: production
  labels:
    app.kubernetes.io/name: chronos-api
    app.kubernetes.io/component: api
automountServiceAccountToken: false
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: chronos-api
  namespace: production
  labels:
    app.kubernetes.io/name: chronos-api
    app.kubernetes.io/component: api
    app.kubernetes.io/part-of: chronos
    app.kubernetes.io/managed-by: argocd
spec:
  replicas: 3
  revisionHistoryLimit: 5
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0
      maxSurge: 1
  selector:
    matchLabels:
      app.kubernetes.io/name: chronos-api
      app.kubernetes.io/component: api
  template:
    metadata:
      labels:
        app.kubernetes.io/name: chronos-api
        app.kubernetes.io/component: api
        app.kubernetes.io/part-of: chronos
    spec:
      serviceAccountName: chronos-api-sa
      automountServiceAccountToken: false
      securityContext:
        runAsNonRoot: true
        runAsUser: 10001
        runAsGroup: 10001
        fsGroup: 10001
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: api
          image: chronos-api:1.0.0
          imagePullPolicy: IfNotPresent
          ports:
            - name: http
              containerPort: 8080
              protocol: TCP
          env:
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: chronos-api-secrets
                  key: DB_PASSWORD
            - name: JWT_SECRET
              valueFrom:
                secretKeyRef:
                  name: chronos-api-secrets
                  key: JWT_SECRET
          resources:
            requests:
              cpu: "250m"
              memory: "256Mi"
            limits:
              cpu: "500m"
              memory: "512Mi"
          livenessProbe:
            httpGet:
              path: /health/live
              port: http
            initialDelaySeconds: 30
            periodSeconds: 10
            timeoutSeconds: 3
            failureThreshold: 3
          readinessProbe:
            httpGet:
              path: /health/ready
              port: http
            initialDelaySeconds: 10
            periodSeconds: 5
            timeoutSeconds: 3
            failureThreshold: 3
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop:
                - ALL
---
apiVersion: v1
kind: Service
metadata:
  name: chronos-api
  namespace: production
  labels:
    app.kubernetes.io/name: chronos-api
    app.kubernetes.io/component: api
spec:
  type: ClusterIP
  selector:
    app.kubernetes.io/name: chronos-api
    app.kubernetes.io/component: api
  ports:
    - name: http
      port: 8080
      targetPort: http
      protocol: TCP
```

---

## Melhorias aplicadas

- Substituição de `replicas: 1` por `replicas: 3` para alta disponibilidade;
- Remoção da tag `latest` e uso de imagem versionada;
- Remoção de secrets hardcoded do Deployment;
- Uso de `Secret` com `secretKeyRef`;
- Inclusão de requests e limits;
- Inclusão de probes de saúde;
- Execução como usuário não-root;
- Bloqueio de privilege escalation;
- Remoção de capabilities Linux;
- Uso de `seccompProfile: RuntimeDefault`;
- ServiceAccount dedicada;
- Rolling update com `maxUnavailable: 0`;
- Labels padronizadas;
- Service interno para expor a aplicação.

---

## Justificativa

O componente **Before** aparece ao apresentar o Deployment legado, seus problemas atuais e riscos operacionais.  
O componente **After** aparece ao definir o estado desejado: manifest moderno, seguro, versionado, com alta disponibilidade e boas práticas Kubernetes.  
O componente **Bridge** aparece ao pedir a transformação do manifest antigo em recursos modernos, incluindo Secret, ServiceAccount, Deployment, Service e explicação das melhorias.