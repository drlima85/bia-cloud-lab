# Documento de Transição Técnica (HANDOFF) — Desafio 03

> **Projeto:** BIA Cloud Lab — D2NS<br>
> **Trilha:** `04-deploy-strategies` | **Desafio:** `03-blue-green`<br>
> **Estado Atual:** Homologado na AWS | Computação em Standby (`desiredCount=0`, ASG `0/0/0`, RDS `stopped`, ALB excluído)<br>
> **Nota de Sanitização:** Contas AWS (`123456789012`), endpoints e ARNs estão sanitizados para publicação segura.

---

## 🎯 1. Resumo Executivo da Arquitetura Validada

O Desafio 03 validou na AWS o **Blue/Green Deployment Nativo do Amazon ECS** (sem CodeDeploy):
* **Serviço:** `service-bia-cloud-alb` no cluster `cluster-bia-app` (`EC2`, `strategy: BLUE_GREEN`, `bakeTimeInMinutes: 3`, `minimumHealthyPercent: 100`, `maximumPercent: 200`).
* **Task Definitions e Imagens:** `task-def-bia-cloud-alb:9` (`elasticache-v2` — botão verde) e `:10` (`2f3b6ab` — botão roxo), em rede `bridge` com **portas dinâmicas (`hostPort: 0`)**.
* **Roteamento:** Target Groups `tg-bia-cloud-a` e `tg-bia-cloud-b` (`HTTP:80`, tipo `instance`, health check `/api/versao`), orquestrados por `role-bia-cloud-blue-green` sob listener único `HTTPS:443` (regra Default para produção e Host Header para teste).

---

## 🔬 2. Síntese de Evidências vs. Lacunas

* **Comprovado via AWS CLI:** 2 ciclos Blue/Green completos (`:9 -> :10` em `2026-11-30 21:10–21:16 UTC` e `:10 -> :9` em `21:19–21:25 UTC`), alternância real `tg-bia-cloud-b` $\to$ `tg-bia-cloud-a` $\to$ `tg-bia-cloud-b`, parada/drenagem automática das tasks anteriores após janela coerente com `bakeTimeInMinutes: 3` e falha inicial documentada por ASG zerado.
* **Não Comprovado / Lacunas:** Regras detalhadas do listener `HTTPS:443` (ALB `bia-cloud-alb` excluído após o lab), `deregistration_delay` dos TGs, fases individuais `TEST_TRAFFIC_SHIFT`/`PRODUCTION_TRAFFIC_SHIFT` (`AccessDenied` em `ecs:ListServiceDeployments`), Route 53/ACM (`AccessDenied`) e **Zero Downtime** (sem telemetria HTTP contínua gravada).

---

## 💰 3. Estado Atual e Recursos a Preservar para o Desafio 04

| Recurso AWS | Estado Atual | Preservação para Próximos Desafios |
|---|---|---|
| **VPC (`172.31.0.0/16`), Subnets, SGs (`bia-alb`, `bia-cluster`, `bia-app`, `rds-sg`, `bia-alb-ia`, `bia-task-ia`)** | Ativos (`$0,00/h`) | **Preservar integralmente** como base de rede e portas dinâmicas. |
| **Cluster `cluster-bia-app`, Capacity Provider, ASG, Launch Template (`t3.small`)** | Standby (`0/0/0`, `$0,00/h`) | **Preservar** estrutura sem instâncias ativas até reativação. |
| **Serviço `service-bia-cloud-alb` e Task Defs (`task-def-bia-cloud-alb:9`, `:10`; `task-def-bia-cloud-app:15`)** | `desiredCount=0` (`$0,00/h`) | **Preservar** revisões `:9`, `:10` e `:15` (Desafio 02 intacto). |
| **Target Groups (`tg-bia-cloud-a`, `tg-bia-cloud-b`)** | Órfãos (`LoadBalancerArns: []`) | **Preservar** e reassociar ao recriar o ALB para o Desafio 04. |
| **Application Load Balancer (`bia-cloud-alb`)** | **Excluído** (`$0,00/h`) | **Ação obrigatória antes do Desafio 04:** Recriar ALB, listener `HTTPS:443` (Default + Host Header), certificado ACM e atualizar ARNs das regras no `service-bia-cloud-alb`. |
| **Amazon ECR (`bia-cloud-lab`)** | Ativo (`~$0,10/GB-mês`) | **Preservar** imagens `elasticache-v2`, `2f3b6ab`, `rolling-purple-v1`. |
| **Amazon RDS (`bia-cloud`)** | `stopped` (`DeletionProtection: true`) | **Preservar** parado; atenção ao **auto-restart AWS em `2026-12-08T02:11:27Z`**. |
| **CloudWatch Log Groups (`/ecs/task-def-bia-cloud-alb`, `/ecs/task-def-bia-cloud-app`)** | Retenção 7 dias / padrão | **Preservar** (insumo essencial para análise de telemetria no Desafio 04). |
| **IAM Roles (`role-bia-cloud-blue-green`, `ecsTaskExecutionRole`, `ecsInstanceRole`)** | Ativas (`$0,00`) | **Preservar**; manter `AGY-AWS-LAB` sem políticas de mutação em repouso. |

---

## ➡️ 4. Ponte para o Desafio 04 (`04-blue-green-ai`)

Para executar o [Desafio 04 — Blue/Green Assistido por IA](../../04-blue-green-ai/README.md) sobre a base deste laboratório:
1. Recriar o ALB `bia-cloud-alb` e suas regras no listener `HTTPS:443`, vinculando `tg-bia-cloud-a` e `tg-bia-cloud-b`.
2. Atualizar `service-bia-cloud-alb` com os novos ARNs de `productionListenerRule` e `testListenerRule`.
3. Migrar `DB_PWD` das Task Definitions para `secrets` via SSM Parameter Store antes de novas revisões.
4. Garantir coleta contínua de métricas ALB/Target Group e logs `/ecs/task-def-bia-cloud-alb` durante a janela de `bakeTimeInMinutes` para alimentar os Hard Guardrails e a camada consultiva no Amazon Bedrock.
