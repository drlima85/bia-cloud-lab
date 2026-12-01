# Inventário Técnico de Infraestrutura AWS — Desafio 03

> **Projeto:** BIA Cloud Lab — D2NS<br>
> **Trilha:** Estratégias de Deploy & Resiliência no Amazon ECS (`04-deploy-strategies`)<br>
> **Desafio:** `03-blue-green` (Blue/Green Nativo Amazon ECS)<br>
> **Data da Coleta Read-Only:** 01/12/2026 UTC<br>
> **Conta AWS:** `123456789012` (Sanitizada para documentação pública)<br>
> **Região Operacional:** `us-east-2` (Ohio)<br>
> **Identidade Operacional:** `arn:aws:iam::123456789012:user/AGY-AWS-LAB` (`--profile agy-aws-lab`)<br>
> **Modo de Coleta:** Somente Leitura (Read-Only) — Nenhuma mutação executada

---

## 🎯 1. Resumo Executivo do Estado Atual

Na data da auditoria (`01/12/2026`), o ambiente encontra-se em **repouso de computação e com o Application Load Balancer desprovisionado**:
- **ECS Cluster (`cluster-bia-app`):** Ativo, com `desiredCount = 0`, `runningTasksCount = 0` e `registeredContainerInstancesCount = 0`.
- **Auto Scaling Group:** Capacidade `0/0/0` (nenhuma instância EC2 ativa).
- **Application Load Balancer (`bia-cloud-alb`):** **Excluído da conta** (`LoadBalancerNotFound`); os Target Groups `tg-bia-cloud-a`, `tg-bia-cloud-b` e `tg-bia-app` permanecem registrados sem ALB associado (`LoadBalancerArns: []`).
- **Amazon RDS (`bia-cloud`):** No estado **`stopped`** (com auto-restart programado pela AWS para `08/12/2026 02:11:27 UTC`).
- **Amazon ECR (`bia-cloud-lab`):** Imagens preservadas e prontas (`elasticache-v2`, `2f3b6ab`, entre outras).

---

## 🏗️ 2. Amazon ECS, Capacity Provider e Auto Scaling Group

### 2.1. Cluster ECS (`cluster-bia-app`)
| Atributo | Valor Observado via AWS CLI |
|---|---|
| **Cluster Name / Status** | `cluster-bia-app` / `ACTIVE` |
| **Container Instances / Running Tasks** | `0` / `0` |
| **Serviços Ativos** | `1` (`service-bia-cloud-alb`) |
| **Capacity Providers** | `FARGATE`, `FARGATE_SPOT`, `Infra-ECS-Cluster-cluster-bia-app-AsgCapacityProvider` (padrão, Weight: 1) |
| **Container Insights** | `disabled` |

### 2.2. Serviço ECS (`service-bia-cloud-alb`)
| Parâmetro | Configuração Observada na AWS |
|---|---|
| **Service Name / Status** | `service-bia-cloud-alb` / `ACTIVE` |
| **Launch Type / Desired Count** | `EC2` / `0` (durante os testes: `2`) |
| **Task Definition Atual (PRIMARY)** | `task-def-bia-cloud-alb:9` |
| **Deployment Controller** | `ECS` (Nativo — **sem** AWS CodeDeploy) |
| **Deployment Strategy** | `BLUE_GREEN` |
| **Bake Time (`bakeTimeInMinutes`)** | **`3` minutos** |
| **Min Healthy / Max Percent** | `100%` / `200%` |
| **Circuit Breaker** | `enable: true`, `rollback: true`, `thresholdConfiguration: BOUNDED_PERCENT (50)` |
| **Placement Strategy** | `spread (ecs.availability-zone)`, `spread (instanceId)` |
| **Health Check Grace Period** | `0` segundos |
| **Enable Execute Command** | `false` |
| **Primary / Alternate Target Groups** | `tg-bia-cloud-a` / `tg-bia-cloud-b` |
| **Production / Test Listener Rules** | Dois ARNs de regra distintos vinculados ao **mesmo listener** (`.../listener-rule/app/bia-cloud-alb/<ALB_ID>/<LISTENER_ID>/<RULE_ID>`) |
| **Blue/Green Infrastructure Role** | `arn:aws:iam::123456789012:role/role-bia-cloud-blue-green` |

### 2.3. Capacity Provider, ASG e Launch Template
| Componente | Configuração Observada |
|---|---|
| **Capacity Provider** | `EC2_AUTOSCALING`, `managedScaling: ENABLED` (`targetCapacity: 100%`, `instanceWarmupPeriod: 300s`), `managedDraining: ENABLED` |
| **Auto Scaling Group** | `MinSize: 0`, `MaxSize: 0`, `DesiredCapacity: 0`, AZs `us-east-2a` e `us-east-2b` |
| **Launch Template** | `ECSLaunchTemplate_46ekIKEeI83p` (v1), `t3.small`, AMI `ami-030831d5502ebf96d` (AL2023 ECS-optimized), Profile `ecsInstanceRole`, SG `bia-cluster` |

