# AGENTS.md

## Escopo e fontes

Este arquivo orienta o Codex no BIA Cloud Lab — D2NS. Use o README.md
da raiz para entender o repositório e DESAFIOS/README.md para localizar
a trilha e a etapa corretas. Comunique-se em português do Brasil.

Leia o README da trilha, o README do desafio e os documentos de
arquitetura, decisões e handoff relevantes antes de propor mudanças.
Para regras especializadas, consulte as fontes versionadas abaixo.

| Escopo | Fontes a consultar |
| --- | --- |
| Aplicação BIA | README.md, docs/README.md e as regras pertinentes em .kiro/rules/ |
| Infraestrutura AWS e Elastic Beanstalk | DESAFIOS/01-aws-infrastructure/README.md ou DESAFIOS/02-elastic-beanstalk/README.md, conforme a tarefa |
| n8n | DESAFIOS/03-bia-cloud-n8n/README.md, DESAFIOS/03-bia-cloud-n8n/agents/n8n/agent.md e os ADRs da trilha |
| Deploy e resiliência em ECS | DESAFIOS/04-deploy-strategies/.agents/agents/ecs-deploy/agent.md, DESAFIOS/04-deploy-strategies/docs/iam-access-lifecycle.md e o handoff do desafio, quando disponível |
| Amazon Bedrock | DESAFIOS/05-IA-bedrock/README.md e DESAFIOS/05-IA-bedrock/agents/bedrock-danilo/agent.md |
| Tarefas no fluxo Kiro | .kiro/docs/worktree-steering.md e os documentos de função em .kiro/agents/ pertinentes à tarefa |

## Convivência com o AGY e o Kiro

Use as personas como referência para o escopo, as regras e o procedimento
da tarefa. A sessão atual determina a disponibilidade de ferramentas,
a delegação e a autorização. A presença de comandos ou ferramentas em
uma persona não autoriza sua execução.

Preserve a estrutura do AGY. Trate .agents/ da raiz como configuração
local e os artefatos de n8n-lab/ como referência histórica para a trilha
n8n. Use as fontes versionadas da trilha para as regras compartilhadas.
Se uma divergência afetar a tarefa, registre os caminhos e peça uma
decisão ao usuário antes da ação afetada.

Não edite arquivos simultaneamente com o AGY ou o Kiro. Use os handoffs
e a documentação existentes para dar continuidade ao trabalho. Ao passar
uma tarefa entre agentes, registre o escopo, os arquivos envolvidos,
as validações, o nível de evidência, as aprovações e as pendências.

## Governança AWS

Respeite as restrições da tarefa atual e as regras de segurança e
aprovação da trilha. Em auditorias somente leitura, limite-se a
inspeções autorizadas. Preserve recursos e configurações compartilhados.

Antes de qualquer operação AWS, inclusive diagnóstico via MCP, confirme
que a operação foi autorizada e aplique a verificação de identidade da
trilha. Nunca use o perfil `default` nem faça fallback automático entre
perfis AWS. Se o perfil, a conta ou a região divergirem do escopo
autorizado, interrompa a operação. Trate a região do endpoint MCP e a
região dos recursos como configurações distintas.

Na Trilha 04 — Deploy Strategies, use exclusivamente o perfil
`agy-aws-lab` e a região `us-east-2`, mediante autorização. Respeite
os perfis e as regiões específicos das demais trilhas. Para o laboratório
AI Bedrock, considere `us-east-1` conforme a documentação da trilha
e o escopo autorizado.

Se a sessão expirar, interrompa a operação e solicite que o usuário se
reautentique. Não crie access keys nem modifique políticas IAM sem
autorização explícita. Em alterações autorizadas de políticas IAM,
apresente o JSON completo e consolidado, pronto para substituição
integral.

Antes de alterar a infraestrutura, apresente os comandos exatos, os
recursos afetados, os riscos, os impactos, os custos estimados e o plano
de rollback. Aguarde a aprovação explícita e limite a execução à etapa
autorizada.

Mantenha fora do contexto e das saídas arquivos .env, credenciais, tokens,
chaves privadas e valores de segredos. Use placeholders e evidências
sanitizadas em exemplos, relatórios e documentação.

## Governança Git

Verifique o estado local com `git status -sb` antes e depois de qualquer
implementação. Preserve o trabalho existente. Não execute commits, push,
merge, reset, rebase ou mudanças de branch sem autorização.

Não ative automaticamente o fluxo `ia-main` ou os worktrees do Kiro.
Use o procedimento da Kiro quando o usuário confirmar a aplicação do
fluxo à tarefa e a branch base. Se a branch prevista estiver
indisponível, confirme a base com o usuário antes de prosseguir.

## Metodologia dos laboratórios

Respeite a sequência das aulas e dos desafios da Formação AWS. Não
antecipe etapas nem substitua procedimentos manuais por automações
sem aprovação. Preserve integralmente os desafios concluídos.

Mantenha a organização e a classificação de maturidade dos desafios.
Diferencie implementações reais, simulações, propostas arquiteturais
e referências teóricas. Registre quais verificações consistiram em
inspeção estática, simulação offline ou validação real na AWS.

Preserve os créditos ao instrutor Henrylle Maia e as atribuições aos
projetos-base documentados no repositório.
