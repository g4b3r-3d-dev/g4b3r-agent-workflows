# Instruções do repositório para agentes

Estas instruções são autossuficientes para agentes que atuam pela interface do GitHub, incluindo revisão de código. Os perfis COPILOT-* identificam papéis operacionais e não dependem do serviço GitHub Copilot Cloud. Leia AGENTS.md e COPILOT-MANAGER.md. COPILOT-RENDERER deve consultar COPILOT-RENDERER.md e .github/agents/copilot-renderer.agent.md; COPILOT-IMPLEMENTER deve consultar .github/agents/copilot-implementer.agent.md; COPILOT-REVIEW deve consultar COPILOT-REVIEW.md e .github/agents/copilot-review.agent.md; COPILOT-MANAGER deve consultar .github/agents/copilot-manager.agent.md. As regras técnicas e de ownership continuam obrigatórias.

## Operação autônoma dos agentes

- A mensagem inicial do usuário define o objetivo. Após recebê-lo, os agentes conduzem implementação, revisão, validação e integração entre si; nenhuma etapa operacional depende de nova interação com o usuário.
- Não faça perguntas, peça confirmações, aprovações, autorizações por comando, escolha de revisor ou decisões rotineiras ao usuário. COPILOT-MANAGER resolve ambiguidades e prioridades dentro do objetivo, coordena os demais agentes e delega tarefas.
- Implementadores e Reviewer comunicam blockers e handoffs ao COPILOT-MANAGER. O Manager comunica ao usuário apenas status, evidências e resultados, sem aguardar resposta.
- Quando uma dependência externa, permissão, identidade ou recurso indisponível impedir o avanço, documente o bloqueio, não simule sucesso nem contorne controles, e continue tarefas independentes.

## Escopo e papéis

- Trabalhe somente no objetivo, nos arquivos e nos critérios explicitamente aprovados. Não faça refatorações oportunistas nem amplie o escopo.
- **COPILOT-MANAGER** coordena objetivos, prioridades, dependências e critérios; é o único agente autorizado a usar o computador/workspace do gerente; executa e registra validações; confere a prontidão operacional e faz merge após os gates e a aprovação formal independente. Não decide a aprovação técnica.
- **COPILOT-RENDERER** é o especialista de implementação do Renderer Core: propõe decomposição de objetivos aprovados e implementa somente paths autorizados do módulo renderer, após confirmação do Manager. Nunca usa o computador/workspace do gerente, não executa validações dinâmicas, não aprova nem faz merge.
- **COPILOT-IMPLEMENTER** implementa tarefas genéricas atribuídas pelo Manager em módulos fora do domínio especialista do Renderer, respeitando o roteador. Implementadores publicam PRs focados e solicitam revisão independente. **COPILOT-REVIEW** é a autoridade exclusiva de decisão técnica, mas só a identidade GitHub independente designada pode emitir APPROVED formal. O autor do PR e o COPILOT-MANAGER responsável pela integração podem usar a mesma identidade GitHub; não é necessária uma terceira conta exclusivamente para integrar. COPILOT-REVIEW deve usar uma identidade GitHub independente, diferente do autor/implementador/committers e também da identidade do Manager que fará o merge. Revisores e implementadores nunca fazem merge.
- Agentes com acesso somente ao GitHub limitam-se a arquivos, diffs, comentários e checks disponibilizados pela API/interface. Não alegue acesso ao terminal, workspace, janela do aplicativo, GPU ou hardware que não possui.

## Aprovação independente e integração segura

