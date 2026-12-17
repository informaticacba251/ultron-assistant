# CLAUDE.md — ULTRON

> Guía operativa para Claude Code en este repositorio.
> Idioma de trabajo: **español rioplatense** (voseo) en UI, mensajes, comentarios y docs.
> Identificadores de código (variables, funciones, clases, archivos): **inglés**.
> Basado en el árbol real del proyecto. Lo que está marcado con ⚠️ es una inferencia: **verificalo contra el código antes de apoyarte en eso**.

---

## 1. Qué es este proyecto

**ULTRON** es una interfaz de asistencia personal con [[backend]] propio, memoria, agentes, herramientas y tareas en segundo plano. Funciona en dos modos:

| Modo                | Cuándo                                                            | Qué hace                                                       |
| ------------------- | ----------------------------------------------------------------- | -------------------------------------------------------------- |
| **Local** (default) | Sin API de modelo configurada                                     | Tareas, notas locales, hora/fecha y comandos rápidos. Sin LLM. |
| **Modelo**          | API compatible configurada en Ajustes (o modelo local vía Ollama) | Todo lo anterior + respuestas generadas por un LLM.            |

Mensaje de bienvenida actual (no cambiar el sentido sin avisar):

> Hola. Soy ULTRON, tu interfaz de asistencia personal. Puedo organizar tareas, guardar notas locales, consultar la hora y ayudarte con comandos rápidos. En este momento estoy en modo local: para respuestas generadas por un modelo, configurá una API compatible en Ajustes.

**Principio rector:** el modo local tiene que ser 100 % útil por sí solo. El modelo es un extra, nunca un requisito.

---

## 2. Mapa del repositorio

```
.
├── frontend/        # UI de ULTRON (organizada por features)
├── server/          # API y lógica de negocio de ULTRON
├── backend/         # ⚠️ ver sección 12 (¿vacío, legado o en transición?)
├── services/        # ⚠️ servicios auxiliares a nivel raíz
├── python/          # Scripts/servicios en Python
├── batch/           # Trabajos por lotes
├── skill/agent/     # Skills de agentes: multiagent/, subagent/
├── integrations/n8n # Flujos de automatización
├── redis/           # Configuración de Redis
├── config/          # Configuración compartida
├── data/            # DATOS DE RUNTIME: ollama/, openwebui/, postgres/
├── docs/            # plans/ (planes) y specs/ (especificaciones)
├── scripts/         # Scripts de utilidad del repo
├── tests/           # integration/ (tests de integración del conjunto)
├── public/          # Estáticos a nivel raíz
├── vendor/          # Código de terceros
└── freellmapi/      # Sub-proyecto grande: gateway de LLMs (ver 2.3)
```

### 2.1 `frontend/src`

```
app/  auth/  components/  hooks/  services/  styles/  types/
features/
  assistant/    chat y comandos rápidos (el corazón de ULTRON)
  tasks/        tareas
  memory/       memoria / notas
  agents/       gestión de agentes
  tools/        herramientas invocables
  vision/       entrada/análisis de imágenes
  background/   tareas en segundo plano
  dashboard/    panel de resumen
  integrations/ conexiones externas (n8n, APIs)
  settings/     Ajustes (API de modelo, preferencias)
  admin/        administración
  auth/         flujo de autenticación de la feature
```

Reglas:
- **Una feature = una carpeta autocontenida.** Una feature no importa de otra feature; lo compartido sube a `components/`, `hooks/`, `services/` o `types/`.
- Las llamadas HTTP/WebSocket viven en `services/`, nunca dentro de componentes.
- Los tipos que comparten UI y API se definen una sola vez en `types/`.

### 2.2 `server/`   #Backend

```
router/ → routes/ → middlewares/ → controllers/ → services/ → repositories/ → models/
                                        ↘ queue/    (trabajos en segundo plano)
                                        ↘ realtime/ (streaming / eventos en vivo)
db/migrations/
```

Reglas de capas (no saltearlas):
- **routes/router**: solo declaran endpoints y enganchan middlewares. Cero lógica.
- **controllers**: traducen HTTP ↔ servicios. Validan entrada, devuelven status correctos.
- **services**: lógica de negocio. No conocen `req`/`res`.
- **repositories**: único lugar con acceso a Postgres/Redis. Los servicios no escriben SQL.
- **models**: forma de los datos.
- **middlewares**: auth, validación, rate limiting, manejo de errores.
- **queue**: todo lo lento o diferible (≥ 1 s, reintentos, llamadas a modelos largas) va a la cola, no al request.
- **realtime**: streaming de respuestas del modelo y eventos de tareas.

