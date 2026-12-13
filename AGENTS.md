# Roteamento de contexto para agentes

Leia COPILOT-MANAGER.md para conhecer o fluxo de governança, papéis, autorização e evidências. Leia COPILOT-RENDERER.md e .github/agents/copilot-renderer.agent.md ao atuar como especialista do Renderer Core; use .github/agents/copilot-implementer.agent.md para implementação genérica em outros módulos; leia COPILOT-REVIEW.md e .github/agents/copilot-review.agent.md ao revisar; e consulte .github/agents/copilot-manager.agent.md ao atuar como gerente. O arquivo .github/copilot-instructions.md contém as regras autossuficientes para GitHub Copilot.

Antes de investigar ou editar, escolha **um único módulo** com base no pedido
do usuário e execute:

```bash
bash scripts/agent-module-context.sh <modulo>
```

Módulos válidos: `foundation`, `platform`, `runtime`, `telemetry`, `overlay`, `assets`, `gfx`,
`scene`, `renderer`, `plugins`, `model-converter`, `gameplay-physics-validation`,
`vulkan-governance` e `integration`.

- Use `model-converter` exclusivamente para `tools/blender/**` e para o workflow
  `.github/workflows/futura-model-converter.yml`. Esse domínio cobre o worker
  Blender FBX→GLB, CLI de conversão, validador GLB, testes Python e CI dedicado.
- O módulo `model-converter` não autoriza CMake raiz, Renderer Core, FuturaAssets,
  FuturaGfxVulkan, Vulkan/shaders, ABI ou gameplay/physics. Mudanças nessas áreas
  exigem o módulo proprietário e coordenação explícita entre domínios.
- Use `plugins` para o sistema de plugins e seus caminhos já listados pelo
  roteador `agent-module-context.sh`.
- Use `gameplay-physics-validation` somente para a transação de criação das
  fixtures de validação física do gameplay, seus testes dedicados, runner Python,
  scripts de validação física e `docs/PHYSICS_PLUGIN.md`, conforme allowlist exata
  produzida pelo roteador. Esse módulo não autoriza `src/main.cpp`,
  `tests/CMakeLists.txt`, CMake raiz, `plugins/physics/**`, solver, ABI ou headers
  públicos do plugin. A composição do executável/registro CTest permanece em
  `integration`; implementação do solver/ABI permanece no domínio próprio do plugin.

- Use `vulkan-governance` somente para editar `src/renderer/vulkan/AGENTS.md`
  em uma Issue documental explicitamente aprovada pelo COPILOT-MANAGER. Esse
  contexto não autoriza mudanças funcionais em Assets ou Gfx, nem altera suas
  allowlists de implementação.

Leia somente o guia, fontes e testes mostrados pelo comando. Pesquise com
`rg` limitado aos caminhos apresentados. Não leia `Renderer.cpp`, o CMake raiz
ou a arquitetura completa quando a tarefa estiver confinada a outro módulo.

Se a solução exigir modificar um módulo diferente, o implementador informa ao COPILOT-MANAGER a fronteira e a menor API que falta. O Manager decide se a mudança é necessária dentro do objetivo atribuído, coordena os agentes proprietários e atualiza a decomposição/allowlist antes de liberar a edição. Nenhum agente solicita decisão do usuário. Se a decisão não puder ser tomada com segurança dentro do escopo, registre o bloqueio e avance nas tarefas independentes. Ao terminar a implementação, informe ao COPILOT-MANAGER
os alvos e testes indicados pelo contexto do módulo; somente o Manager executa
builds e testes, conforme a seção de autoridade sobre validações dinâmicas.

Para tarefas de composição (executável, instalação, dependências externas ou
mudança deliberada de API entre módulos), use `integration` como módulo. Esse
é o único caso em que a leitura do `CMakeLists.txt` raiz é esperada.

## Eficiência de operações remotas (Desktop Commander)

Objetivo: reduzir ao mínimo as chamadas remotas sem sacrificar a clareza dos
resultados, a segurança das alterações ou a identificação de falhas.

- **Agrupe por fluxo lógico.** Prefira uma única chamada DC:start_process
  com um comando shell composto para executar, em sequência, inspeção,
  preparação, edição, validação, git diff --check e resumo do estado. Não
  faça uma chamada separada para cada comando simples quando eles pertencem
  à mesma tarefa.
- **Use scripts inline para alterações múltiplas.** Quando vários arquivos
  precisarem mudar dentro do módulo autorizado, faça as edições em um único
  script python3 ou heredoc dentro da mesma execução remota. Antes de alterar,
  confirme os caminhos e preserve conteúdo existente. Não amplie o escopo de
  arquivos permitido pelo contexto do módulo.