---

## 📦 3. Task Definitions (`task-def-bia-cloud-alb`) e Imagens ECR

### 3.1. Evolução das Revisões
Foram registradas 10 revisões na família `task-def-bia-cloud-alb`:
- **`:1` a `:5`:** `networkMode: awsvpc`, `hostPort: 8080`.
- **`:6` a `:10`:** `networkMode: bridge`, `hostPort: 0` (portas dinâmicas no host EC2), `containerPort: 8080`, `name: "porta-aleatoria"`, `appProtocol: "http"`.

### 3.2. Detalhamento das Revisões `:9` e `:10` e Imagens ECR

| Atributo | Revisão `:9` (Botão Verde — *relatado*) | Revisão `:10` (Botão Roxo — *relatado*) |
|---|---|---|
| **Registro (UTC)** | `2026-11-30T01:19:26.570Z` | `2026-11-30T01:22:58.158Z` |
| **Registrada por** | `arn:aws:iam::123456789012:root` | `arn:aws:iam::123456789012:root` |
| **Network Mode / Compat.** | `bridge` / `EC2` (`X86_64` Linux) | `bridge` / `EC2` (`X86_64` Linux) |
| **CPU / Memory / Reservation** | `512` / `512` / `225` | `512` / `512` / `225` |
| **Port Mapping** | `containerPort: 8080`, `hostPort: 0` (`porta-aleatoria`) | `containerPort: 8080`, `hostPort: 0` (`porta-aleatoria`) |
| **Execution Role** | `arn:aws:iam::123456789012:role/ecsTaskExecutionRole` | `arn:aws:iam::123456789012:role/ecsTaskExecutionRole` |
| **Log Group** | `/ecs/task-def-bia-cloud-alb` (`us-east-2`, prefix `ecs`) | `/ecs/task-def-bia-cloud-alb` (`us-east-2`, prefix `ecs`) |
| **Tag ECR Associada** | **`elasticache-v2`** | **`2f3b6ab`** |
| **Image Digest** | `sha256:65cecfbdb09835fc5c7206a9cb850044579f74b4cb38335366f02922479b63e2` | `sha256:530470a6436e78033fdcdd07e89dce77cce5ec7175029245e0749876a6dde17d` |
| **Tamanho / Push (UTC)** | `299.780.567 bytes` / `2026-11-03T19:06:30Z` | `262.963.493 bytes` / `2026-11-21T22:42:51Z` |
| **Último Pull ECR (UTC)** | `2026-11-30T13:44:06Z` | `2026-11-30T21:10:39Z` |

> [!WARNING]
> **Hardening Pendente:** Ambas as revisões `:9` e `:10` na AWS ainda possuem `DB_PWD`, `DB_HOST`, `DB_USER` e `CACHE_ENDPOINT` definidos em texto claro no bloco `environment`. Nos templates sanitizados em [`../templates/abordagem-c-ecs-nativo/task-def-alb.example.json`](../templates/abordagem-c-ecs-nativo/task-def-alb.example.json), `DB_PWD` foi migrado para `secrets` via AWS SSM Parameter Store.

* **Outras tags ativas no repositório ECR `bia-cloud-lab` (`MUTABLE`, `AES256`):** `83a1f07`, `rolling-purple-v1`, `elasticache-v1`, `4.2.0`.
* **Preservação do Desafio 02:** `task-def-bia-cloud-app` revisões `:14` a `:18` (incluindo `:15` e `:16`) permanecem intactas.

---

## 🌐 4. Rede, ALB, Target Groups, Route 53 e ACM

### 4.1. VPC, Subnets e Security Groups
* **VPC:** VPC padrão (`IsDefault: true`, `available`), **CIDR real `172.31.0.0/16`**, Internet Gateway ativo (`0.0.0.0/0`).
* **Subnets Públicas:**
  * `us-east-2a`: `172.31.0.0/20` (4090 IPs disponíveis)
  * `us-east-2b`: `172.31.16.0/20` (4090 IPs disponíveis)
  * `us-east-2c`: `172.31.32.0/20` (4091 IPs disponíveis)
* **Security Groups Relevantes:**
  * `bia-alb`: Inbound `80/tcp` (`0.0.0.0/0`), `443/tcp` (`0.0.0.0/0`) e `8443/tcp` (`<SEU_IP_PUBLICO>/32` — `Blue Green - Test Listener`).
  * `bia-cluster`: Inbound **`0-65535/tcp` originado do SG `bia-alb`** (`acesso do alb as tasks ECS`) — regra essencial para alcançar portas dinâmicas (`hostPort: 0`) em modo `bridge`.
  * `bia-app`, `rds-sg`, `bia-cache`, `bia-alb-ia`, `bia-task-ia`: preservados na VPC.

