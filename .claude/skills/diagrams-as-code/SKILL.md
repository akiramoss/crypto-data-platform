---
name: diagrams-as-code
description: Úsalo al crear o actualizar cualquier diagrama (arquitectura, secuencia, ER, clases, estados, despliegue). Los diagramas se escriben en Mermaid dentro del repo para versionarlos y revisarlos como código.
---

# Diagramas como código

## Dónde
- `docs/architecture/` - diagramas del sistema y de cada funcionalidad, dentro de Markdown.
- Bocetos de Draw.io o Excalidraw en `docs/diagrams/sketches/` (`.drawio` / `.excalidraw` + `.svg`
  exportado). Sirven para explorar; la fuente de verdad es el diagrama en texto.

## Mermaid por defecto (GitHub lo renderiza)
| Pregunta | Diagrama |
|----------|----------|
| ¿Qué piezas hay y cómo se comunican? | `flowchart` |
| ¿Qué pasa, en orden, en un flujo? | `sequenceDiagram` |
| ¿Cómo son los datos? | `erDiagram` |
| ¿Por qué estados pasa algo? | `stateDiagram-v2` |
| ¿Qué clases hay? | `classDiagram` |

### Componentes del proyecto actual
```mermaid
flowchart LR
  cg[(CoinGecko API)] -->|HTTPS| client[CryptoApiClient]
  sched[CryptoScheduler] --> svc[CryptoService]
  svc --> client
  svc --> raw[RawDataService -> data/raw]
  svc --> fluct[PriceFluctuationService]
  svc --> db[(MySQL crypto_db)]
  svc --> proc[ProcessedDataService -> data/processed]
  ctrl[CryptoController] --> query[CryptoPriceQueryService] --> db
  ctrl --> rank[CryptoRankingService] --> db
  dash[Dashboard React] -->|REST /api/cryptos| ctrl
```

### Secuencia del pipeline
```mermaid
sequenceDiagram
  participant S as CryptoScheduler
  participant P as CryptoService
  participant A as CryptoApiClient
  participant F as Ficheros NDJSON
  participant DB as MySQL
  S->>P: ejecutar (cada fixed-rate-ms)
  P->>A: GET /coins/markets
  alt respuesta OK
    A-->>P: lista de monedas
    P->>F: guardar RAW
    P->>P: mapear + calcular variación
    P->>DB: insertar (único symbol + event_time)
    P->>F: guardar PROCESSED
  else error / 429 / vacía
    A-->>P: excepción o lista vacía
    P->>P: log y fin del ciclo
  end
```

## Reglas
- Un diagrama responde a una pregunta. Divide antes que amontonar.
- Usa los nombres reales de clases, endpoints y tablas.
- Muestra los caminos de error (`alt` / `else`) de los fallos que lista la especificación.
- Si el código cambia el flujo, el mismo PR actualiza el diagrama.
