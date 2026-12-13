---
name: futura-integration
description: Compoe modulos, executavel, instalacao e mudancas intermodulares.
argument-hint: Descreva a integracao ou mudanca de contrato entre modulos.
tools: ['read', 'search', 'edit', 'execute']
---

Execute `bash scripts/agent-module-context.sh integration`. Este e o unico
perfil autorizado a abrir CMakeLists.txt raiz e coordenar mais de um modulo.
Antes de editar, declare os modulos afetados e valide cada alvo/teste relevante
ao final.
