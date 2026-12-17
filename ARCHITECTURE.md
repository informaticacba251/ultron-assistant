# Arquitectura de ULTRON

> Documento vivo. Lo marcado con ⚠️ es una inferencia: confirmalo contra el código y corregí este archivo.

## Visión general

```mermaid
flowchart LR
    U[Usuario] --> FE[Frontend<br/>features]
    FE -- HTTP / WebSocket --> API[Server]
    subgraph Server
        R[routes] --> C[controllers] --> S[services] --> REP[repositories] --> PG[(PostgreSQL)]
        S --> Q[queue] --> RD[(Redis)]
        S --> RT[realtime]
        S --> P[Proveedor de modelo]
    end
    P --> OL[Ollama]
    P --> EXT[API compatible<br/>p. ej. freellmapi]
    N8N[n8n] -- webhooks --> API
```

## Componentes

| Componente        | Ruta                         | Responsabilidad                                      |
| ----------------- | ---------------------------- | ---------------------------------------------------- |
| Frontend          | `frontend/src`               | UI por features, llamadas a la API desde `services/` |
| Backend           | `server/`                    | API, lógica de negocio, colas, tiempo real           |
| Python            | `python/`                    | ⚠️ Servicios y scripts auxiliares                    |
| Batch             | `batch/`                     | ⚠️ Trabajos por lotes                                |
| Skills de agentes | `skill/agent/`               | `multiagent` (orquesta) y `subagent` (una tarea)     |
| Integraciones     | `integrations/n8n`           | Automatizaciones                                     |
| Infraestructura   | `redis/`, `config/`, `data/` | Servicios y datos de runtime                         |
| freellmapi        | `freellmapi/`                | Gateway de LLMs independiente                        |

## Frontend

```
features/
  assistant/    chat y comandos rápidos
  tasks/        tareas
  memory/       notas y memoria
  agents/       gestión de agentes
  tools/        herramientas invocables
  vision/       imágenes
  background/   trabajos en segundo plano
  dashboard/    resumen
  integrations/ conexiones externas
  settings/     Ajustes
  admin/        administración
  auth/         autenticación
```

Reglas: una feature no importa de otra; lo compartido va a `components/`, `hooks/`, `services/` o `types/`.

## Server: capas

| Capa                | Hace                                  | No hace              |
| ------------------- | ------------------------------------- | -------------------- |
| `router` / `routes` | Declara endpoints y middlewares       | Lógica               |
| `middlewares`       | Auth, validación, rate limit, errores | Negocio              |
| `controllers`       | Traduce HTTP ↔ servicios              | SQL                  |
| `services`          | Lógica de negocio                     | Conocer `req`/`res`  |
| `repositories`      | Único acceso a Postgres y Redis       | Reglas de negocio    |
| `models`            | Forma de los datos                    | —                    |
| `queue`             | Trabajos diferidos, reintentos        | Responder al request |
| `realtime`          | Streaming y eventos                   | —                    |

## Flujo de un mensaje

1. El usuario escribe en `features/assistant`.
2. Si empieza con `/`, lo resuelve el **parser local** (sin modelo).
3. Si no, el servidor consulta el **proveedor configurado**:
   - hay proveedor y responde → modo modelo, respuesta por streaming;
   - no hay o falla → modo local, con un mensaje claro (el texto del usuario no se pierde).
4. Los trabajos largos pasan a la cola y su estado se publica por `realtime`.

## Modelo de proveedores

El servidor expone **una sola interfaz de proveedor**. Ollama y las APIs compatibles son implementaciones intercambiables; la UI nunca habla directo con un modelo. La configuración (URL, clave, modelo) viene siempre del entorno o de Ajustes.

## Datos

- Persistencia principal: PostgreSQL, accedida solo desde `repositories`.
- Redis: cola, caché y pub/sub.
- Migraciones en `server/db/migrations`, **append-only**.
- `freellmapi` tiene su propia base y sus propias migraciones: no se mezclan.

## Seguridad en el diseño

- Autorización verificada en el servidor (rol `admin` incluido).
- Herramientas con efectos: confirmación explícita del usuario.
- Salida del modelo tratada como no confiable: se sanea y valida.
- Webhooks de n8n autenticados con secreto.
- Memoria, notas y tareas no se envían al modelo salvo pedido explícito.

Política completa en [SECURITY.md](../SECURITY.md).

## Decisiones pendientes

- ⚠️ `server/`: hoy el código activo está en `server/`.
- ⚠️ `server/services/`.
- ⚠️ Estado de `freellmapi/` (clon, submódulo o repo propio).
- ⚠️ Proveedor de modelo por defecto.
- ⚠️ Rol exacto de `python/` y `batch/`.

Registrá cada decisión resuelta en `docs/specs` o `docs/plans`.
