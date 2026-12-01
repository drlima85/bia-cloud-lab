# Diário de Execução Operacional — Desafio 03

> **Projeto:** BIA Cloud Lab — D2NS<br>
> **Trilha:** `04-deploy-strategies` | **Desafio:** `03-blue-green`<br>
> **Estratégia:** Blue/Green Deployment Nativo do Amazon ECS (`strategy: BLUE_GREEN`)<br>
> **Região:** `us-east-2` | **Auditoria CLI:** `--profile agy-aws-lab` (`01/12/2026 UTC`)<br>
> **Nota de Sanitização:** IDs de conta (`123456789012`) e ARNs foram sanitizados; horários em UTC refletem eventos oficiais do ECS, Auto Scaling, ECR e CloudWatch Logs.

---

## 📋 1. Escopo e Fontes das Evidências

Este log consolida a linha do tempo forense da execução prática realizada via **Console AWS** nos dias **30/11/2026** e **01/12/2026** (UTC), reconstruída a partir de:
1. Eventos oficiais de `ecs:DescribeServices` (`service-bia-cloud-alb`).
2. Histórico de escalonamento de `autoscaling:DescribeScalingActivities`.
3. Carimbos de `lastRecordedPullTime` em `ecr:DescribeImages` (`bia-cloud-lab`).
4. Timestamps de criação e último evento de streams em `/ecs/task-def-bia-cloud-alb`.
5. Metadados de registro das revisões `:9` e `:10` de `task-def-bia-cloud-alb`.

> [!IMPORTANT]
> **Transparência sobre Lacunas:** As chamadas `ecs:ListServiceDeployments`, `ecs:DescribeServiceRevisions` e `cloudtrail:LookupEvents` retornaram `AccessDeniedException` para `AGY-AWS-LAB`, e o ALB `bia-cloud-alb` já havia sido excluído na data da auditoria. Portanto, os instantes exatos de transição interna (`TEST_TRAFFIC_SHIFT` e `PRODUCTION_TRAFFIC_SHIFT`) são **inferidos** pelo intervalo entre o registro no Target Group e a parada/drenagem das tasks anteriores, coerente com `bakeTimeInMinutes: 3`.

---

## ⏱️ 2. Linha do Tempo dos Marcos Executados

### Marco 0: Registro das Task Definitions (`2026-11-30 01:15–01:22 UTC`)
* `01:15:31Z`: Registrada `task-def-bia-cloud-alb:8` (`bridge`, `hostPort: 0`, imagem `elasticache-v2`).
* `01:19:26Z`: Registrada **`task-def-bia-cloud-alb:9`** (imagem `elasticache-v2`, `sha256:65cecfbd...`, botão **verde** conforme validação visual relatada).
* `01:22:58Z`: Registrada **`task-def-bia-cloud-alb:10`** (imagem `2f3b6ab`, `sha256:530470a6...`, botão **roxo** conforme validação visual relatada).
* *Observação de Log:* Streams anteriores em `/ecs/task-def-bia-cloud-alb` (`01:51:49Z`–`13:10:25Z`) correspondem a testes preliminares em serviços/revisões anteriores à criação do serviço atual.

### Marco 1: Criação do Serviço Blue/Green e Falha Inicial (`2026-11-30 13:34–13:35 UTC`)
* `13:34:03Z`: Serviço **`service-bia-cloud-alb`** criado manualmente (`createdBy: root`) com `deploymentController: ECS`, `strategy: BLUE_GREEN`, `bakeTimeInMinutes: 3`, `minimumHealthyPercent: 100`, `maximumPercent: 200` e `role-bia-cloud-blue-green`.
* `13:34:21Z`: **Falha de posicionamento:**
  ```text
  (service service-bia-cloud-alb) was unable to place a task because no container instance met all of its requirements. The reason for failure is No Container Instances were found in your cluster.
  ```
* `13:35:01Z`: Deployment inicial `ecs-svc/3553412541261984440` marcado como `deployment failed: tasks failed to start`.

### Marco 2: Correção de Capacidade EC2 e Subida da Baseline `:9` (`2026-11-30 13:43–13:49 UTC`)
* `13:43:04Z`: Auto Scaling Group escalado de `0` para `min=2, max=2, desired=2`; duas instâncias `t3.small` iniciadas às `13:43:15Z`–`13:43:22Z` (`us-east-2a` e `us-east-2b`).
* `13:44:05Z`: Deployment `ecs-svc/7527837256013274436` iniciou **2 tasks** (`cd3ba9ba...` e `194b241f...`).
* `13:44:06Z`: ECR registrou pull da tag **`elasticache-v2`** (confirmando **Revisão `:9`**).
* `13:44:46Z`: ECS registrou 2 targets em **`tg-bia-cloud-b`**.
* `13:49:13Z`: Deployment `ecs-svc/7527837256013274436` concluído (`deployment completed` / `steady state`).

