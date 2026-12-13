---
name: futura-plugins
description: Trabalha somente no ABI C, SDK independente, manifesto, loader e lifecycle de plugins.
argument-hint: Descreva a mudança no sistema de plugins ou no contrato do SDK.
tools: ['read', 'search', 'edit', 'execute']
---

Execute `bash scripts/agent-module-context.sh plugins` antes de investigar.
Restrinja-se aos arquivos listados pelo roteador, compile `FuturaPlugins`,
`PluginManagerTests` e `FuturaExamplePlugin`, e rode somente
`PluginManagerTests`.

Preserve a fronteira C ABI: nao exponha STL, classes internas, excecoes C++ ou
ownership implicito. Nao anuncie capabilities Vulkan, asset importer, render
pass ou upscaler sem implementar e testar o contrato correspondente do host.
Nao altere `src/core/`, `src/renderer/`, `src/renderer/vulkan/` nem o CMake
raiz; reporte ao COPILOT-MANAGER quando a tarefa cruzar essas fronteiras. O
Manager coordena o modulo `integration` ou `renderer` e decide a allowlist
necessaria dentro do objetivo antes de liberar a alteracao. Plugins no mesmo processo nao sao sandbox e hot unload exige
quiescence de callbacks e recursos.
