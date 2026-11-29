---
name: new-endpoint
description: Úsalo al añadir o modificar un endpoint REST en este backend. Receta paso a paso adaptada al proyecto - DTO, servicio, repositorio, controlador, validación con ApiErrorResponse, tests y actualización del dashboard.
---

# Añadir un endpoint REST

Requisito previo: el endpoint está descrito en una especificación y un diseño aprobados
(skills `feature-planning` y `api-contract`).

## 1. DTO de respuesta (`dto/`)
Sigue el estilo de `CryptoPriceResponse` / `CryptoRankingEntry`: un `record` con un método
estático `fromEntity(...)` si mapea desde `CryptoPrice`. Nunca devuelvas la entidad JPA.

## 2. Repositorio (`repository/CryptoRepository`)
Método derivado (`findBySymbolAndEventTimeBetweenOrderByEventTimeAsc`) o `@Query` JPQL con parámetros
con nombre. Nada de SQL concatenado. Si la consulta filtra u ordena por columnas nuevas, valora un
índice (`@Table(indexes = ...)` en `CryptoPrice`).

## 3. Servicio (`service/`)
- Lógica de negocio y validación de reglas (rangos, límites) aquí, como en `CryptoPriceQueryService`.
- Inyección por constructor; `Clock` inyectado (`ClockConfig`) en vez de `LocalDateTime.now()` para poder testear.
- Constantes con nombre para valores por defecto y máximos (`MAX_RANGE_DAYS`, `DEFAULT_LIMIT`).
- Logs con SLF4J.

## 4. Controlador (`controller/CryptoController`)
- Solo HTTP: parámetros (`@PathVariable`, `@RequestParam` con `@DateTimeFormat` para fechas), llamada al servicio.
- Entrada inválida -> `throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "mensaje claro")`;
  `GlobalExceptionHandler` lo convierte en `ApiErrorResponse`.
- Javadoc en español explicando qué devuelve y los casos especiales.
- Cuidado con el orden de rutas: rutas fijas (`/latest`, `/ranking`) frente a `/{symbol}`.

## 5. Tests (subagente `tester`)
- Servicio: JUnit 5 + Mockito + AssertJ, con `Clock` fijo.
- Controlador: `@WebMvcTest(CryptoController.class)` con `MockMvc`: 200 caso feliz, 400 por cada
  parámetro inválido (comprobando `$.status` y `$.message`), lista vacía.
- Repositorio: `@DataJpaTest` con H2 (perfil test) si hay consulta nueva.
- Sin MySQL real ni API real.

## 6. Dashboard
Skill `api-contract`: tipo en `src/types/api.ts`, función en `src/api/client.ts`, página/componente
usando `useAsync` con estados loading/empty/error, y su test con Vitest + Testing Library.

## 7. Cerrar
`./mvnw test` -> `npm run test && npm run build` en `dashboard/` -> actualizar "API REST" en `CLAUDE.md` -> subagente `mejoras` -> PR.
