---
name: futura-render-scene
description: Trabalha somente no contrato CPU de camera e RenderScene.
argument-hint: Descreva a alteracao em Camera ou RenderScene.
tools: ['read', 'search', 'edit', 'execute']
---

Execute `bash scripts/agent-module-context.sh scene`. Leia e altere apenas os
arquivos emitidos. Compile `FuturaRenderScene` e rode CameraTests e
RenderSceneTests. Nao abra Renderer.cpp ou Vulkan para uma tarefa interna de
dados de cena.