### 4.2. Application Load Balancer, Listeners e Target Groups
* **ALB (`bia-cloud-alb`):** **Não encontrado** na coleta (`describe-load-balancers: []`, `describe-listeners: LoadBalancerNotFound`). Foi excluído após a conclusão dos testes.
* **Arquitetura de Listener Relatada e Inferida pelas Regras no ECS:** Um único listener **`HTTPS:443`**, onde `productionListenerRule` correspondia à regra **Default** e `testListenerRule` correspondia à regra por **Host Header** (ambos os ARNs referenciados em `service-bia-cloud-alb` compartilham o mesmo `<LISTENER_ID>`).

| Target Group | Protocolo / Porta | Target Type | Health Check | Matcher | Load Balancer | Targets Atuais |
|---|:---:|:---:|---|---|---|:---:|
| **`tg-bia-cloud-a`** | `HTTP:80` | `instance` | `HTTP /api/versao` (`traffic-port`, `30s/5s`, `5/2`) | `200` | *Nenhum (órfão)* | `[]` |
| **`tg-bia-cloud-b`** | `HTTP:80` | `instance` | `HTTP /api/versao` (`traffic-port`, `30s/5s`, `5/2`) | `200` | *Nenhum (órfão)* | `[]` |
| **`tg-bia-app`** | `HTTP:80` | `ip` | `HTTP /` (`traffic-port`, `30s/5s`, `5/2`) | `200` | *Nenhum (órfão)* | `[]` |

> [!NOTE]
> **Lacuna de Permissão:** `elbv2:DescribeTargetGroupAttributes` retornou `AccessDenied` para `AGY-AWS-LAB` (não foi possível confirmar o valor atual de `deregistration_delay.timeout_seconds`).

### 4.3. Route 53 e AWS Certificate Manager (ACM)
* **Lacuna de Permissão:** `route53:ListHostedZones`, `acm:ListCertificates` e `acm:DescribeCertificate` retornaram `AccessDenied` para `AGY-AWS-LAB`. Os registros DNS de produção/teste e metadados do certificado ACM não puderam ser auditados nesta sessão.

---

## 🗄️ 5. RDS, ElastiCache, CloudWatch e IAM Roles

### 5.1. Amazon RDS & ElastiCache
| Serviço | Recurso | Estado Atual | Detalhes |
|---|---|---|---|
| **RDS** | `bia-cloud` | **`stopped`** | PostgreSQL `18.3`, `db.t3.micro`, `20 GB gp3` criptografado, `DeletionProtection: true`, endpoint `<RDS_ENDPOINT>:5432`, **`AutomaticRestartTime`: `2026-12-08T02:11:27Z`** |
| **ElastiCache** | Clusters / Replication Groups | `[]` (nenhum ativo) | Desprovisionado (`DescribeServerlessCaches` retornou `AccessDenied`) |

### 5.2. Amazon CloudWatch Logs & Alarms
* **Log Groups:**
  * `/ecs/task-def-bia-cloud-alb`: retenção **7 dias**, `27.228 bytes`, contém os log streams dos testes de `30/11/2026` (`logs:GetLogEvents` retornou `AccessDeniedException`).
  * `/ecs/task-def-bia-cloud-app` e `/ecs/task-def-bia-cloud-cache`: preservados.
* **CloudWatch Alarms:** Alarmes de Managed Scaling do ASG (`AlarmHigh` e `AlarmLow`) ativos em estado `OK`.

### 5.3. IAM Roles Identificadas (`iam:GetRole`)
| Role | Trust Policy Principal | Último Uso Observado (UTC) | Finalidade |
|---|---|---|---|
| **`role-bia-cloud-blue-green`** | `ecs.amazonaws.com` | `2026-12-01T02:04:05Z` | Role de infraestrutura para o ECS gerenciar Target Groups e Listener Rules no Blue/Green nativo. |
| **`ecsTaskExecutionRole`** | `ecs-tasks.amazonaws.com` | `2026-12-01T02:03:24Z` | Pull de imagens no ECR e envio de logs ao CloudWatch Logs. |
| **`ecsInstanceRole`** | `ec2.amazonaws.com` | `2026-12-01T02:04:47Z` | Registro e operação das instâncias EC2 no cluster ECS. |

> *Nota:* `iam:ListAttachedRolePolicies` e `iam:ListRolePolicies` retornaram `AccessDenied` para `AGY-AWS-LAB`.
