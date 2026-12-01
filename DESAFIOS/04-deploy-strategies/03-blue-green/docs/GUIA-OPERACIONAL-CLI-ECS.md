# Guia Operacional de CLI — Blue/Green Nativo no Amazon ECS

> **Projeto:** BIA Cloud Lab — D2NS<br>
> **Trilha:** `04-deploy-strategies` | **Desafio:** `03-blue-green`<br>
> **Finalidade:** Referência rápida de AWS CLI para inspeção, deploy Blue/Green nativo do ECS, rollback de deployment em andamento e standby.<br>
> **Nota de Sanitização:** Identificadores utilizam a conta didática `123456789012` e placeholders `${...}`.

---

## 🔑 1. Autenticação Obrigatória

```bash
aws login --profile agy-aws-lab
aws sts get-caller-identity --profile agy-aws-lab --region us-east-2
```

---

## 🔍 2. Inspeção Read-Only (ECS, ECR, Target Groups e ALB)

```bash
# Inspecionar cluster e capacidade registrada:
aws ecs describe-clusters --clusters cluster-bia-app \
  --profile agy-aws-lab --region us-east-2 \
  --query "clusters[0].[status,registeredContainerInstancesCount,runningTasksCount,activeServicesCount]"

# Inspecionar serviço Blue/Green nativo (estratégia, bakeTime, advancedConfiguration e eventos):
aws ecs describe-services --cluster cluster-bia-app --services service-bia-cloud-alb \
  --profile agy-aws-lab --region us-east-2 \
  --query "services[0].{taskDef:taskDefinition,desired:desiredCount,deployConfig:deploymentConfiguration,alb:loadBalancers}"

# Listar revisões da Task Definition:
aws ecs list-task-definitions --family-prefix task-def-bia-cloud-alb \
  --sort DESC --max-items 10 --profile agy-aws-lab --region us-east-2

# Inspecionar Target Groups e saúde dos targets:
aws elbv2 describe-target-groups --names tg-bia-cloud-a tg-bia-cloud-b \
  --profile agy-aws-lab --region us-east-2
aws elbv2 describe-target-health --target-group-arn <TG_ARN> \
  --profile agy-aws-lab --region us-east-2

# Inspecionar listeners e regras do ALB (quando o ALB estiver provisionado):
aws elbv2 describe-listeners --load-balancer-arn <ALB_ARN> \
  --profile agy-aws-lab --region us-east-2
aws elbv2 describe-rules --listener-arn <HTTPS_443_LISTENER_ARN> \
  --profile agy-aws-lab --region us-east-2
```

---

## 🚀 3. Operações Blue/Green Nativo via AWS CLI

> [!IMPORTANT]
> Requer que o ALB `bia-cloud-alb` (listener `HTTPS:443`, regras Default e Host Header) esteja ativo e vinculado em `service-bia-cloud-alb`.

### 3.1. Disparar Novo Blue/Green Deployment
```bash
aws ecs update-service \
  --cluster cluster-bia-app \
  --service service-bia-cloud-alb \
  --task-definition task-def-bia-cloud-alb:10 \
  --profile agy-aws-lab \
  --region us-east-2
```

### 3.2. Acompanhar Service Deployments (se autorizado no IAM)
```bash
aws ecs list-service-deployments \
  --cluster cluster-bia-app --service service-bia-cloud-alb \
  --profile agy-aws-lab --region us-east-2

aws ecs describe-service-deployments \
  --service-deployment-arns <SERVICE_DEPLOYMENT_ARN> \
  --profile agy-aws-lab --region us-east-2
```

### 3.3. Rollback Durante o Bake Time vs. Após Conclusão
* **Durante o Bake Time (antes da finalização do deployment):**
  ```bash
  aws ecs stop-service-deployment \
    --service-deployment-arn <SERVICE_DEPLOYMENT_ARN> \
    --stop-type ROLLBACK \
    --profile agy-aws-lab --region us-east-2
  ```
* **Após a conclusão do deployment (`COMPLETED`):** aciona-se um novo ciclo Blue/Green apontando para a revisão estável anterior (como realizado no 2º deploy `:10 -> :9`):
  ```bash
  aws ecs update-service \
    --cluster cluster-bia-app \
    --service service-bia-cloud-alb \
    --task-definition task-def-bia-cloud-alb:9 \
    --profile agy-aws-lab --region us-east-2
  ```

---

## 🛑 4. Retorno ao Estado de Standby ($0,00/h em Computação)

```bash
# 1. Zerar tarefas do serviço ECS:
aws ecs update-service --cluster cluster-bia-app --service service-bia-cloud-alb \
  --desired-count 0 --profile agy-aws-lab --region us-east-2

# 2. Zerar instâncias EC2 do Auto Scaling Group:
aws autoscaling update-auto-scaling-group \
  --auto-scaling-group-name <ASG_NAME> \
  --min-size 0 --max-size 0 --desired-capacity 0 \
  --profile agy-aws-lab --region us-east-2
```
