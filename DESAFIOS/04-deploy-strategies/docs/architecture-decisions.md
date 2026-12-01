# Architecture Decision Records (ADRs) — Estratégias de Deploy & Resiliência

Este documento registra as decisões formais de arquitetura adotadas na Trilha 4 (`04-deploy-strategies`), registrando contexto, alternativas, justificativas e consequências técnicas.

---

## 📑 Índice de Decisões

- [ADR 01: Padrão Rolling Update com minimumHealthyPercent=100 e maximumPercent=200](#adr-01-padrão-rolling-update-com-minimumhealthypercent100-e-maximumpercent200)
- [ADR 02: Ativação de ECS Deployment Circuit Breaker com Rollback Automático](#adr-02-ativação-de-ecs-deployment-circuit-breaker-com-rollback-automático)
- [ADR 03: Desacoplamento Blue/Green Nativo do Amazon ECS com Listener Único HTTPS:443 e Portas Dinâmicas](#adr-03-desacoplamento-bluegreen-nativo-do-amazon-ecs-com-listener-único-https443-e-portas-dinâmicas)
- [ADR 04: Resolução de Segredos via AWS SSM Parameter Store em Task Definitions](#adr-04-resolução-de-segredos-via-aws-ssm-parameter-store-em-task-definitions)
- [ADR 05: Adoção da Rota `/api/versao` para Health Checks da Aplicação](#adr-05-adoção-da-rota-apiversao-para-health-checks-da-aplicação)
- [ADR 06: Governança Human-in-the-Loop e Hard Guardrails em Deploys Assistidos por IA](#adr-06-governança-human-in-the-loop-e-hard-guardrails-em-deploys-assistidos-por-ia)

---

### ADR 01: Padrão Rolling Update com minimumHealthyPercent=100 e maximumPercent=200

- **Status:** Aprovado / Implementado
- **Contexto:** A publicação de novas versões da aplicação BIA no ECS precisa manter a capacidade de atendimento inalterada durante a transição.
- **Decisão:** Configurar `minimumHealthyPercent = 100` e `maximumPercent = 200` no serviço ECS.
- **Consequências:**
  - *Positivas:* A aplicação nunca opera com capacidade inferior à desejada; as novas tarefas são iniciadas e validadas antes do encerramento das antigas.
  - *Negativas:* Requer capacidade excedente de vCPU e memória temporária no cluster durante o deployment.

---

### ADR 02: Ativação de ECS Deployment Circuit Breaker com Rollback Automático

- **Status:** Aprovado / Homologado na Nuvem Real (Fase 2)
- **Contexto:** Releases defeituosos podem falhar consecutivamente na inicialização, causando degradação ou estado indefinido caso o operador humano não intervenha a tempo.
- **Decisão:** Ativar `deploymentCircuitBreaker: { enable: true, rollback: true }` no serviço ECS.
- **Consequências:**
  - *Positivas:* O próprio control plane do ECS detecta falhas sistemáticas de contêiner e reverte autonomamente para a versão estável anterior sem intervenção humana. Na homologação empírica (Fase 2), o limiar de 3 falhas consecutivas da Revisão `:16` foi capturado com precisão matemática, acionando o auto-rollback transparente para a Revisão `:15` com zero downtime observado durante o monitoramento.
  - *Negativas:* O tempo de reação é atrelado ao threshold de falhas consecutivas ($\min(200, \max(3, \lceil \text{desiredCount} \times 0.5 \rceil))$), exigindo que a tarefa v1 permaneça íntegra durante a tentativa de subida da v2.

---

### ADR 03: Desacoplamento Blue/Green Nativo do Amazon ECS com Listener Único HTTPS:443 e Portas Dinâmicas

- **Status:** Aprovado / Homologado na Nuvem (Blue/Green Nativo ECS)
- **Contexto:** Grandes atualizações precisam de validação isolada antes do tráfego de produção, evitando a complexidade adicional do AWS CodeDeploy (`appspec.yaml`) e conflitos de porta fixa em instâncias EC2 compartilhadas.
- **Decisão:** Adotar o **Blue/Green Deployment Nativo do Amazon ECS** (`deploymentController: ECS`, `strategy: BLUE_GREEN`, `bakeTimeInMinutes: 3`) em `service-bia-cloud-alb`, utilizando rede `bridge` com portas dinâmicas (`hostPort: 0`), Target Groups `tg-bia-cloud-a` e `tg-bia-cloud-b` (`HTTP:80`, `TargetType: instance`, health check `/api/versao`), listener único `HTTPS:443` (regra Default para produção e regra por Host Header para teste) e a role `role-bia-cloud-blue-green` (`ecs.amazonaws.com`). As abordagens manual via ALB e CodeDeploy permanecem documentadas como referências teóricas.
- **Consequências:**
  - *Positivas:* Elimina dependência do AWS CodeDeploy; permite múltiplas tasks por instância EC2 sem conflito de porta; mantém janela de `3` minutos (`bakeTimeInMinutes`) para rollback antes do cleanup das tasks anteriores.
  - *Negativas:* Exige capacidade computacional temporária duplicada ($2 \times \text{desiredCount}$) durante o rollout/bake time e liberação de portas efêmeras (`0-65535/tcp`) do SG do ALB para o SG do cluster EC2.

---

### ADR 04: Resolução de Segredos via AWS SSM Parameter Store em Task Definitions

- **Status:** Aprovado / Implementado em Templates
- **Contexto:** A task definition histórica da aplicação continha a senha do PostgreSQL em texto claro (`DB_PWD`).
- **Decisão:** Substituir senhas no bloco `environment` por referências seguras via `secrets` apontando para o AWS Systems Manager Parameter Store (`valueFrom: arn:aws:ssm:...`).
- **Consequências:**
  - *Positivas:* Elimina credenciais em texto claro de manifestos e repositórios; facilita rotação de senhas sem alterar o arquivo de release.
  - *Negativas:* Requer permissão `ssm:GetParameters` na `ecsTaskExecutionRole`.

---

### ADR 05: Adoção da Rota `/api/versao` para Health Checks da Aplicação

- **Status:** Aprovado / Corrigido
- **Contexto:** A documentação anterior utilizava o endpoint fictício `/health`, enquanto a aplicação Express expõe a rota oficial `/api/versao` para status da API e `/` para a interface web.
- **Decisão:** Ajustar formalmente os health checks nos Target Groups e Task Definitions para a rota real `/api/versao`.
- **Consequências:**
  - *Positivas:* Alinhamento exato entre a infraestrutura de balanceamento e o código-fonte da aplicação BIA.
  - *Negativas:* Nenhuma.

---

### ADR 06: Governança Human-in-the-Loop e Hard Guardrails em Deploys Assistidos por IA

- **Status:** Proposto / Conceitual
- **Contexto:** O uso de Foundation Models (Amazon Bedrock) para validar telemetria introduz riscos de alucinação e decisões equivocadas de release.
- **Decisão:** A IA atuará exclusivamente em modo consultivo (read-only); qualquer violação de regras determinísticas básicas (erros 5XX > 0 ou hosts não saudáveis) aborta a release sem consultar a IA; o cutover final requer aprovação humana obrigatória.
- **Consequências:**
  - *Positivas:* Máxima segurança e auditabilidade; a IA agrega análise qualitativa sem assumir risco autônomo sobre a infraestrutura de produção.
  - *Negativas:* Não atinge automação 100% autônoma (zero-touch), mantendo o operador na cadeia de aprovação.
