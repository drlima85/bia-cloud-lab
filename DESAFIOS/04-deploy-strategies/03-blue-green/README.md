# Desafio 03 — Blue/Green Deployment Nativo no Amazon ECS

> **Projeto:** BIA Cloud Lab — D2NS<br>
> **Trilha:** Estratégias de Deploy & Resiliência (`04-deploy-strategies`)<br>
> **Referência educacional:** Formação AWS — Henrylle Maia<br>
> **Implementação e Engenharia SRE:** Danilo Lima — D2NS<br>
> **Status:** 🟢 **Blue/Green Nativo ECS Homologado na Nuvem** | 🛑 **Standby / ALB Desprovisionado ($0,00/h computação)**<br>
> **Nota de Sanitização:** Contas AWS (`123456789012`), ARNs, endpoints e endereços IP utilizam valores didáticos ou placeholders para conformidade pública.

---

## 🎯 1. Objetivo Arquitetural

Implementar e validar na AWS a estratégia de **Blue/Green Deployment Nativo do Amazon ECS** (sem AWS CodeDeploy) para a aplicação BIA (`service-bia-cloud-alb`), utilizando instâncias EC2 em rede `bridge` com **portas dinâmicas (`hostPort: 0`)**, dois Target Groups de tipo `instance` (`tg-bia-cloud-a` e `tg-bia-cloud-b`), **listener único `HTTPS:443`** com regras separadas para produção (Default) e homologação (Host Header), e **`bakeTimeInMinutes: 3`**.

---

## 📊 2. Matriz de Maturidade, Evidências e Lacunas

Em conformidade com a governança do repositório, o estado técnico está classificado em três categorias estritas:

| Categoria | Situação | Detalhamento |
|---|:---:|---|
| **Confirmado na AWS (CLI Read-Only)** | ✅ Comprovado | Serviço `service-bia-cloud-alb` configurado com `deploymentController: ECS`, `strategy: BLUE_GREEN`, `bakeTimeInMinutes: 3`, `tg-bia-cloud-a` e `tg-bia-cloud-b` (`HTTP:80`, tipo `instance`, health check `/api/versao`), `role-bia-cloud-blue-green` (trust `ecs.amazonaws.com`), revisões `task-def-bia-cloud-alb:9` (`elasticache-v2`) e `:10` (`2f3b6ab`) em modo `bridge` (`hostPort: 0`), VPC `172.31.0.0/16`, SG `bia-cluster` liberando TCP `0-65535` de `bia-alb`, cronologia de 2 deployments Blue/Green bem-sucedidos e alternância `tg-bia-cloud-b` $\to$ `tg-bia-cloud-a` $\to$ `tg-bia-cloud-b`. |
| **Documentado / Relatado pelo Operador** | 📝 Registrado | Implementação manual via Console AWS; arquitetura de listener único `HTTPS:443` com regra **Default** para produção e regra por **Host Header** para teste; validação visual entre botão **verde** (`:9`) e botão **roxo** (`:10`); abordagens anteriores (`abordagem-a-manual-alb` e `abordagem-b-codedeploy`) mantidas como referências teóricas não executadas. |
| **Lacunas de Validação na AWS** | ⚠️ Não Comprovado | 1. **Regras e pesos do Listener `HTTPS:443`:** O ALB `bia-cloud-alb` foi excluído após o encerramento do laboratório (`LoadBalancerNotFound`).<br>2. **Timestamps individuais de `TestTrafficShift` e `ProductionTrafficShift`:** `ecs:ListServiceDeployments`, `ecs:DescribeServiceRevisions` e `cloudtrail:LookupEvents` retornaram `AccessDeniedException` para `AGY-AWS-LAB`.<br>3. **Atributos de Target Group (`deregistration_delay`), Route 53, ACM e Logs detalhados:** Chamadas `elbv2:DescribeTargetGroupAttributes`, `route53:ListHostedZones`, `acm:*`, `iam:List*RolePolicies` e `logs:GetLogEvents` retornaram `AccessDenied`.<br>4. **Zero Downtime:** Não há telemetria HTTP contínua registrada durante os deploys de 30/11 — portanto **não se afirma zero downtime**. |

