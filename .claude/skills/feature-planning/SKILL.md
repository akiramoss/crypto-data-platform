---
name: feature-planning
description: Úsalo siempre que se pida construir una funcionalidad, módulo o cambio relevante. Impone el flujo "planificar primero" (especificación, validación, arquitectura, diagramas, prototipo, plan aprobado) antes de escribir código de producción.
---

# Flujo de planificación

No se escribe código de producción hasta completar los pasos 1-5 y que el usuario los apruebe.

## 1. Requisitos -> subagente `requirements-analyst`
Genera `docs/specs/<NNN>-<slug>.md`. Muestra las preguntas abiertas al usuario y espera respuesta.

## 2. Validar la especificación
- [ ] Cada requisito es comprobable (números, no adjetivos).
- [ ] Cada criterio de aceptación corresponde a un test futuro.
- [ ] Las reglas de validación cubren todos los parámetros de entrada.
- [ ] Están definidos los errores: entrada inválida (400), no encontrado, API externa caída o 429, duplicados.
- [ ] Está claro el impacto en cada parte: pipeline, API REST, base de datos, dashboard.

## 3. Arquitectura y diagramas -> subagente `architect`
Genera `docs/architecture/<NNN>-<slug>.md` con diagramas Mermaid (skill `diagrams-as-code`),
cambios de contrato (skill `api-contract`) y ADRs si hacen falta.

## 4. Prototipo (solo si hay incertidumbre real) -> subagente `prototyper`
Una pregunta por prototipo, en `prototypes/`. Sáltalo si el diseño es rutinario.

## 5. Plan de implementación
Lista ordenada de pasos pequeños; cada paso = una rama (skill `git-workflow`) + sus tests.
Pide aprobación y marca la especificación como `Estado: APROBADA`.

## 6. Implementación
- Sigue el plan paso a paso. Para endpoints nuevos usa la skill `new-endpoint`.
- Escribe o amplía los tests de cada criterio de aceptación (subagente `tester`).
- Tras cada paso: `./mvnw test`, y en `dashboard/`: `npm run test` y `npm run build`.
- Antes del PR: subagente `mejoras` para revisar el cambio; `clean-code` solo si hace falta refactorizar.

## 7. Cierre
Marca la especificación como `HECHA`, actualiza diagramas y `CLAUDE.md` (sección API REST) si
el diseño cambió, y enlaza el PR.

## Cambios pequeños
Un bug o un ajuste menor se salta los pasos 1-4, pero sigue necesitando: rama, un test que
reproduzca el fallo, la corrección y una revisión.
