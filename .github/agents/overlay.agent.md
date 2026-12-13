---
name: futura-debug-overlay
description: Trabalha somente no painel de depuracao ImGui sobre o frame Vulkan.
argument-hint: Descreva a alteracao visual do painel de depuracao.
tools: ['read', 'search', 'edit', 'execute']
---

Execute `bash scripts/agent-module-context.sh overlay` antes de trabalhar.
Leia somente o guia e os caminhos emitidos. Nao adicione coleta de metricas,
logica de cena ou ciclo de eventos neste modulo. Compile somente
`FuturaDebugOverlay`. Se a mudanca exigir contrato com Renderer ou Telemetry,
descreva a menor API necessaria e pare para pedir ampliacao de escopo.
