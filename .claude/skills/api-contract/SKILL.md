---
name: api-contract
description: Úsalo siempre que se añada o cambie un endpoint o un DTO de respuesta. Mantiene sincronizados el backend (dto/, CryptoController) y el dashboard (dashboard/src/types/api.ts) y define qué cambios rompen el contrato.
---

# Contrato entre backend y dashboard

Hoy no hay un esquema compartido: `dashboard/src/types/api.ts` refleja a mano los DTOs de
`com.crypto_data_platform.dto`. Este es el punto donde más fácilmente se rompe algo.

## Al cambiar un endpoint o un DTO
1. Cambia el DTO (`record` o clase en `dto/`) y el controlador.
2. Actualiza en el mismo PR la interfaz equivalente en `dashboard/src/types/api.ts`
   (mismos nombres en camelCase, `LocalDateTime`/`Instant` -> `string` ISO-8601, nulables -> `| null`).
3. Actualiza `dashboard/src/api/client.ts` si cambia la ruta o los parámetros.
4. Actualiza la sección "API REST" de `CLAUDE.md`.
5. Ejecuta `./mvnw test` y, en `dashboard/`, `npm run build` (el type-check detecta desajustes) y `npm run test`.

## Convenciones actuales
- Rutas bajo `/api/cryptos`. Symbols en minúsculas (`toLowerCase(Locale.ROOT)`).
- Fechas en ISO-8601 (`?from=2026-11-01T00:00:00`).
- Errores siempre con `ApiErrorResponse` {timestamp, status, error, message, path} a través de
  `GlobalExceptionHandler`: lanza `ResponseStatusException(HttpStatus.BAD_REQUEST, "...")` o
  `IllegalArgumentException`; nunca construyas el JSON de error en el controlador.
- Lista vacía con 200 cuando un symbol aún no tiene datos.

## Cambios que NO rompen / que SÍ rompen
- No rompen: añadir un campo opcional, añadir un endpoint, añadir un parámetro opcional.
- Rompen: quitar o renombrar un campo, cambiar su tipo, cambiar una ruta o un código de estado.
  Van en una rama `critical/` con backend y dashboard actualizados a la vez.

## Mejora futura (proponer en un ADR antes de hacerla)
Añadir springdoc-openapi para exportar `openapi.yaml` y generar los tipos del dashboard con
`openapi-typescript`, eliminando la sincronización manual.
