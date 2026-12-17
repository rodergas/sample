---
on:
  issues:
    types: [opened, reopened]
permissions:
      contents: read
      issues: read
      pull-requests: read
engine: copilot
network:
  allowed:
    - defaults
    - java
tools:
  github:
    toolsets: [default]
safe-outputs:
  update-issue:
---

# Mejorador de Issues

Cuando se abre un nuevo issue, este flujo explora el repositorio para entender el proyecto y reescribe el issue con toda la información relevante.

### Instrucciones

1. Lee el README del proyecto
2. Explora la estructura del código
3. Reescribe el issue incluyendo:
   - Contexto del proyecto
   - Criterios de aceptación
   - Tareas sugeridas
   - Referencias a archivos relevantes

### Etiquetas permitidas
- `enhancement`
- `bug`
- `documentation`
