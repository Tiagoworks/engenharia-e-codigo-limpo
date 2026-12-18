# Planejamento, TDD e execução

**Quando usar:** features multi-etapa, migrações críticas, criação/reparo de testes unitários (TDD), testes de integração ou E2E anti-flake em Playwright.

## Os três portões binários de TDD

Cada comportamento crítico ou correção de bug só avança de fase quando o portão anterior fecha:

1. **Red:** escreva o teste que reproduz o requisito ou bug e execute a suíte. O portão fecha somente quando o teste falha pelo motivo esperado (comportamento ausente ou asserção quebrada), nunca por erro de sintaxe, import ou ambiente.
2. **Green:** escreva o código mínimo para satisfazer o contrato e rode novamente os testes. O portão fecha somente quando o teste novo passa sem quebrar testes existentes.
3. **Refactor:** simplifique duplicações e nomes mantendo o comportamento intacto. O portão fecha somente após nova execução limpa de testes, typecheck e lint.

## Execução em lotes revisáveis

- **Plano com até 3 etapas:** execute em sequência direta com validação ao final de cada etapa.
- **Plano com `> 3 etapas`:** agrupe em lotes revisáveis de 2 a 3 etapas independentes. Ao concluir cada lote, rode a suíte afetada, revise o diff acumulado e confirme o estado limpo antes de abrir o lote seguinte.

## Pirâmide pragmática de testes

- **Unitários:** cubra regras de negócio puras, transformações de dados, validações e casos de borda sem depender de rede ou banco.
- **Integração e contrato:** valide fronteiras críticas contra banco de dados, filas ou contratos reais de API para detectar incompatibilidades de schema, query e serialização.
- **E2E (ex.: Playwright):** reserve exclusivamente para os fluxos críticos de negócio ponta a ponta (como login, checkout ou criação do recurso principal), sem invadir a camada de QA visual de `criar-sites-e-web-apps`.

## E2E anti-flake (Playwright)

- **Locators semânticos:** priorize `getByRole`, `getByLabel` e `getByTestId` (use `exact: true` antes de recorrer a `first()` ou `nth()`), evitando seletores CSS estruturais ou XPath frágeis.
- **Web-first assertions:** use asserções com auto-wait (`await expect(locator).toBeVisible()`); proíba `page.waitForTimeout()` com tempo fixo.
- **Isolamento e sincronização de rede:** isole estado e autenticação por teste (`storageState` limpo ou massa de dados dedicada) e crie a promessa `page.waitForResponse(...)` **antes** de disparar o clique ou submit.
- **Diagnóstico e regra anti-workaround:** habilite `trace: 'on-first-retry'` no CI para inspecionar falhas reais; corrija a causa raiz na aplicação em vez de mascarar instabilidade com retries cegos ou esperas arbitrárias.

## Fronteira de migrações de banco de dados

Para migrações SQL zero-downtime (*expand-contract*, `lock_timeout`, `CREATE INDEX CONCURRENTLY`, RLS e pooling), delegue para `construir-backend-e-apis`; mantenha aqui apenas planos de migração de código, contratos internos e suítes TDD/E2E.

## Estrutura de cada etapa

- **Objetivo único:** concentre 1 comportamento ou módulo coeso por etapa.
- **Teste de verificação:** defina entrada, ação e asserção exata antes ou junto do código de produção.
- **Isolamento de efeitos colaterais:** simule rede, relógio e APIs externas em testes unitários para execução rápida e determinística.
- **Verificação real obrigatória:** nunca declare concluído sem rodar os comandos de validação pertinentes ou registrar explicitamente a ausência de runtime.

## Teto de causa raiz

Toda falha na validação exige correção da causa raiz, nunca contorno cosmético. Se 2 a 3 tentativas diretas sobre a mesma falha não resolverem o problema, pare imediatamente de iterar no mesmo caminho e escale com diagnóstico objetivo contendo:

1. O sintoma exato e o comando que falhou.
2. As hipóteses já testadas e descartadas com evidência de saída.
3. As opções concretas para destravar (mudança de abordagem, ajuste de escopo ou dependência externa).
