# Checklist Pré-Deploy e Reativação — Desafio 03 (Blue/Green Nativo ECS)

> **Projeto:** BIA Cloud Lab — D2NS<br>
> **Trilha:** `04-deploy-strategies` | **Desafio:** `03-blue-green`<br>
> **Nota de Sanitização:** Identificadores sensíveis utilizam valores didáticos (`123456789012`) e placeholders `${...}`.

---

## 📋 1. Checklist Pré-Reativação e Pré-Deploy

Como o ALB `bia-cloud-alb` foi excluído após o encerramento do laboratório em `01/12/2026`, a reativação do ambiente exige os seguintes passos antes de disparar novos deploys Blue/Green:

- [ ] **1. Sessão AWS CLI Ativa:** Autenticar via `aws login --profile agy-aws-lab` e validar `aws sts get-caller-identity --profile agy-aws-lab --region us-east-2`.
- [ ] **2. Recriar o Application Load Balancer (`bia-cloud-alb`):**
  - VPC `172.31.0.0/16`, subnets públicas (`us-east-2a` e `us-east-2b`), Security Group `bia-alb`.
  - Criar listener único **`HTTPS:443`** associado ao certificado ACM.
  - Configurar regra **Default** encaminhando para o Target Group ativo (`tg-bia-cloud-a` ou `tg-bia-cloud-b`) e regra por **Host Header** (ex.: `teste.<seu-dominio>`) para o Target Group alternativo.
  - Confirmar registro DNS no Route 53 apontando para o novo ALB.
- [ ] **3. Atualizar `advancedConfiguration` do Serviço ECS:** Vincular os novos ARNs de `productionListenerRule` e `testListenerRule` em `service-bia-cloud-alb` mantendo `role-bia-cloud-blue-green`.
- [ ] **4. Capacidade EC2 para Duplicação 2x:** Elevar o ASG de `0` para **`min=2, max=2, desired=2`** (`t3.small`).
  - *Motivo:* Durante o Blue/Green com `desiredCount = 2` (512 MB/task) e `minimumHealthyPercent = 100` / `maximumPercent = 200`, coexistem até **4 tasks** (2 Blue + 2 Green), exigindo 2 instâncias `t3.small` distribuídas em 2 AZs.
- [ ] **5. Verificar Security Groups e Portas Dinâmicas:** Confirmar que `bia-cluster` libera `0-65535/tcp` originado de `bia-alb` e que `tg-bia-cloud-a` e `tg-bia-cloud-b` estão configurados em `HTTP:80`, `TargetType: instance`, health check `/api/versao` (`200`).
- [ ] **6. Escopo do Banco RDS (`bia-cloud`):** Manter `stopped` para testes apenas de `/` e `/api/versao`, ou iniciar previamente para testes completos com `/api/tarefas`.
- [ ] **7. Hardening de Segredos:** Ao criar novas revisões da Task Definition, utilizar o modelo sanitizado [`task-def-alb.example.json`](../templates/abordagem-c-ecs-nativo/task-def-alb.example.json) com `secrets` via SSM (`/bia/db_password`), substituindo o uso legado de `DB_PWD` em `environment`.

---

## ⏱️ 2. Parâmetros Críticos do Blue/Green Nativo ECS

| Parâmetro | Valor Adotado no Lab | Efeito Operacional |
|---|---|---|
| **`deploymentController.type`** | `ECS` | Orquestração nativa pelo plano de controle do ECS (sem CodeDeploy). |
| **`deploymentConfiguration.strategy`** | `BLUE_GREEN` | Habilita alternância automática entre `targetGroupArn` e `alternateTargetGroupArn`. |
| **`bakeTimeInMinutes`** | `3` | Mantém o ambiente anterior disponível por 3 minutos pós-cutover antes de encerrar as tasks antigas, permitindo rollback rápido (`stop-service-deployment --stop-type ROLLBACK`). |
| **`minimumHealthyPercent` / `maximumPercent`** | `100%` / `200%` | Garante provisionamento completo das tasks Green antes da drenagem das tasks Blue. |
| **`networkMode` / `hostPort`** | `bridge` / `0` | Portas dinâmicas no host EC2 registradas nos TGs tipo `instance`. |

---

## 🛑 3. Troubleshooting Rápido

| Sintoma | Causa Provável | Correção |
|---|---|---|
| `No Container Instances were found in your cluster` | ASG em `DesiredCapacity = 0`. | Escalar ASG para `2` instâncias `t3.small` e aguardar registro no cluster. |
| Tasks Green não ficam `healthy` no TG | SG `bia-cluster` bloqueando portas efêmeras ou rota `/api/versao` inacessível. | Validar regra `0-65535/tcp` de `bia-alb` em `bia-cluster` e health check `/api/versao` (`200`). |
| `LoadBalancerNotFound` ao atualizar serviço | ALB `bia-cloud-alb` excluído anteriormente. | Recriar ALB, listener `HTTPS:443` (Default + Host Header) e atualizar `advancedConfiguration` do serviço. |
| Dúvida sobre disponibilidade durante cutover | Ausência de sonda contínua durante o deploy. | Executar `../../scripts/check-availability.sh` contra o endpoint de produção durante toda a janela de rollout e bake time. |