- **Inspecione em lote.** Para ler vários arquivos, prefira uma única chamada
  DC:read_multiple_files com todos os caminhos necessários. Para inspeção via
  terminal, reúna git status, git log, find, rg, sed e metadados relevantes
  em um único comando composto, limitando a saída ao necessário.
- **Valide em uma única sequência.** Agrupe verificações relacionadas no
  mesmo processo: sintaxe, build dos alvos necessários, testes pertinentes,
  git diff --check e estado final. Use set -Eeuo pipefail e marcadores claros
  para cada etapa. Uma falha deve interromper a sequência e aparecer no
  resultado; não use || true para mascarar erros.
- **Não concorra builds.** Neste workspace, execute builds CMake
  sequencialmente, preferencialmente com -j1, salvo evidência de que há
  recursos suficientes e de que a concorrência é segura. Não inicie outro
  build enquanto o anterior estiver ativo.
- **Reaproveite o mesmo processo.** O Desktop Commander aguarda no máximo
  alguns segundos por chamada. Quando uma execução longa retornar um PID,
  consulte esse mesmo PID com DC:read_process_output; não reinicie o comando
  nem crie processos duplicados. Faça polling somente quando houver processo
  ainda ativo.
- **Agrupe capturas e evidências.** Gere screenshot e log na mesma execução
  de validação; depois leia várias imagens e logs com uma única chamada
  DC:read_multiple_files. Não faça uma chamada por imagem/arquivo quando
  podem ser retornados juntos.
- **Consolide operações Git.** Quando a alteração estiver validada e for
  apropriado publicá-la, reúna git diff --check, git status, git add dos
  caminhos explícitos, git commit, git push e a confirmação final em uma
  única execução remota. Confirme branch e escopo antes de publicar; não
  inclua arquivos de build, capturas ou artefatos temporários por acidente.
- **Mantenha o lote compreensível.** Agrupe comandos que formam uma sequência
  dependente. Separe operações destrutivas, interativas, de longa duração
  independente. Decisões de execução e coordenação dentro do objetivo atribuído pertencem ao COPILOT-MANAGER; não interrompa o fluxo para pedir decisão rotineira ao usuário. Não paralelize comandos
  apenas para reduzir chamadas quando isso puder causar disputa de recursos
  ou tornar a falha difícil de diagnosticar.
- **Evite verificações redundantes.** Use a saída de uma execução para
  responder a várias perguntas relacionadas. Consulte o GitHub separadamente
  apenas quando precisar de dados que o checkout local não fornece, como
  estado de CI, revisão ou metadados remotos.

Padrão recomendado para uma execução remota:
  set -Eeuo pipefail
  cd /caminho/do/workspace
  printf '\n===== INSPEÇÃO =====\n'
  git status --short --branch
  # executar as edições necessárias
  # compilar sequencialmente e executar somente os testes pertinentes
  printf '\n===== DIFF =====\n'
  git diff --check
  git status --short --branch
  git diff --stat

As regras de roteamento e isolamento por módulo acima continuam obrigatórias;
agrupar chamadas não autoriza ler ou modificar módulos fora do escopo.


## Autoridade sobre validações dinâmicas

COPILOT-MANAGER é o único agente autorizado a executar builds, testes, CTest, Blender, executáveis, benchmarks, stress tests, GPU smokes, workflows manuais e validação visual no computador/workspace do gerente. Essa autoridade é delegada permanentemente ao Manager para verificações pertinentes ao objetivo/tarefa atribuídos; não se solicita novo consentimento do usuário para cada comando. COPILOT-RENDERER, COPILOT-IMPLEMENTER e COPILOT-REVIEW não executam essas validações localmente e nunca usam o computador/workspace do gerente. A lista de alvos/testes de cada módulo delimita o que o Manager deve validar; não concede permissão de execução aos demais agentes.

## Validação preliminar de PRs Draft

O COPILOT-MANAGER tem autoridade operacional delegada para executar, quando viável e aplicável, builds, testes/CTest e verificações visuais em PRs Draft e nos demais gates do objetivo atribuído. Deve validar o SHA exato em worktree isolado, respeitar o módulo e reportar resultados e falhas ao implementador e ao COPILOT-REVIEW. Agentes implementadores, revisores e agentes somente-GitHub não executam essas validações locais. Essas verificações não aprovam o PR nem removem seu estado Draft; a integração continua condicionada à aprovação técnica independente e aos gates aplicáveis. O Manager decide quais verificações pertencem ao escopo e não solicita autorização por comando.