---

## 🏗️ 3. Arquitetura Executada — Blue/Green Nativo do Amazon ECS

```mermaid
flowchart TD
    subgraph Clients["Tráfego Externo"]
        ProdUser["Produção (Regra Default)"]
        TestUser["Homologação (Host Header de Teste)"]
    end

    subgraph Edge["ALB (HTTPS:443 — Listener Único)"]
        ALB["Application Load Balancer<br/>bia-cloud-alb (us-east-2)"]
        L443["Listener HTTPS:443<br/>Certificado ACM"]
        RuleDefault["Production Listener Rule<br/>(Regra Default -> Produção)"]
        RuleHost["Test Listener Rule<br/>(Host Header -> Teste Green)"]
    end

    subgraph ECS["Amazon ECS (cluster-bia-app)"]
        Service["ECS Service: service-bia-cloud-alb<br/>Controller: ECS | Strategy: BLUE_GREEN<br/>Bake Time: 3 min | Role: role-bia-cloud-blue-green"]
        TGA["tg-bia-cloud-a<br/>HTTP:80 | Type: instance | HC: /api/versao"]
        TGB["tg-bia-cloud-b<br/>HTTP:80 | Type: instance | HC: /api/versao"]
    end

    subgraph Compute["EC2 Bridge + Portas Dinâmicas (VPC 172.31.0.0/16)"]
        EC2["2x EC2 t3.small (us-east-2a / 2b)<br/>SG bia-cluster: TCP 0-65535 de bia-alb"]
        Task9["Tasks Rev :9 (elasticache-v2 — Botão Verde)<br/>containerPort 8080 -> hostPort 0 (efêmera)"]
        Task10["Tasks Rev :10 (2f3b6ab — Botão Roxo)<br/>containerPort 8080 -> hostPort 0 (efêmera)"]
    end

    ProdUser --> ALB
    TestUser --> ALB
    ALB --> L443
    L443 --> RuleDefault
    L443 --> RuleHost
    RuleDefault --> TGB
    RuleHost -.->|Durante Test/Bake| TGA
    Service -->|Gerencia regras e TGs| L443
    TGA --> Task10
    TGB --> Task9
    Task9 --> EC2
    Task10 --> EC2
```

### Decisões Arquiteturais Adotadas na Execução Real
1. **Blue/Green Nativo ECS (`strategy: BLUE_GREEN`):** Dispensa AWS CodeDeploy e `appspec.yaml`. O próprio Control Plane do ECS gerencia os dois Target Groups, as regras de listener e o tempo de espera (`bakeTimeInMinutes: 3`) utilizando a role `role-bia-cloud-blue-green` (`ecs.amazonaws.com`).
2. **Rede `bridge` com Portas Dinâmicas (`hostPort: 0`):** Diferente do Desafio 02 (`awsvpc` com `hostPort: 8080`), as revisões `:9` e `:10` de `task-def-bia-cloud-alb` operam em modo `bridge` com porta dinâmica no host, permitindo múltiplas tasks por instância EC2 sem conflito de porta e registrando instâncias nos Target Groups tipo `instance` (`HTTP:80`). O Security Group `bia-cluster` libera `0-65535/tcp` a partir de `bia-alb`.
3. **Listener Único `HTTPS:443`:** Produção roteada pela regra **Default** e tráfego de pré-cutover isolado por regra **Host Header**, evitando abrir uma segunda porta de listener público no ALB.

---

## 🔬 4. Evidências Empíricas dos Deployments na AWS

