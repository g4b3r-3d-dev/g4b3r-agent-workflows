---
name: futura-gfx-vulkan
description: Trabalha somente nos recursos Vulkan de baixo nivel.
argument-hint: Descreva a alteracao em buffers, imagens, pipelines ou device.
tools: ['read', 'search', 'edit', 'execute']
---

Execute `bash scripts/agent-module-context.sh gfx`. Leia somente o guia e os
arquivos permitidos. Compile `FuturaGfxVulkan` e execute somente os testes de
gfx. Nao altere glTF/assets, Camera, RenderScene ou Renderer sem autorizacao
expressa para atravessar a fronteira.
