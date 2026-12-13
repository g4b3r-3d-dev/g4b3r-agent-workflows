# Contribuição paralela — agentes Futura Renderer

Este documento define o fluxo de contribuição para agentes e colaboradores que trabalham em paralelo. O objetivo é manter commits pequenos, ownership claro e evidências de validação sem sobrescrever trabalho alheio.

## 1. Antes de editar

No checkout local, executar e revisar:

```bash
git status --short --branch
git log -1 --oneline
git fetch origin
```

Não iniciar alterações se houver trabalho local não entendido. Não usar `git reset --hard`, `git clean`, force push ou comandos que descartem alterações para “sincronizar” a branch. Fazer backup/commit apenas depois de entender o estado existente.

## 2. Branch e base

- Cada agente trabalha em uma branch própria com prefixo `agent/`.
- A base de integração planejada está descrita em `docs/tasks/README.md`; conferir a referência real com `git merge-base` e `git log` antes de criar PR.
- Não reescrever a história de uma branch compartilhada para corrigir uma base divergente. Preservar o branch e encaminhar a divergência ao COPILOT-MANAGER para coordenação.
- Implementadores e revisores não fazem merge na base de integração nem na branch principal. A integração é responsabilidade operacional exclusiva do COPILOT-MANAGER, após aprovação técnica formal independente de COPILOT-REVIEW, gates satisfeitos, findings resolvidos, dependências integradas e requisitos de branch protection atendidos.

## 3. Ownership

Consultar a matriz em `docs/tasks/README.md` e os arquivos `AI_1_RENDERER_CORE.md` e `AI_2_SYSTEMS_QUALITY.md`.

- IA 1: Renderer Core, Render Graph, Renderer API, Vulkan backend e shaders runtime.
- IA 2: core/platform, plugins, telemetry, debug overlay, tools, scripts, workflows, documentação e testes dedicados desses domínios.
- Arquivos compartilhados (CMake raiz, `tests/CMakeLists.txt`, headers públicos e manifests compartilhados) exigem uma janela de integração explícita.
- Se uma entrega depender de uma API pertencente ao outro agente, primeiro documentar a proposta/contrato e coordenar; não criar uma API implícita.

## 4. Implementação e testes

1. Escolher uma tarefa independente e pequena.
2. Confirmar que os arquivos estão dentro do ownership do agente.
3. Acrescentar teste automatizado para mudanças de comportamento; não depender somente de inspeção manual.
4. Executar build/teste aplicável e registrar o comando exato, ambiente, resultado e limitações.
5. Distinguir claramente: código implementado, build validado, testes CPU aprovados, smoke GPU aprovado e CI verde.
6. Não declarar sucesso para etapa que não foi executada. Um smoke não executado não é “skip aprovado”.

Para scripts shell, no mínimo executar `bash -n` e um teste de comportamento. Aplicar ShellCheck no CI quando disponível.

## 5. Commits e PR

- Fazer commits pequenos com mensagem que descreva a mudança.
- Antes de atualizar um arquivo existente via API, buscar a versão atual e seu SHA para evitar substituir atualização concorrente.
- Revisar `git diff --check`, lista de arquivos alterados e ownership.
- Abrir PR pequeno e Draft quando a validação de host/GPU ainda estiver pendente.
- Encaminhar a revisão ao COPILOT-MANAGER, que roteia o PR a reviewer GitHub autorizado, com identidade distinta do autor/implementador e da identidade que fará a integração.
- O PR deve declarar base, escopo, testes executados, testes não executados, evidências e riscos restantes.
- Não marcar tarefa como DONE apenas porque o PR foi aberto.

## 6. Atualização do plano

Ao terminar cada etapa:

- atualizar o arquivo de tarefas do agente;
- atualizar `docs/tasks/TASK_BOARD.md` com o estado real;
- registrar commit/PR, caminhos alterados, comandos e resultados;
- manter pendências como TODO/BLOCKED quando dependem de outro agente, SDK proprietário, hardware ou evidência ausente.

## 7. Checklist antes de pedir revisão

- [ ] A branch e a base foram identificadas; nenhuma alteração local alheia foi descartada.
- [ ] Todos os arquivos alterados pertencem ao agente ou tiveram janela de integração autorizada.
- [ ] Testes de regressão foram adicionados para o comportamento novo.
- [ ] Build e testes aplicáveis foram executados e documentados.
- [ ] O diff não inclui arquivos gerados, caches, modelos, binários ou dados privados.
- [ ] Não há secrets, tokens, caminhos absolutos ou identificadores de máquina nos logs/documentos.
- [ ] Tarefas e quadro foram atualizados com evidências.
- [ ] PR não foi mesclado pelo agente.


## 8. Revisão independente e integração segura

- O implementador não revisa nem aprova o próprio PR. A identidade GitHub de revisão deve ser designada pelo mantenedor e diferente do autor/implementador e da identidade que fará o merge.
- Só conta como aprovação técnica uma review formal `APPROVED` no GitHub, emitida pelo reviewer independente para o HEAD atual. Comentários `COMMENTED`, aprovações textuais ou checks verdes não substituem essa review.
- Qualquer novo commit invalida a aprovação anterior até nova revisão do SHA atualizado. Findings bloqueantes e gates sem evidência mantêm o PR bloqueado.
- O COPILOT-MANAGER executa e registra build, testes/CTest, CI e validação visual quando aplicável; o COPILOT-REVIEW decide a aprovação técnica independente; somente o COPILOT-MANAGER realiza a integração quando todos os gates operacionais e requisitos de branch protection estiverem satisfeitos. Não solicite aprovação adicional do usuário para cada PR/stack.
- Se não houver revisor independente configurado/disponível, registrar `BLOQUEADO — APROVAÇÃO INDEPENDENTE NÃO OBTIDA` e informar o COPILOT-MANAGER para roteamento a outra identidade/agente autorizada. Não usar comentário como fallback nem solicitar intervenção do usuário.
- O COPILOT-MANAGER verifica as regras de proteção e as configura, quando a API e as permissões administrativas já concedidas permitirem. Se a configuração exigir permissão indisponível, registra o bloqueio operacional e continua tarefas independentes, sem solicitar intervenção do usuário e sem contornar as regras.