### 4.1. Imagens ECR e Task Definitions (`task-def-bia-cloud-alb`)
* **Revisão `:9` (Botão Verde):** Imagem `123456789012.dkr.ecr.us-east-2.amazonaws.com/bia-cloud-lab@sha256:65cecfbdb09835fc5c7206a9cb850044579f74b4cb38335366f02922479b63e2` (tag ECR **`elasticache-v2`**).
* **Revisão `:10` (Botão Roxo):** Imagem `123456789012.dkr.ecr.us-east-2.amazonaws.com/bia-cloud-lab@sha256:530470a6436e78033fdcdd07e89dce77cce5ec7175029245e0749876a6dde17d` (tag ECR **`2f3b6ab`**).

### 4.2. Resumo Cronológico dos Eventos Observados (30/11/2026 UTC)

| Marco | Horário (UTC) | Origem $\to$ Destino | Alternância de Target Groups & Resultado |
|---|---|---|---|
| **Falha Inicial** | `13:34:03` – `13:35:01` | Serviço criado (`:9`) | Falha por ausência de instâncias EC2 no cluster (`No Container Instances were found`). |
| **Baseline `:9`** | `13:43:04` – `13:49:13` | ASG `0 -> 2` / `:9` | 2 tasks iniciadas, 2 targets em **`tg-bia-cloud-b`**, deployment concluído. |
| **1º Blue/Green** | `21:10:38` – `21:16:38` | **`:9` $\to$ `:10`** (`2f3b6ab`) | Novas tasks registradas em **`tg-bia-cloud-a`** (`21:11:09`); após ~4m27s (compatível com health check + **bake time de 3 min**), cleanup das 2 tasks `:9` e drenagem de **`tg-bia-cloud-b`** (`21:15:36`–`21:15:45`). |
| **2º Blue/Green** | `21:19:44` – `21:25:11` | **`:10` $\to$ `:9`** (`elasticache-v2`) | Novas tasks registradas em **`tg-bia-cloud-b`** (`21:20:13`); após ~3m55s, cleanup das 2 tasks `:10` e drenagem de **`tg-bia-cloud-a`** (`21:24:08`–`21:24:18`). |
| **Standby** | `01/12 02:01` – `02:05` | ASG `2 -> 0` / ECS `-> 0` | Tasks paradas, targets desregistrados e instâncias EC2 terminadas; ALB `bia-cloud-alb` excluído posteriormente. |

> [!NOTE]
> A linha do tempo forense completa encontra-se em [`docs/EXECUTION-LOG.md`](docs/EXECUTION-LOG.md).

---

## ⚖️ 5. Comparativo das Abordagens Blue/Green no ECS

| Critério | Abordagem A: Manual via ALB *(Teórica)* | Abordagem B: AWS CodeDeploy *(Teórica)* | Abordagem C: Blue/Green Nativo ECS *(Executada)* |
|---|:---:|:---:|:---:|
| **Controlador** | Operador / Script CLI | AWS CodeDeploy (`CODE_DEPLOY`) | **Amazon ECS (`ECS` + `strategy: BLUE_GREEN`)** |
| **Quantidade de Serviços** | 2 serviços (`blue` e `green`) | 1 serviço | **1 serviço (`service-bia-cloud-alb`)** |
| **Manifesto Extra** | Não | Obrigatório (`appspec.yaml`) | **Não (configuração nativa no Service)** |
| **Listeners no ALB** | 1 ou 2 listeners | 2 listeners (Prod + Test) | **1 listener `HTTPS:443` (Default + Host Header)** |
| **Gerenciamento de TGs** | Manual / pesos | Automático pelo CodeDeploy | **Automático pelo ECS (`role-bia-cloud-blue-green`)** |
| **Espera Pós-Cutover** | Manual | `terminationWaitTimeInMinutes` | **`bakeTimeInMinutes: 3`** |
| **Status neste Lab** | ⚪ Referência teórica | ⚪ Referência teórica | 🟢 **Implementada e Homologada na AWS** |

---

## 🛠️ 6. Troubleshooting de Engenharia