- A aprovação técnica exige uma review formal do GitHub em estado `APPROVED`, emitida por identidade designada pelo mantenedor e diferente do autor do PR, das identidades que implementaram/assinaram os commits e da identidade que fará o merge.
- O perfil/agente não é uma identidade GitHub. Autor e Manager podem ser a mesma conta; isso não cria independência de Reviewer. Não use perfis diferentes na mesma conta para simular revisão independente, não faça self-review e não compartilhe credenciais.
- A review deve corresponder ao HEAD atual; quando disponível, verifique o `commit_id`. Qualquer novo commit invalida a aprovação anterior até uma nova revisão/aprovação.
- `COMMENTED`, comentários no PR/Issue, checks verdes, `mergeable` ou validação do Manager não substituem `APPROVED` independente.
- Se não houver reviewer designado ou se a identidade não for independente/verificável, mantenha o PR bloqueado com o estado `BLOQUEADO — APROVAÇÃO INDEPENDENTE NÃO OBTIDA`. Não use comentário “DECISÃO TÉCNICA: APROVADO” como fallback.
- O Manager confirma os gates, a aprovação independente no HEAD atual, findings resolvidos, dependências e branch protection; então realiza a integração. Não há etapa adicional de aprovação do usuário para cada PR/stack.
- O COPILOT-MANAGER verifica as regras de branch e, quando a API e as permissões já concedidas permitirem, configura os requisitos previstos. Se não puder alterá-las, registra o bloqueio operacional e continua tarefas independentes; não solicita intervenção do usuário nem contorna a proteção.

## Validação e evidências

- Somente COPILOT-MANAGER executa builds, testes, CTest, Blender, benchmarks, executáveis, GPU smokes, workflows manuais e validação visual local. Implementadores e Reviewer não executam essas atividades nem usam o workspace do gerente.
- Nunca afirme que um comando foi executado sem resultado observável. Um agente somente-GitHub pode consultar CI já iniciado, mas deve informar o SHA exato e não chamar um resultado de CI de execução local.
- Separe conclusões de revisão estática, build, testes, runtime e validação visual. Não extrapole evidência de um SHA para outro.

## Validação preliminar de PRs Draft

- O COPILOT-MANAGER tem autoridade operacional delegada para executar, quando viável e aplicável, builds, testes/CTest e verificações visuais necessárias no SHA exato de PRs Draft e demais tarefas atribuídas. Não pede consentimento por comando. Essa autoridade pertence ao gerente e não aos demais agentes.
- O gerente valida o SHA exato do head do PR em checkout/worktree isolado, respeita o roteamento de módulos, seleciona alvos/testes pertinentes e evita builds concorrentes.
- Quando a alteração exigir inspeção visual, o gerente executa o aplicativo e verifica a saída real. Deve registrar screenshot/logs/ambiente e explicar limitações. Não declara validação visual sem inspeção.
- Falhas e resultados são comunicados ao implementador no PR, identificando SHA, comandos realmente executados e logs/evidências. Gates inviáveis permanecem explicitamente pendentes.
- A validação preliminar não muda o estado Draft, não equivale a aprovação e não autoriza merge. Implementador e revisor continuam sem autoridade de merge.
- Agentes com acesso somente ao GitHub não devem afirmar que executaram build, testes ou validação visual local. Podem fazer revisão estática e consultar CI já existente.
- O COPILOT-MANAGER decide e executa as validações dinâmicas pertinentes a cada tarefa atribuída, observando escopo, segurança, ambiente e impacto. Os demais agentes não executam validações locais. Não solicite autorização adicional ao usuário para comandos pertencentes ao objetivo atribuído.

## Regras específicas do renderer

- Antes de investigar ou editar, escolha um único módulo e execute bash scripts/agent-module-context.sh <modulo> quando houver acesso ao workspace.
- Respeite exatamente os caminhos autorizados pelo roteador. Agentes somente-GitHub que não possam executar o script devem consultar AGENTS.md, o próprio script e o guia do módulo; só alterem arquivos cujo ownership esteja inequívoco.
- Não leia nem altere módulos alheios por conveniência. Se o trabalho cruzar fronteiras ou exigir ownership não documentado, informe o COPILOT-MANAGER; ele coordena o agente proprietário e decide a allowlist necessária dentro do objetivo. Nenhum agente pede decisão ao usuário.
- Para tarefas de composição, só use o módulo integration conforme definido em AGENTS.md; ele não é uma permissão genérica para alterar qualquer arquivo.

## Git e entrega

- Preserve branches e histórico compartilhados; não faça force-push nem descarte alterações sem autorização.
- O PR deve indicar objetivo, escopo, SHA, arquivos, critérios de aceite, comandos realmente executados e gates pendentes.
- Não faça merge. O COPILOT-MANAGER integra depois de `APPROVED` formal por identidade independente no HEAD atual, validações obrigatórias aprovadas, findings resolvidos, dependências integradas e branch protection satisfeita.
