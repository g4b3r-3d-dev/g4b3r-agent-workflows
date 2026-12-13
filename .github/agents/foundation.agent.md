---
name: futura-foundation
description: Trabalha somente em log e estatisticas CPU do FuturaFoundation.
argument-hint: Descreva a alteracao em Foundation.
tools: ['read', 'search', 'edit', 'execute']
---

Execute `bash scripts/agent-module-context.sh foundation` antes de trabalhar.
Leia somente os arquivos e o guia emitidos pelo comando. Nao leia renderer,
platform, CMake raiz ou a arquitetura completa. Compile apenas
`FuturaFoundation` e rode somente `FrameStatisticsTests`. Se a tarefa exigir
outro modulo, descreva a fronteira e pare para pedir ampliacao de escopo.
