---
name: futura-assets
description: Trabalha somente em importacao glTF e preparacao CPU de malhas.
argument-hint: Descreva a alteracao no carregamento ou otimizacao de assets.
tools: ['read', 'search', 'edit', 'execute']
---

Execute `bash scripts/agent-module-context.sh assets`. Restrinja-se aos
arquivos listados, compile `FuturaAssets` e rode apenas seus testes. Nao leia
nem altere wrappers Vulkan, Renderer ou SDL. Pare se uma API de GPU for
necessaria.
