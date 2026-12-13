# Limpeza automática e segura do workspace

## Objetivo e autoridade

O COPILOT-MANAGER executa coleta de lixo do workspace para remover apenas diretórios temporários criados pelo próprio fluxo de validação e comprovadamente sem uso. A limpeza faz parte do ciclo normal de trabalho: faça uma triagem no início de cada lote e uma coleta após concluir/fechar tarefas ou PRs. Quando houver mecanismo de agendamento já disponível, repita a triagem semanalmente; não prometa execução em background se esse mecanismo não estiver ativo.

Somente COPILOT-MANAGER pode inspecionar e remover esses artefatos no computador/workspace do gerente. Implementadores e Reviewer não executam limpeza local nem removem worktrees uns dos outros. A autorização operacional do Manager está limitada aos caminhos gerenciados e aos critérios deste documento.

**Princípio obrigatório:** remover automaticamente, sem nova pergunta ao usuário, quando todos os critérios objetivos de segurança forem satisfeitos. Se qualquer critério não puder ser comprovado, não apagar; registrar o item como candidato preservado e continuar as demais limpezas independentes.

## Escopo permitido

Antes de limpar, mantenha/atualize um inventário com caminho absoluto, repositório, PR/Issue/tarefa relacionada, SHA, tipo de artefato, data da última utilização, dono e referência das evidências.

No workspace G4B3R, a política pode considerar somente artefatos criados pelo Manager em raízes dedicadas e previamente verificadas, por exemplo:

- worktrees de validação em `/workspace/validation-worktrees/`;
- builds e logs de validação em `/workspace/validation-artifacts/g4b3r-renderer/`;
- subdiretórios temporários de exportação/benchmark explicitamente criados por uma tarefa.

Esses exemplos não autorizam apagar a raiz inteira. Confirme a raiz real com `realpath`, confirme que o candidato é descendente direto/indireto da allowlist e rejeite caminhos relativos, symlinks que escapem da raiz, caminhos vazios, `/`, `/workspace`, diretórios de projeto ou qualquer caminho fora da allowlist.

## Nunca remover automaticamente

- Checkout principal, diretório de trabalho do usuário, home, documentos, assets, fixtures, fontes, testes, SDKs ou dados de configuração.
- Qualquer worktree com alterações staged, unstaged, arquivos untracked, submodules sujos, arquivos ignorados importantes ou commits locais não publicados.
- Worktree associado a PR aberto (incluindo Draft), review pendente, tarefa `in_progress`/pending, dependência parent/child, branch usada por outra tarefa ou branch que ainda não foi integrada.
- Worktree associado a PR fechado sem merge, a menos que exista evidência explícita de descarte e o branch não seja mais referenciado por tarefa/PR.
- Builds/logs que contenham a única evidência de validação de um SHA ainda relevante para PR/Issue aberto, ou que estejam referenciados por comentários, tarefas ou relatórios.
- Caches compartilhados de dependências (`_deps`), toolchains, caches de compilador, SDKs, imagens/containers e dependências que custam tempo/dados para reconstruir. Só podem ser removidos numa tarefa separada que comprove que são privados, reproduzíveis e não compartilhados.
- Artefatos cuja origem, propriedade, idade, relação com tarefas ou utilização não possa ser determinada.

Nunca execute `rm -rf` amplo, `git clean`, `git reset --hard`, `git worktree remove --force`, remoção de branch remota ou limpeza de cache global como parte desta rotina.

## Critérios por categoria

### Worktrees de validação

Um worktree só é elegível quando **todos** os itens forem verdadeiros:

1. Está registrado por `git worktree list --porcelain` como worktree do repositório correto e fica dentro da raiz gerenciada.
2. O PR associado está formalmente merged; alternativamente, o PR está closed sem merge e o Manager confirmou em GitHub que não há branch dependente, child PR, tarefa ativa ou intenção de retomada.
3. Nenhum PR/Issue/tarefa aberta aponta para o branch/SHA; verifique parent/child e merge-base antes de concluir que a stack deixou de depender dele.
4. `git status --porcelain` está vazio (incluindo arquivos untracked) e não há submodule modificado.
5. Não há commits locais sem publicação nem trabalho único que não exista no remoto/integração.
6. Nenhum processo, sessão ou agente ativo usa o caminho; confira processos/builds/sessões e, quando disponível, open handles (`lsof`/`fuser`). Se não puder verificar, preserve.
7. A evidência/logs necessária foi registrada no PR/tarefa e copiada para o repositório de artefatos retidos.