1. **Falha de Alocação Sem Instâncias EC2 (`No Container Instances were found`):**
   * *Causa:* O serviço `service-bia-cloud-alb` foi criado enquanto o ASG estava em repouso (`DesiredCapacity = 0`).
   * *Solução:* Escalar o ASG para `2` instâncias `t3.small` (`us-east-2a` e `us-east-2b`), provendo folga para a duplicação temporária de tasks ($2 \times \text{desiredCount}$) durante o Blue/Green.
2. **Roteamento com Portas Dinâmicas em Modo `bridge`:**
   * *Requisito:* Com `hostPort: 0`, o Security Group das instâncias (`bia-cluster`) precisa permitir portas efêmeras (`0-65535/tcp`) originadas do Security Group do ALB (`bia-alb`), enquanto os Target Groups operam em `HTTP:80` com `TargetType: instance`.
3. **Hardening de Segredos Pendente nas Task Definitions:**
   * *Achado de Auditoria:* As revisões `:9` e `:10` de `task-def-bia-cloud-alb` mantêm `DB_PWD` em texto claro no bloco `environment`. Nos templates sanitizados desta trilha ([`templates/abordagem-c-ecs-nativo/task-def-alb.example.json`](templates/abordagem-c-ecs-nativo/task-def-alb.example.json)), o padrão recomendado utiliza `secrets` via AWS SSM Parameter Store.

---

## 📁 7. Estrutura de Documentação e Templates

### Documentos Especializados (`docs/`)
* [`docs/AWS-INVENTORY.md`](docs/AWS-INVENTORY.md): Inventário completo atualizado e sanitizado (ECS, Task Defs `:9`/`:10`, ECR, Target Groups, VPC, SGs, RDS, CloudWatch, IAM).
* [`docs/EXECUTION-LOG.md`](docs/EXECUTION-LOG.md): Diário cronológico forense da criação do serviço, falha inicial, 1º e 2º deploys Blue/Green e standby.
* [`docs/GUIA-OPERACIONAL-CLI-ECS.md`](docs/GUIA-OPERACIONAL-CLI-ECS.md): Comandos AWS CLI para Blue/Green nativo do ECS (inspeção, update, `stop-service-deployment` para rollback e standby).
* [`docs/PRE-DEPLOY-CHECKLIST.md`](docs/PRE-DEPLOY-CHECKLIST.md): Pré-requisitos para reativação do ambiente (incluindo recriação do ALB `bia-cloud-alb`, capacidade EC2 e health checks).
* [`docs/IAM-ACCESS-REPORT.md`](docs/IAM-ACCESS-REPORT.md): Auditoria IAM de `AGY-AWS-LAB` (permissões comprovadas vs. bloqueadas) e `role-bia-cloud-blue-green`.
* [`docs/HANDOFF.md`](docs/HANDOFF.md): Resumo executivo de transição, custos em standby e ponte para o [Desafio 04 — Blue/Green AI](../04-blue-green-ai/README.md).

### Templates Sanitizados (`templates/`)
* **Abordagem C — Blue/Green Nativo ECS (Executada):**
  * [`templates/abordagem-c-ecs-nativo/ecs-service-bluegreen-native.example.json`](templates/abordagem-c-ecs-nativo/ecs-service-bluegreen-native.example.json)
  * [`templates/abordagem-c-ecs-nativo/task-def-alb.example.json`](templates/abordagem-c-ecs-nativo/task-def-alb.example.json)
  * [`templates/abordagem-c-ecs-nativo/alb-bluegreen-rules.example.json`](templates/abordagem-c-ecs-nativo/alb-bluegreen-rules.example.json)
* **Referências Teóricas Não Executadas:**
  * [`templates/abordagem-a-manual-alb/`](templates/abordagem-a-manual-alb/) (Blue/Green Manual via ALB)
  * [`templates/abordagem-b-codedeploy/`](templates/abordagem-b-codedeploy/) (Blue/Green Gerenciado via AWS CodeDeploy)