### 2.3 `freellmapi/` — sub-proyecto aparte

Gateway/proxy de LLMs con su propio ecosistema: `server/` (providers, fallback, compresión, rutas, DB y migraciones propias), `client/` (UI con i18n), `cli/`, `desktop/` (app de escritorio con instalador), `shared/`, `docker/`, `docs/` (en, zh-cn), `examples/` y `.github/workflows`, `.claude/hooks`.

Reglas:
- ⚠️ Tratalo como **proyecto independiente**: tiene su propia DB, migraciones, tests y CI. **No mezcles sus migraciones con las de `server/db/migrations`.**
- Si existe un `CLAUDE.md` dentro de `freellmapi/`, **ese manda** para el trabajo dentro de esa carpeta.
- Respetá `freellmapi/.claude/hooks`: no los desactives ni los esquives.
- No toques `docs/zh-cn` ni `repo-assets/i18n` salvo pedido explícito.
- ULTRON lo consume como **proveedor de modelo** (API compatible); no importes código interno de `freellmapi/` desde `server/` ni `frontend/`. Se integra solo por HTTP.

### 2.4 Zonas intocables

| Ruta                                    | Por qué                                                              |
| --------------------------------------- | -------------------------------------------------------------------- |
| `data/` (ollama, openwebui, postgres)   | Datos de runtime y volúmenes. **Nunca** editar, borrar ni commitear. |
| `vendor/`                               | Terceros. No editar; si hace falta un cambio, proponelo aparte.      |
| `**/migrations/*` ya aplicadas          | Son append-only. Se corrige con una migración nueva.                 |
| `.env*`, claves, `config/` con secretos | No leer en voz alta, no loguear, no commitear.                       |

---

## 3. Infraestructura local

| Servicio   | Rol                           | Dónde vive         |
| ---------- | ----------------------------- | ------------------ |
| PostgreSQL | Persistencia principal        | `data/postgres`    |
| Redis      | Cola, caché, pub/sub          | `redis/`           |
| Ollama     | Modelos locales               | `data/ollama`      |
| Open WebUI | Interfaz alternativa a Ollama | `data/openwebui`   |
| n8n        | Automatizaciones              | `integrations/n8n` |

- Puertos, credenciales y orquestación: **leelos de `config/` y los compose/Docker del repo; no los inventes ni los hardcodees.**
- Antes de correr algo que dependa de un servicio, verificá que esté levantado.

---

## 4. Comandos de desarrollo

⚠️ No tengo los `package.json` ni los scripts reales. **No inventes comandos**: abrí el `package.json` (o el archivo de tareas correspondiente) de cada paquete y usá lo que figure ahí. Si falta un script, avisame en vez de crear uno silenciosamente.

| Paquete     | Dónde correr               | Qué buscar                                  |
| ----------- | -------------------------- | ------------------------------------------- |
| Frontend    | `frontend/`                | `dev`, `build`, `test`, `lint`, `typecheck` |
| Backend     | `server/`                  | `dev`, `start`, `test`, `lint`, migraciones |
| Python      | `python/`                  | `requirements`/`pyproject`, tests           |
| Integración | raíz o `tests/integration` | script de tests de integración              |
| freellmapi  | `freellmapi/*`             | scripts propios de cada subpaquete          |

**Antes de dar algo por terminado:** tipos, lint y tests del paquete tocado en verde. Si tocaste dos paquetes, corré los de ambos.

---

## 5. Funcionalidades y contratos

### 5.1 Comandos rápidos (`features/assistant`)
Prefijo `/`. Todo comando devuelve un resultado y un mensaje legible. Si el mensaje empieza con `/`, **siempre** lo resuelve el parser local, nunca el modelo.

| Comando                        | Acción                                 |
| ------------------------------ | -------------------------------------- |
| `/ayuda`                       | Lista de comandos                      |
| `/hora` · `/fecha`             | Hora y fecha actuales                  |
| `/tarea <texto>`               | Crea una tarea                         |
| `/tareas [pendientes\|hechas]` | Lista tareas                           |
| `/hecho <id>`                  | Completa una tarea                     |
| `/nota <texto>`                | Guarda una nota                        |
| `/notas [búsqueda]`            | Lista o busca notas                    |
| `/borrar <tarea\|nota> <id>`   | Elimina (pide confirmación)            |
| `/modo`                        | Indica si estás en modo local o modelo |
| `/ajustes`                     | Abre Ajustes                           |

1. Comando desconocido → `No conozco ese comando. Probá /ayuda.`
2. Argumentos faltantes → mostrar el uso correcto, no un error técnico.
3. Agregar un comando = una entrada en el registro + su handler + sus tests.

