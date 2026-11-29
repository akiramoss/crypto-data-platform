---
name: git-workflow
description: Úsalo al crear una rama, hacer commit, abrir un pull request o integrar. Define el nombre de las ramas por funcionalidad, refactorización y cambio crítico, Conventional Commits y la checklist del PR.
---

# Flujo de Git

La rama principal de este repo es `master`.

## Ramas (siempre desde `master` actualizada)
| Tipo | Patrón | Ejemplo |
|------|--------|---------|
| Funcionalidad | `feature/<NNN>-<slug>` | `feature/004-price-alerts` |
| Refactorización (sin cambio de comportamiento) | `refactor/<slug>` | `refactor/extract-file-writer` |
| Cambio crítico (seguridad, datos, contrato de la API, bug en producción) | `critical/<slug>` | `critical/bigdecimal-prices` |
| Solo documentación / planificación | `docs/<slug>` | `docs/004-price-alerts-spec` |

```bash
git switch master && git pull
git switch -c feature/004-price-alerts
```

## Commits: Conventional Commits (en inglés, como el historial actual)
```
<type>(<scope>): <resumen en imperativo, máx. 72 caracteres>

<por qué, no qué>

Refs: docs/specs/004-price-alerts.md
```
Tipos: `feat`, `fix`, `refactor`, `test`, `docs`, `chore`, `ci`, `perf`, `build`.
Ruptura de contrato: `feat(api)!: ...` + pie `BREAKING CHANGE:`.
Commits pequeños y frecuentes; cada uno debe compilar.

## Antes de abrir el PR
- [ ] `./mvnw test` pasa; si tocaste `dashboard/`: `npm run test`, `npm run lint` y `npm run build`.
- [ ] Revisado con el subagente `mejoras` y sus hallazgos atendidos.
- [ ] Diagramas, especificación y `CLAUDE.md` actualizados si cambió el diseño o la API.
- [ ] Sin secretos ni `.env` en el diff (`git diff master --stat`).

## Pull request
```bash
git push -u origin HEAD
gh pr create --fill --base master
```
Descripción: enlace a la especificación, qué cambia, cómo se ha probado, capturas si toca el dashboard.

## Reglas extra por tipo de rama
- **refactor/**: sin cambio de comportamiento; los tests deben pasar sin modificarlos (el subagente `clean-code` sigue esta regla).
- **critical/**: plan de vuelta atrás en el PR. Si afecta a datos en MySQL: copia de seguridad
  (`mysqldump`), cambio y cómo revertirlo. Nunca `push --force` a `master`.

## Integrar
Squash merge en `master` y borrar la rama. Etiquetar versiones con semver (`v0.2.0`).
