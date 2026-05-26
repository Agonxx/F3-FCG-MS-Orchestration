# FCG-MS-Orchestration

Repositório de orquestração da plataforma **FIAP Cloud Games** — Fase 3.

Centraliza o `docker-compose.yml` (desenvolvimento local) e os manifestos Kubernetes de todos os microsserviços, incluindo a stack completa de observabilidade e o API Gateway.

---

## Stack da Fase 3

| Componente | Tecnologia | Descrição |
|---|---|---|
| API Gateway | Kong 3.7 (DB-less) | Ponto de entrada único, validação JWT, roteamento |
| Observabilidade | Prometheus 2.53 + Grafana 11 | Métricas, latência, taxa de erros |
| NoSQL | MongoDB 7 | Avaliações de jogos (CatalogAPI) |
| Cache | Redis 7 | Cache da listagem de jogos (CatalogAPI) |
| Serverless | AWS Lambda + SQS | Substitui NotificationsAPI (repo próprio) |
| Orquestração | Kubernetes (Docker Desktop Kind) | Todos os serviços |

---

## Repositórios dos serviços

| Serviço | Repositório | Porta K8s | Descrição |
|---|---|---|---|
| UsersAPI | FCG-MS-UsersAPI | NodePort 30001 | Usuários e autenticação JWT |
| CatalogAPI | FCG-MS-CatalogAPI | NodePort 30002 | Catálogo, biblioteca, avaliações |
| PaymentsAPI | FCG-MS-PaymentsAPI | NodePort 30003 | Pagamentos (event-driven) |
| NotificationsFunction | FCG-MS-NotificationsFunction | AWS Lambda | Notificações serverless via SQS |

> A `NotificationsAPI` foi substituída pela `NotificationsFunction`. Seu repositório está arquivado.

---

## Pré-requisitos

