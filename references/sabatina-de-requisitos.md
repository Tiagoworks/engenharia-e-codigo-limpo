# Sabatina de requisitos

**Quando usar:** escopo aberto, premissas implícitas, decisões de arquitetura com trade-offs ou fechamento de especificação técnica antes de codar.

## Protocolo de questionamento

Use esta condução antes de desenhar ou implementar quando a proposta ainda estiver aberta ou com premissas implícitas:

1. **Uma pergunta ou ramificação por turno:** faça 1 pergunta curta e de alto impacto por turno (ou 1 ramificação coesa). Nunca despeje listas longas de perguntas desconexas de uma vez.
2. **Opções concretas com recomendação padrão:** em toda decisão ambígua, apresente 2 a 3 opções concretas e indique 1 recomendação padrão com motivo técnico objetivo.
3. **Verifique no código antes de perguntar:** se a resposta já existir no repositório, na configuração ou na documentação, descubra sozinho em vez de transferir a checagem ao usuário.

## Regra binária de encerramento

Encerre a sabatina imediatamente quando todas as condições abaixo forem verdadeiras:

- Nenhum eixo aplicável restante altera arquitetura, contrato público, modelo de dados ou critério de pronto.
- Não há `>= 2` interpretações conflitantes sobre o comportamento esperado.
- O próximo passo de implementação pode começar sem suposições ocultas.

## Contrato de escopo obrigatório

Ao fechar a sabatina, entregue um resumo curto com exatamente estes 4 campos antes de propor plano ou editar código:

- **Escopo confirmado:** o que entra na entrega e qual comportamento será construído.
- **Fora de escopo:** o que fica explicitamente excluído desta entrega.
- **Decisões e restrições:** escolhas técnicas fechadas, compatibilidade, segurança e limites operacionais.
- **Critério de pronto verificável:** comando, teste ou evidência objetiva que comprova a conclusão.

## Eixos obrigatórios de verificação

Avalie apenas os eixos pertinentes ao risco da tarefa:

1. **Fluxo de erro e recuperação:** o que acontece quando uma API externa falha no meio, dá timeout ou o usuário cancela a operação?
2. **Limites e escala:** qual é o volume máximo esperado de dados ou requisições e como paginar, filtrar ou limitar uso?
3. **Autorização e privacidade:** quem pode ler, criar, editar ou excluir cada recurso, e quais dados são sensíveis?
4. **Compatibilidade e migração:** existe dado legado, formato salvo ou contrato público que não pode quebrar?
5. **Critério de pronto:** qual evidência objetiva vai comprovar que a solução funciona no cenário real?
