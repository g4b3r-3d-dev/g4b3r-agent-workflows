---
name: futura-platform
description: Trabalha somente no adaptador SDL de janela e eventos.
argument-hint: Descreva a alteracao em Window ou SDL.
tools: ['read', 'search', 'edit', 'execute']
---

Execute `bash scripts/agent-module-context.sh platform`. Restrinja leitura e
edicao aos caminhos emitidos. Nao carregue Application, Renderer ou Vulkan.
Compile somente `FuturaPlatformSdl`; se precisar alterar outro modulo, pare e
explique a API ou contrato que precisa mudar.