### Marco 3: Primeiro Blue/Green Deployment — `:9` (`tg-bia-cloud-b`) $\to$ `:10` (`tg-bia-cloud-a`) (`2026-11-30 21:10–21:16 UTC`)
* `21:10:38Z`: Deployment `ecs-svc/4229785390864996609` iniciou **2 tasks** (`e3d69287...` e `7ec4db94...`).
* `21:10:39Z`: ECR registrou pull da tag **`2f3b6ab`** (confirmando **Revisão `:10`**).
* `21:11:03Z`–`21:11:06Z`: Streams de log das novas tasks iniciados em `/ecs/task-def-bia-cloud-alb`.
* `21:11:09Z`: ECS registrou target alternativo em **`tg-bia-cloud-a`**.
* `21:11:09Z` $\to$ `21:15:36Z` *(~4 min 27 s)*: Janela de health checks no Target Group `tg-bia-cloud-a`, exposição de teste via regra de Host Header no listener `HTTPS:443`, cutover para produção e **Bake Time de 3 minutos**. *(Observado no navegador pelo operador: botão roxo da revisão `:10`).*
* `21:15:36Z`: **Cleanup:** ECS parou as 2 tasks da revisão `:9` (`cd3ba9ba...`, `194b241f...`).
* `21:15:45Z`: ECS desregistrou 2 targets de **`tg-bia-cloud-b`** e iniciou connection draining no taskSet `ecs-svc/7527837256013274436`.
* `21:16:21Z`–`21:16:26Z`: Últimos eventos de log das tasks `:9`.
* `21:16:38Z`: Deployment `ecs-svc/4229785390864996609` concluído (`steady state`).

### Marco 4: Segundo Blue/Green Deployment — `:10` (`tg-bia-cloud-a`) $\to$ `:9` (`tg-bia-cloud-b`) (`2026-11-30 21:19–21:25 UTC`)
* `21:19:44Z`: Criado deployment `ecs-svc/4730489182629872416` (permanece como `PRIMARY` do serviço, apontando para **`task-def-bia-cloud-alb:9`**).
* `21:20:02Z`: Iniciadas **2 tasks** (`437b7b65...` e `0ba3eb69...`) na revisão `:9`.
* `21:20:13Z`: ECS registrou 2 targets em **`tg-bia-cloud-b`** (alternância inversa confirmada: `tg-bia-cloud-a` $\to$ `tg-bia-cloud-b`).
* `21:20:13Z` $\to$ `21:24:08Z` *(~3 min 55 s)*: Janela de health checks, validação, cutover e **Bake Time de 3 minutos**.
* `21:24:08Z`: **Cleanup:** ECS parou as 2 tasks da revisão `:10` (`e3d69287...`, `7ec4db94...`).
* `21:24:18Z`: ECS desregistrou 2 targets de **`tg-bia-cloud-a`** e iniciou connection draining no taskSet `ecs-svc/4229785390864996609`.
* `21:24:57Z`: Últimos eventos de log das tasks `:10`.
* `21:25:11Z`: Deployment `ecs-svc/4730489182629872416` concluído (`steady state`).

### Marco 5: Encerramento, Standby e Desprovisionamento do ALB (`2026-12-01 02:01–02:05 UTC+`)
* `02:01:26Z`: ASG atualizado para `min=0, max=0, desired=0`.
* `02:01:46Z`: Evento esperado durante scale-down: `No Container Instances were found in your cluster`.
* `02:02:23Z`–`02:02:33Z`: Serviço `service-bia-cloud-alb` parou as 2 tasks (`437b7b65...`, `0ba3eb69...`), desregistrou 2 targets de `tg-bia-cloud-b`, drenou conexões e atingiu `steady state` com `desiredCount: 0`.
* `02:05:12Z`–`02:05:27Z`: Término completo das 2 instâncias EC2 no ASG.
* Posteriormente à parada das tasks, o ALB `bia-cloud-alb` foi excluído da conta para economia de custos (`LoadBalancerNotFound` na auditoria de `01/12/2026`).

---

## 🛠️ 3. Incidentes e Ajustes Documentados

| Incidente / Ajuste | Causa Raiz | Solução Aplicada |
|---|---|---|
| **Falha no deployment inicial (`No Container Instances were found`)** | ASG estava com `DesiredCapacity = 0` ao criar o serviço Blue/Green. | Elevação do ASG para `2` instâncias `t3.small` em `us-east-2a` e `us-east-2b`. |
| **Adaptação de `awsvpc` (`:1`–`:5`) para `bridge` (`:6`–`:10`)** | Necessidade de executar múltiplas réplicas e alternar Blue/Green em instâncias EC2 usando portas dinâmicas sem conflito na porta `8080`. | Uso de `networkMode: bridge` + `hostPort: 0` na Task Definition, TGs tipo `instance` (`HTTP:80`) e regra `0-65535/tcp` no SG `bia-cluster` vinda de `bia-alb`. |
| **Lacuna de telemetria HTTP contínua** | Não foi executado monitor HTTP contínuo com logs persistidos durante os deploys de 30/11. | **Restrição documental:** Não reivindicar zero downtime para o Desafio 03 sem medição empírica arquivada. |