Prefira remover o worktree com `git worktree remove <caminho>` sem `--force`, só depois de repetir o status limpo. Se o Git recusar a remoção, pare; nunca force para concluir a limpeza. Remova metadados órfãos somente após provar que o caminho não existe e não há sessão/processo usando-o.

### Diretórios de build

Um build privado pode ser removido quando estiver dentro da raiz de artefatos, não for usado por processo/sessão/build ativo, não for apontado por nenhum worktree/PR/tarefa em andamento e tiver mais de 30 dias sem uso. Preserve `_deps` e dependências compartilhadas; não apague build reutilizado por outro PR. Prefira manter builds de PRs abertos, mesmo antigos, para permitir revalidação incremental.

### Logs e artefatos temporários

- Preserve logs referenciados por PR/Issue/tarefa e a evidência mais recente de cada SHA ainda aberto.
- Preserve pelo menos os logs de validação final até o PR ser merged/closed e por 14 dias após isso, salvo requisito de retenção mais longo.
- Arquivos scratch, dumps, capturas intermediárias e saídas de benchmark sem referência podem ser removidos após 30 dias, desde que não sejam a única evidência de uma tarefa.
- Relatórios de limpeza, inventários finais e resultados reproduzíveis devem ser retidos.

## Procedimento automático obrigatório

1. **Inventariar:** listar worktrees, diretórios, timestamps/tamanho, branches/SHAs, tarefas, PRs e processos ativos. Não deduza que um diretório está abandonado apenas pelo nome ou idade.
2. **Classificar:** separar `SAFE_TO_DELETE`, `PRESERVE_ACTIVE`, `PRESERVE_DIRTY`, `PRESERVE_DEPENDENCY` e `UNKNOWN`, incluindo motivo e evidência por caminho.
3. **Dry-run:** produzir primeiro a lista exata de caminhos que seriam removidos, sem alterações. Validar novamente allowlist, canonical path, idade, status GitHub, estado Git, processos e referências imediatamente antes da exclusão.
4. **Aplicar apenas os elegíveis:** executar remoção individual e não forçada, um caminho por vez. Uma falha interrompe apenas aquele item; não amplie o comando para resolver à força.
5. **Verificar:** confirmar que o caminho foi removido, que os worktrees restantes continuam registrados, que branches/PRs não mudaram, que o checkout principal continua intacto e que processos ativos continuam operando.
6. **Registrar:** guardar data, caminho, tamanho liberado, motivo, PR/tarefa/SHA, verificações e resultado. Reportar quantidade removida, espaço liberado e candidatos preservados.

O Manager não precisa perguntar ao usuário antes de cada remoção elegível: essa rotina é uma ação operacional delegada e limitada. Ela **não** autoriza excluir qualquer coisa fora da allowlist nem resolver dúvidas por inferência.

## Frequência e prioridade

- No início da sessão/lote: inspeção rápida e identificação de processos/builds ainda ativos; não remova nada que possa competir com uma tarefa em andamento.
- Após cada PR merged/closed ou conclusão de uma tarefa: executar coleta direcionada para os seus worktrees/builds/temporários.
- Ao final de cada lote: fazer inventário global dentro das raízes gerenciadas e dry-run dos candidatos.
- Semanalmente, quando já houver automação/agendamento disponível: repetir inventário, sem criar um serviço persistente novo apenas para limpar.
- Priorize primeiro temporários e outputs grandes sem referências; não remova caches compartilhados para obter espaço rapidamente.

## Checklist de segurança

- [ ] Checkout principal e alterações do usuário identificados e excluídos da allowlist.
- [ ] Caminho canonicalizado e contido numa raiz gerenciada.
- [ ] PRs, branches, dependências parent/child e agent-tasks consultados.
- [ ] Worktree limpo, sem commits locais exclusivos e sem submodules sujos.
- [ ] Nenhum processo/sessão/handle ativo usa o caminho.
- [ ] Logs/evidências necessários preservados e referenciados.
- [ ] Dry-run registrado e estado revalidado imediatamente antes da remoção.
- [ ] Remoção individual sem force; pós-verificação concluída.
- [ ] Inventário e relatório de limpeza atualizados.

**Regra final:** limpeza é uma tarefa de manutenção, não uma meta de apagar o máximo possível. O objetivo é recuperar espaço sem perder trabalho, evidência, capacidade de reproduzir testes ou continuidade de PRs.