### 5.2 Tareas (`features/tasks` + `server`)
Campos: `id`, `title`, `done`, `createdAt`, `dueAt?`, `priority?` (`low|normal|high`). Orden por defecto: pendientes primero, luego `dueAt`, luego `createdAt` descendente.

### 5.3 Memoria y notas (`features/memory`)
Campos: `id`, `title?`, `body`, `createdAt`, `updatedAt`, `tags?`. Búsqueda sin distinguir mayúsculas ni acentos. **Nada de lo guardado se envía a un modelo salvo que el usuario lo pida.**

### 5.4 Hora y fecha
Zona horaria del sistema. Formato 24 h, `dd/mm/aaaa`. Ejemplo: `Miércoles 02/12/2026, 14:35`. La fuente de tiempo es una función inyectable (`clock.now()`); nunca `Date.now()` suelto en la lógica.

### 5.5 Agentes, herramientas y visión
- **Agentes** (`features/agents`, `skill/agent/{multiagent,subagent}`): cada agente tiene rol, límites y contrato de entrada/salida definidos. Un subagente hace **una** cosa; el multiagente solo orquesta.
- **Herramientas** (`features/tools`): toda herramienta declara nombre, parámetros validados y si es de solo lectura o con efectos. Las herramientas con efectos (escribir, borrar, enviar, ejecutar) **piden confirmación del usuario**.
- **Visión** (`features/vision`): las imágenes se procesan solo ante una acción explícita; no se envían a ninguna API sin que el usuario lo haya habilitado.

### 5.6 Segundo plano (`features/background`, `server/queue`, `batch/`)
Los trabajos son **idempotentes**, con reintentos acotados y estado visible (`pendiente | corriendo | ok | error`). Un trabajo fallido deja un error legible, no un silencio.

### 5.7 Autenticación y administración (`auth`, `features/admin`)
- Las rutas de `admin` exigen rol verificado **en el servidor**; ocultar un botón en la UI no cuenta como control de acceso.
- Sesiones/tokens: nunca en logs, nunca en la URL.

---

## 6. Resolución de modo y proveedores de modelo

Orden de resolución cuando el mensaje **no** es un comando:

1. ¿Hay proveedor configurado en Ajustes y responde? → **modo modelo**.
2. Si no → **modo local**: responder con el texto del modo local e invitar a configurar Ajustes. No fingir inteligencia.

Proveedores posibles (⚠️ confirmá cuál usa hoy el proyecto): modelo local vía **Ollama**, o una **API compatible** (por ejemplo el gateway `freellmapi`). Todos entran por **una sola interfaz** de proveedor en el servidor; la UI nunca habla directo con un modelo.

- Si la API falla (red, 401, 429, timeout): error claro, la conversación sigue, **el mensaje del usuario no se pierde**.
- Streaming por `server/realtime`; permitir cancelar.
- Nada de URLs, claves ni nombres de modelo hardcodeados: todo viene de configuración.

---

## 7. Base de datos y migraciones

- Cambios de esquema **solo** vía migración nueva en `server/db/migrations`. Nunca editar una ya aplicada.
- Cada migración: reversible cuando sea posible, con nombre que diga qué hace, y probada contra una base limpia.
- Solo los `repositories` hablan con la base. Cambios de formato de datos de usuario requieren migración **con test**.
- Antes de cualquier operación destructiva (`DROP`, `DELETE` masivo, `TRUNCATE`) **frená y pedime confirmación**.

---

## 8. Seguridad y privacidad

- Las **API keys son secretos**: no van al repo, no se loguean, no aparecen en errores, exportaciones ni respuestas del modelo.
- Sin telemetría. En modo local no hay requests salientes; cualquier salida a red debe nacer de una acción del usuario con proveedor configurado.
- Validar y sanear **toda** entrada (usuario, webhooks de n8n, salida del modelo). Nunca renderizar HTML crudo ni ejecutar código que venga de un modelo.
- Webhooks e integraciones (`integrations/n8n`): autenticados y con payload validado.
- Enviar al modelo el mínimo contexto necesario.
- Rate limiting en endpoints expuestos; CORS restrictivo.

---

## 9. Convenciones de código

- TypeScript `strict` en frontend y server. Prohibido `any` sin comentario que lo justifique. Python con type hints.
- Lógica de negocio **pura y testeable**; los efectos van en los bordes.
- Funciones cortas, una responsabilidad, nombres descriptivos.
- Errores tipados, con mensaje para el usuario separado del detalle técnico.
- Textos de UI centralizados (`es-AR`), no dispersos en componentes.
- Comentarios: el *por qué*, no el *qué*.
- Commits: Conventional Commits en español (`feat(assistant): agrega comando /nota`).

