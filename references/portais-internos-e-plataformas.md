# Portais internos e plataformas

**Quando usar:** desenho ou revisão de portais internos de engenharia (IDP), catálogos de serviços, blueprints GitOps, ações self-service com RBAC ou scorecards.

## Fundamentos de modelagem

1. **Entidades mínimas e vivas:** comece com 4 a 6 blueprints iniciais (`Serviço`, `Repositório`, `Ambiente`, `Time`, `Deploy`) alimentados automaticamente via Git e pipelines de CI, evitando cadastro manual que perde validade rápido.
2. **Self-service com guardrails:** toda ação oferecida no portal (criar serviço, provisionar ambiente, solicitar acesso, disparar rollback) deve validar permissões RBAC, gravar trilha de auditoria e operar de forma idempotente.
3. **Scorecards acionáveis:** meça maturidade operacional (cobertura de testes, observabilidade, postura de segurança, dono definido) conectando cada regra reprovada a uma ação corretiva clara.

## Relações do catálogo

- Vincule cada `Time` aos `Serviços` pelos quais responde em incidentes e manutenção.
- Mapeie cada `Serviço` a 1 ou mais `Repositórios` e a seus `Ambientes` (`dev`, `staging`, `prod`).
- Registre em cada `Deploy` o `Serviço`, `Ambiente`, commit SHA, autor e status final.

## Boas práticas de operação

- **Fonte única via GitOps:** sincronize metadados diretamente do repositório (como `catalog-info` ou manifestos versionados) em vez de manter formulários paralelos.
- **Visibilidade e ação por papel (RBAC):** separe consultas de leitura, operação diária e ações destrutivas, exigindo aprovação ou confirmação dupla nas operações de alto risco.
- **Dashboards voltados para decisão:** limite cada visão a indicadores que geram ação imediata (MTTR, taxa de falha de build, serviços sem dono definido e vulnerabilidades abertas).

## Esquemas mínimos prontos (GitOps via `catalog-info.yaml`)

Gere ou atualize `catalog-info.yaml` sempre que criar um novo serviço ou incluir um repositório existente no catálogo do portal. Quando `owner_team` ou `oncall_channel` não constarem no repositório nem no pedido, não invente nomes ou canais: preencha com `não informado` ou placeholder explícito (ex.: `TODO: definir-owner-team`) e sinalize a pendência na entrega.

- **Serviço:** `id`, `owner_team`, `repo_url`, `tier`, `environments`, `oncall_channel`.
- **Deploy:** `service_id`, `environment`, `commit_sha`, `actor`, `status`, `timestamp`.
- **Ação self-service:** `action_id`, `required_role`, `approval_policy`, `idempotency_key`, `audit_log_target`.
- **Regra de scorecard:** `regra` + `condição objetiva de aprovação` + `ação corretiva vinculada`.

## Checklist de validação do portal

- 100% dos serviços em produção possuem `owner_team` ativo e sincronizado via GitOps, sem cadastro paralelo manual.
- Toda ação destrutiva ou de promoção em produção exige RBAC explícito, confirmação dupla e registro imutável de auditoria.
- Cada item reprovado em scorecard aponta diretamente para um runbook ou ação corretiva executável.