| Ferramenta | Versão mínima |
|---|---|
| [Docker Desktop](https://www.docker.com/products/docker-desktop/) | 24+ com Kubernetes (Kind) habilitado |
| kubectl | Incluso no Docker Desktop |
| [AWS CLI](https://aws.amazon.com/cli/) | Para deploy da Lambda |
| [AWS SAM CLI](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/install-sam-cli.html) | Para deploy da Lambda |
| Conta AWS Academy | Créditos disponíveis |

**Estrutura de pastas esperada:**
```
projeto/
├── FCG-MS-Orchestration/   ← este repo
├── FCG-MS-UsersAPI/
├── FCG-MS-CatalogAPI/
├── FCG-MS-PaymentsAPI/
├── FCG-MS-NotificationsAPI/  (arquivado)
└── FCG-MS-NotificationsFunction/
```

---

## Subindo o ambiente — passo a passo completo

### Etapa 1 — Deploy da AWS Lambda (fazer primeiro)

A Lambda precisa existir antes de subir o K8s para que as URLs das filas SQS estejam disponíveis.

Consulte o README do repositório `FCG-MS-NotificationsFunction` para o passo a passo completo. Em resumo:

```bash
# Configurar credenciais do AWS Academy
aws configure set aws_access_key_id     SEU_ACCESS_KEY_ID
aws configure set aws_secret_access_key SEU_SECRET_ACCESS_KEY
aws configure set aws_session_token     SEU_SESSION_TOKEN
aws configure set region                us-east-1

# Build e deploy
cd FCG-MS-NotificationsFunction
sam build
sam deploy --guided
```

Após o deploy, copie as URLs das filas exibidas nos Outputs do SAM.

---

### Etapa 2 — Atualizar ConfigMaps com as URLs SQS

Edite os arquivos abaixo substituindo `PREENCHER_APOS_SAM_DEPLOY` pelas URLs reais:

**`k8s/usersapi-configmap.yaml`:**
```yaml
sqs-user-created-url: "https://sqs.us-east-1.amazonaws.com/SEU_ACCOUNT_ID/fcg-user-created"
```

**`k8s/paymentsapi-configmap.yaml`:**
```yaml
sqs-payment-processed-url: "https://sqs.us-east-1.amazonaws.com/SEU_ACCOUNT_ID/fcg-payment-processed"
```

---

### Etapa 3 — Preencher o secret de credenciais AWS

Gere os valores base64 das credenciais da sessão atual:

```bash
echo -n "SEU_ACCESS_KEY_ID"     | base64
echo -n "SEU_SECRET_ACCESS_KEY" | base64
echo -n "SEU_SESSION_TOKEN"     | base64
```

Edite `k8s/aws-secret.yaml` com os valores gerados.

> As credenciais do Academy expiram a cada 4 horas. Repita esta etapa e rode `kubectl apply -f k8s/aws-secret.yaml` a cada reinício do lab.

---

### Etapa 4 — Build das imagens Docker

Na raiz de cada repositório de microsserviço:

```bash
docker build -t usersapi:latest    ./FCG-MS-UsersAPI
docker build -t catalogapi:latest  ./FCG-MS-CatalogAPI
docker build -t paymentsapi:latest ./FCG-MS-PaymentsAPI
```

---

### Etapa 5 — Subir tudo no Kubernetes

```bash
# Criar namespace
kubectl apply -f k8s/namespace.yaml

# Aplicar todos os manifests (ordem importa: secrets antes dos deployments)
kubectl apply -f k8s/aws-secret.yaml
kubectl apply -f k8s/

# Acompanhar subida dos pods
kubectl get pods -n fiapcloudgames -w
```

Aguarde todos os pods ficarem `Running`:

```
NAME                             READY   STATUS    
usersapi-xxx                     1/1     Running   
catalogapi-xxx                   1/1     Running   
paymentsapi-xxx                  1/1     Running   
kong-xxx                         1/1     Running   
prometheus-xxx                   1/1     Running   
grafana-xxx                      1/1     Running   
mongo-xxx                        1/1     Running   
redis-xxx                        1/1     Running   
```

---

## Serviços disponíveis após subir

| URL | Serviço | Credenciais |
|---|---|---|
| `http://localhost:30000` | **Kong API Gateway** — entrada da API | — |
| `http://localhost:30001` | Kong Admin API | — |
| `http://localhost:30090` | Prometheus | — |
| `http://localhost:30300` | **Grafana** — dashboard de métricas | admin / admin |
| `http://localhost:30672` | RabbitMQ Management | guest / guest |

> Todas as requisições à API devem passar pelo Kong (`30000`), não diretamente nos serviços.

---

## Usando a API via Kong

### 1. Cadastrar usuário (público)
```bash
curl -X POST http://localhost:30000/api/usuarios \
  -H "Content-Type: application/json" \
  -d '{"nome":"João Silva","email":"joao@email.com","senhaHash":"Senha123!","nivel":1}'
```

### 2. Login (público)
```bash
curl -X POST http://localhost:30000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@fcg.com","senha":"A123"}'
```

Guarde o token JWT retornado.

### 3. Listar jogos (protegido)
```bash
curl http://localhost:30000/api/jogos \
  -H "Authorization: Bearer SEU_TOKEN_JWT"
```

### 4. Comprar jogo (protegido)
```bash
curl -X POST http://localhost:30000/api/biblioteca/1/comprar \
  -H "Authorization: Bearer SEU_TOKEN_JWT"
```

### 5. Avaliar jogo (MongoDB)
```bash
curl -X POST http://localhost:30000/api/jogos/1/avaliacoes \
  -H "Authorization: Bearer SEU_TOKEN_JWT" \
  -H "Content-Type: application/json" \
  -d '{"nota":5,"comentario":"Jogo incrível!"}'
```

---

## Observabilidade

### Grafana
Acesse `http://localhost:30300` (admin/admin).

O dashboard **"FIAP Cloud Games — Observabilidade"** já está pré-configurado com:
- Requisições por segundo por serviço
- Taxa de erros (5xx)
- Latência P95
- Distribuição por status code HTTP
- Requisições em andamento

### Prometheus
Acesse `http://localhost:30090` para consultas manuais em PromQL.

Exemplos de queries úteis:
```promql
# Total de requisições por serviço
sum(rate(http_requests_received_total[1m])) by (app)

# Latência P95
histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket[1m])) by (app, le))

# Taxa de erros 5xx
sum(rate(http_requests_received_total{code=~"5.."}[1m])) by (app)
```

---

## Logs da Lambda (CloudWatch)

```bash
# Logs em tempo real
sam logs -n NotificationsFunction --stack-name fcg-notifications --tail
```

Saída esperada:
```
[EMAIL] Boas-vindas | Para: joao@email.com | Nome: João Silva
[EMAIL] Confirmação de compra | UserId: 2 | Jogo: Elden Ring | Preço: R$199,90 | Status: Approved
```

---

## Renovando credenciais AWS (a cada sessão do Academy)

```bash
# 1. No portal Academy: Start Lab → AWS Details → Show → copiar credenciais

# 2. Atualizar local
aws configure set aws_access_key_id     NOVA_KEY
aws configure set aws_secret_access_key NOVO_SECRET
aws configure set aws_session_token     NOVO_TOKEN

# 3. Atualizar no K8s
# Edite k8s/aws-secret.yaml com os novos valores base64 e aplique:
kubectl apply -f k8s/aws-secret.yaml
kubectl rollout restart deployment/usersapi    -n fiapcloudgames
kubectl rollout restart deployment/paymentsapi -n fiapcloudgames
```

---

## Estrutura do repositório

```
FCG-MS-Orchestration/
├── docker-compose.yml          ← ambiente de desenvolvimento local
└── k8s/
    ├── namespace.yaml
    │
    ├── # ── Microsserviços ──────────────────────────
    ├── usersapi-deployment.yaml
    ├── usersapi-service.yaml
    ├── usersapi-configmap.yaml
    ├── usersapi-secret.yaml
    ├── catalogapi-deployment.yaml
    ├── catalogapi-service.yaml
    ├── catalogapi-configmap.yaml
    ├── catalogapi-secret.yaml
    ├── paymentsapi-deployment.yaml
    ├── paymentsapi-service.yaml
    ├── paymentsapi-configmap.yaml
    ├── paymentsapi-secret.yaml
    │
    ├── # ── Infraestrutura ──────────────────────────
    ├── sqlserver-deployment.yaml
    ├── sqlserver-service.yaml
    ├── rabbitmq-deployment.yaml
    ├── rabbitmq-service.yaml
    ├── mongo-deployment.yaml
    ├── mongo-service.yaml
    ├── redis-deployment.yaml
    ├── redis-service.yaml
    │
    ├── # ── API Gateway ─────────────────────────────
    ├── kong-configmap.yaml     ← kong.yml declarativo (rotas, JWT, consumers)
    ├── kong-deployment.yaml
    ├── kong-service.yaml
    │
    ├── # ── Observabilidade ─────────────────────────
    ├── prometheus-rbac.yaml    ← permissões para K8s Service Discovery
    ├── prometheus-configmap.yaml
    ├── prometheus-deployment.yaml
    ├── prometheus-service.yaml
    ├── grafana-configmap.yaml  ← datasource + dashboard pré-configurados
    ├── grafana-deployment.yaml
    ├── grafana-service.yaml
    │
    └── # ── AWS ─────────────────────────────────────
        └── aws-secret.yaml     ← credenciais temporárias do AWS Academy
```