### Tono de ULTRON
Directo, breve, cordial. Voseo (*"Probá", "Configurá", "Tenés"*). Sin relleno ni frases grandilocuentes; sin emojis salvo que el usuario los use. Decir en qué modo está cuando sea relevante.

---

## 10. Testing

- **Unitarios** junto a cada capa; **integración** en `tests/integration`.
- Obligatorios para: parser de comandos, servicios de tareas/memoria, resolución de modo, repositories, migraciones y colas.
- Los proveedores de modelo se testean con **mock**; nunca llamar a una API real ni gastar tokens en tests.
- Un bug corregido = un test que lo reproduce primero.
- Casos borde mínimos: entrada vacía, texto larguísimo, acentos y caracteres especiales, ids inexistentes, base vacía, Redis caído, proveedor caído.
- No ejecutes tests que escriban sobre `data/` ni contra la base real: usá una base de test aislada.

---

## 11. Cómo quiero que trabajes (Claude Code)

1. **Leé antes de escribir.** Revisá archivos relacionados y respetá el estilo existente.
2. **Ubicá el cambio en su capa** (sección 2) antes de tocar nada. Si no sabés dónde va, preguntá.
3. **Planificá lo no trivial.** Si toca más de 3 archivos, cruza paquetes o cambia una interfaz pública, resumí el plan antes de ejecutar.
4. **Cambios chicos y enfocados.** Un objetivo por cambio; sin refactors colaterales.
5. **No agregues dependencias** sin justificarlas y sin mi OK.
6. **No toques** `data/`, `vendor/`, `.env*`, CI ni `freellmapi/.claude/hooks` sin pedido explícito.
7. **Verificá de verdad:** corré tipos, lint y tests y reportá el resultado real.
8. **Ambigüedad:** una sola pregunta concreta; si el riesgo es bajo, asumí lo razonable y decime qué asumiste.
9. **Nunca borres datos de usuario** ni cambies formatos sin migración.
10. Si ves un problema fuera de alcance, anotalo al final; no lo arregles por tu cuenta.
11. Si una tarea es grande, dividila en pasos y avisá al terminar cada uno.

### Definición de terminado
- [ ] Hace lo pedido y cubre los casos borde
- [ ] Respeta las capas y no toca zonas intocables
- [ ] Tests nuevos o actualizados, todos en verde
- [ ] Tipos y lint sin errores en cada paquete tocado
- [ ] Textos en español rioplatense
- [ ] Sin secretos ni logs sensibles
- [ ] Docs actualizadas (`docs/specs` o `docs/plans` si cambió el diseño)

---

## 12. Puntos a confirmar (⚠️)

Cosas que el árbol no resuelve. Hasta que las confirmes, **preguntá antes de asumir**:

1. **`backend/` o `server/`:** el árbol muestra `backend/` sin subcarpetas y `server/` con toda la estructura de capas. ¿`backend/` es legado, un esqueleto o el destino de una migración? Mientras tanto, el código nuevo va en `server/`.
2. **`services/` (raíz) o `server/services/`:** ¿qué va en cada uno? Por defecto, la lógica de negocio de la API va en `server/services/`.
3. **`freellmapi/`:** ¿es un clon vendorizado, un submódulo o un repo propio? Define si se puede modificar y cómo se versiona.
4. **`public/` raíz o `frontend/public`:** ¿cuál sirve los estáticos de ULTRON?
5. **Proveedor de modelo por defecto:** Ollama, `freellmapi` u otra API compatible.
6. **Rol de `python/` y `batch/`:** ¿qué procesos corren ahí y quién los dispara (cola, cron, n8n)?
7. **Plataforma y empaquetado:** ¿ULTRON es solo web o también va a escritorio (como el módulo `desktop` de freellmapi)?

---

## 13. Hoja de ruta sugerida

1. **Núcleo local:** parser de comandos, tareas, memoria, reloj, persistencia por repositories.
2. **Ajustes:** pantalla de configuración con validación y botón "probar conexión".
3. **Modo modelo:** interfaz de proveedor, streaming por `realtime`, errores y cancelación.
4. **Segundo plano:** cola, reintentos, estado visible; integración con n8n.
5. **Agentes y herramientas:** contratos, confirmación de acciones con efectos.
6. **Visión y dashboard.**
7. **Pulido:** accesibilidad, rendimiento, empaquetado, documentación en `docs/specs`.
