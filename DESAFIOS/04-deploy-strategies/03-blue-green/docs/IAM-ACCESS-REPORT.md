# Relatório de Conformidade e Acesso IAM — Desafio 03

> **Projeto:** BIA Cloud Lab — D2NS<br>
> **Trilha:** `04-deploy-strategies` | **Desafio:** `03-blue-green`<br>
> **Identidade Auditada:** `AGY-AWS-LAB` (`arn:aws:iam::123456789012:user/AGY-AWS-LAB`)<br>
> **Perfil CLI:** `agy-aws-lab` | **Região:** `us-east-2`<br>
> **Nota de Sanitização:** ID de conta sanitizado para `123456789012`.

---

## 🎯 1. Modelo de Governança Aplicado

A auditoria do Desafio 03 seguiu integralmente o modelo de menor privilégio documentado em [iam-access-lifecycle.md](../../docs/iam-access-lifecycle.md):
- **Autenticação Efêmera:** Sessão temporária STS via `aws login --profile agy-aws-lab` com MFA, sem Access Keys estáticas e sem fallback para outros perfis (`default`, `formacaoaws`, `bedrock-lab`, `n8n-lab`).
- **Segregação na Execução:** A implementação original na AWS foi executada manualmente via Console AWS (`registeredBy`/`createdBy: root`), enquanto a coleta de evidências e validação ocorreu exclusivamente em modo **read-only** por `AGY-AWS-LAB`.

---

## 🔍 2. Matriz de Permissões Observadas na Auditoria Read-Only (`01/12/2026`)

| Serviço | Ações Confirmadas (Sucesso) | Ações Bloqueadas (`AccessDenied`) | Impacto na Auditoria |
|---|---|---|---|
| **STS** | `sts:GetCallerIdentity` | — | Confirmação de identidade e conta. |
| **ECS** | `ecs:ListClusters`, `ecs:DescribeClusters`, `ecs:ListServices`, `ecs:DescribeServices`, `ecs:ListTaskDefinitions`, `ecs:DescribeTaskDefinition`, `ecs:DescribeCapacityProviders`, `ecs:ListContainerInstances`, `ecs:ListTasks` | `ecs:ListTaskDefinitionFamilies`, `ecs:ListServiceDeployments`, `ecs:DescribeServiceRevisions` | Eventos do serviço confirmados; histórico granular do objeto `ServiceDeployment` não acessível por CLI. |
| **ECR** | `ecr:DescribeRepositories`, `ecr:DescribeImages` | — | Tags (`elasticache-v2`, `2f3b6ab`), digests e `lastRecordedPullTime` confirmados. |
| **EC2 / ASG** | `ec2:DescribeVpcs`, `ec2:DescribeSubnets`, `ec2:DescribeSecurityGroups`, `ec2:DescribeRouteTables`, `ec2:DescribeInstances`, `ec2:DescribeLaunchTemplates`, `ec2:DescribeLaunchTemplateVersions`, `autoscaling:DescribeAutoScalingGroups`, `autoscaling:DescribeScalingActivities` | — | CIDR `172.31.0.0/16`, SGs, portas dinâmicas e timeline de scale-up/down confirmados. |
| **ELBv2** | `elbv2:DescribeLoadBalancers`, `elbv2:DescribeListeners`, `elbv2:DescribeTargetGroups`, `elbv2:DescribeTargetHealth` | `elbv2:DescribeTargetGroupAttributes` | ALB confirmado como excluído; TGs confirmados; `deregistration_delay` não legível via CLI. |
| **RDS / Cache** | `rds:DescribeDBInstances`, `elasticache:DescribeCacheClusters`, `elasticache:DescribeReplicationGroups` | `elasticache:DescribeServerlessCaches` | RDS `stopped` e ausência de clusters ElastiCache tradicionais confirmados. |
| **CloudWatch** | `logs:DescribeLogGroups`, `logs:DescribeLogStreams`, `cloudwatch:DescribeAlarms` | `logs:GetLogEvents` | Timestamps dos streams confirmados; conteúdo dos logs protegido. |
| **IAM** | `iam:GetRole` (`role-bia-cloud-blue-green`, `ecsTaskExecutionRole`, `ecsInstanceRole`) | `iam:ListAttachedRolePolicies`, `iam:ListRolePolicies` | Trust policies confirmadas; políticas anexadas protegidas. |
| **Route 53 / ACM / SSM / CloudTrail / CodeDeploy** | — | `route53:ListHostedZones`, `acm:ListCertificates`, `acm:DescribeCertificate`, `ssm:DescribeParameters`, `cloudtrail:LookupEvents`, `codedeploy:ListApplications` | DNS, certificado ACM, parâmetros SSM e trilha CloudTrail não auditáveis pelo perfil atual. |

---

## 🔐 3. Role de Infraestrutura Blue/Green Nativo (`role-bia-cloud-blue-green`)

* **Trust Policy comprovada (`iam:GetRole`):** Principal `ecs.amazonaws.com` com ação `sts:AssumeRole`.
* **Evidência Arquitetural:** Confirma que a alternância dos Target Groups e regras de listener é orquestrada diretamente pelo **Amazon ECS** (e não pelo `codedeploy.amazonaws.com`).
* **Último uso observado:** `2026-12-01T02:04:05Z` em `us-east-2`.

---

## 🛡️ 4. Recomendações de Segurança Pendentes

1. **Migrar `DB_PWD` para SSM Parameter Store:** As revisões `:9` e `:10` de `task-def-bia-cloud-alb` ainda contêm `DB_PWD` em `environment` em texto claro; adotar `secrets` via `ecsTaskExecutionRole` nas próximas revisões.
2. **Manter `AGY-AWS-LAB` em menor privilégio:** Conceder permissões temporárias apenas durante janelas de teste e revogar políticas operacionais ao concluir o laboratório.
