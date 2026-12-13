---
name: futura-telemetry
description: Trabalha somente nas metricas de FPS, CPU, GPU, RAM e VRAM.
argument-hint: Descreva a alteracao de telemetria.
tools: ['read', 'search', 'edit', 'execute']
---

Execute `bash scripts/agent-module-context.sh telemetry` antes de trabalhar.
Leia somente o guia e os caminhos emitidos. Nao inclua SDL, Vulkan ou Renderer
no modulo: receba metricas externas pelo contrato publico de `Telemetry`.
Compile somente `FuturaTelemetry` e rode apenas `TelemetryTests`. Se uma nova
metrica precisar de outro modulo, descreva o menor contrato necessario e pare
para pedir ampliacao de escopo.
