# CLAUDE.md — ULTRON

> Guía operativa para Claude Code en este repositorio.
> Idioma de trabajo: **español rioplatense** (voseo) en UI, mensajes, comentarios y docs.
> Identificadores de código (variables, funciones, clases, archivos): **inglés**.

---

## 1. Qué es este proyecto

**ULTRON** es una interfaz de asistencia personal. Funciona en dos modos:

| Modo                | Cuándo                                | Qué hace                                                        |
| ------------------- | ------------------------------------- | --------------------------------------------------------------- |
| **Local** (default) | API configurada                       | Tareas, notas locales, hora/fecha y comandos rápidos. red, LLM. |
| **Modelo**          | API compatible configurada en Ajustes | Todo lo anterior + respuestas generadas por un LLM.             |

Mensaje de bienvenida actual (no cambiar el sentido sin avisar):

> Hola. Soy ULTRON, tu interfaz de asistencia personal. Puedo organizar tareas, guardar notas locales, consultar la hora y ayudarte con comandos rápidos. En este momento estoy en modo local: para respuestas generadas por un modelo, configurá una API compatible en Ajustes.

**Principio rector:** el modo local tiene que ser 100 % útil por sí solo. La API es un extra, nunca un requisito.

---

## 2. Stack y estructura

> ⚠️ Si el stack real difiere, **actualizá esta sección primero** y avisame antes de refactorizar nada.

Supuesto por defecto: app web/desktop en TypeScript, persistencia local en el dispositivo.

```
ultron/
├── CLAUDE.md
├── README.md
├── package.json
├── src/
│   ├── core/
│   │   ├── commands/        # Parser + handlers de comandos rápidos
│   │   ├── tasks/           # Lógica de tareas (pura, sin UI)
│   │   ├── notes/           # Lógica de notas (pura, sin UI)
│   │   ├── clock/           # Hora/fecha (inyectable para tests)
│   │   └── mode/            # Resolución de modo local vs. modelo
│   ├── providers/
│   │   ├── LlmProvider.ts   # Interfaz común
│   │   └── openai-compat.ts # Cliente para APIs compatibles
│   ├── storage/             # Capa de persistencia local (adapter)
│   ├── settings/            # Ajustes y validación
│   └── ui/                  # Componentes y vistas
├── tests/
└── docs/
```

Regla de capas: `ui → core → storage/providers`. **`core` no importa de `ui`.**

---

## 3. Comandos de desarrollo

Ajustá a los scripts reales del `package.json`.

```bash
npm install          # dependencias
npm run dev          # servidor de desarrollo
npm run build        # build de producción
npm run test         # tests
npm run lint         # linter
npm run typecheck    # chequeo de tipos
```

**Antes de dar algo por terminado:** `typecheck`, `lint` y `test` en verde.

---

## 4. Funcionalidades y contratos

### 4.1 Tareas
- Campos: `id`, `title`, `done`, `createdAt`, `dueAt?`, `priority?` (`low|normal|high`).
- Operaciones: crear, listar (todas / pendientes / hechas), completar, reabrir, editar, borrar.
- Orden por defecto: pendientes primero, luego por `dueAt`, luego por `createdAt` descendente.

### 4.2 Notas locales
- Campos: `id`, `title?`, `body`, `createdAt`, `updatedAt`, `tags?`.
- Operaciones: crear, listar, buscar (texto simple, sin distinguir mayúsculas/acentos), editar, borrar.
- Las notas **nunca salen del dispositivo** salvo exportación explícita del usuario.

### 4.3 Hora y fecha
- Usa la zona horaria del sistema.
- Formato de salida: 24 h, `dd/mm/aaaa`. Ejemplo: `Miércoles 02/12/2026, 14:35`.
- La fuente de tiempo es una función inyectable (`clock.now()`), nunca `Date.now()` suelto en la lógica.

### 4.4 Comandos rápidos
Prefijo `/`. Todo comando devuelve un resultado y un mensaje legible.

| Comando                        | Acción                                  |
| ------------------------------ | --------------------------------------- |
| `/ayuda`                       | Lista de comandos                       |
| `/hora` · `/fecha`             | Hora y fecha actuales                   |
| `/tarea <texto>`               | Crea una tarea                          |
| `/tareas [pendientes\|hechas]` | Lista tareas                            |
| `/hecho <id>`                  | Completa una tarea                      |
| `/nota <texto>`                | Guarda una nota                         |
| `/notas [búsqueda]`            | Lista o busca notas                     |
| `/borrar <tarea\|nota> <id>`   | Elimina (pide confirmación)             |
| `/modo`                        | Muestra si estás en modo local o modelo |
| `/ajustes`                     | Abre Ajustes                            |

Reglas del parser:
1. Un comando desconocido responde: `No conozco ese comando. Probá /ayuda.`
2. Los argumentos faltantes responden con el uso correcto, no con un error técnico.
3. Agregar un comando = una entrada en el registro + su handler + sus tests. Nada más.

### 4.5 Modo modelo (API opcional)
- Interfaz única `LlmProvider` con `send(messages, options) → AsyncIterable<chunk>`.
- Configuración en Ajustes: `baseUrl`, `apiKey`, `model`.
- Si el mensaje empieza con `/`, **siempre** lo resuelve el parser local, nunca el modelo.
- Si el mensaje no es un comando y no hay API: responder con el texto del modo local e invitar a configurar Ajustes. No fingir inteligencia.
- Si la API falla (red, 401, 429, timeout): mostrar el error en lenguaje claro, mantener la conversación y **no perder el mensaje del usuario**.

---

## 5. Persistencia y datos

- Todo se guarda localmente a través de la capa `storage/` (adapter). La lógica de negocio no toca el almacenamiento directamente.
- Cada colección tiene `schemaVersion`. Cambios de formato requieren **migración** con test.
- Escrituras atómicas: si falla a mitad de camino, no se corrompe lo existente.
- Exportar/importar en JSON legible.

---

## 6. Seguridad y privacidad

- **La `apiKey` es un secreto.** No va al repo, no se loguea, no aparece en mensajes de error ni en exportaciones.
- Guardarla con el mecanismo más seguro de la plataforma (keychain/secure storage si existe); si no, avisar al usuario de la limitación.
- Sin telemetría ni llamadas de red en modo local. Cualquier request saliente debe ser iniciada por una acción del usuario con API configurada.
- Sanitizar todo contenido que venga del modelo antes de renderizarlo (sin HTML crudo, sin ejecutar código).
- No enviar al modelo más contexto del necesario. Las notas y tareas **no** se mandan salvo que el usuario lo pida explícitamente.
- No hardcodear URLs, claves ni nombres de modelo.

---

## 7. Convenciones de código

- TypeScript en modo `strict`. Prohibido `any` sin comentario que lo justifique.
- Funciones del `core` **puras y testeables**; los efectos van en los bordes.
- Nombres descriptivos; funciones cortas con una sola responsabilidad.
- Errores: tipados y con mensaje para el usuario separado del detalle técnico.
- Textos de UI en un único archivo de strings (`es-AR`), no dispersos en componentes.
- Comentarios: explicar el *por qué*, no el *qué*.
- Commits: Conventional Commits en español (`feat: agrega comando /nota`, `fix: corrige orden de tareas`).

### Tono de ULTRON
- Directo, breve, cordial. Voseo: *"Probá", "Configurá", "Tenés"*.
- Sin relleno, sin frases grandilocuentes, sin emojis salvo que el usuario los use.
- Siempre decir en qué modo se está cuando sea relevante para la respuesta.

---

## 8. Testing

- Tests unitarios obligatorios para: parser de comandos, tareas, notas, reloj, resolución de modo y migraciones.
- El proveedor LLM se testea con un mock; **nunca** llamar a una API real en tests.
- Un bug corregido = un test que lo reproduce primero.
- Casos borde mínimos: entrada vacía, texto larguísimo, caracteres especiales/acentos, ids inexistentes, almacenamiento vacío o corrupto.

---

## 9. Cómo quiero que trabajes (Claude Code)

1. **Leé antes de escribir.** Revisá los archivos relacionados y respetá el estilo existente.
2. **Planificá cambios no triviales.** Si toca más de 3 archivos o cambia una interfaz pública, explicá el plan en pocas líneas antes de ejecutar.
3. **Cambios chicos y enfocados.** Un objetivo por cambio; sin refactors colaterales no pedidos.
4. **No agregues dependencias** sin justificarlas y sin mi OK.
5. **No toques** `.env*`, credenciales ni archivos de configuración de CI/despliegue sin pedirlo.
6. **Verificá siempre:** corré `typecheck`, `lint` y `test` y reportá el resultado real, no lo que esperás que pase.
7. **Si algo es ambiguo**, hacé una sola pregunta concreta; si es de bajo riesgo, asumí lo más razonable y decime qué asumiste.
8. **Nunca borres datos de usuario** ni cambies formatos de almacenamiento sin migración.
9. Si encontrás un problema fuera del alcance de la tarea, anotalo al final; no lo arregles por tu cuenta.

### Definición de terminado
- [ ] Hace lo pedido y los casos borde están cubiertos
- [ ] Tests nuevos o actualizados, todos en verde
- [ ] `typecheck` y `lint` sin errores
- [ ] Textos en español rioplatense
- [ ] Sin secretos ni logs sensibles
- [ ] Docs actualizadas si cambió comportamiento visible

---

## 10. Hoja de ruta sugerida

1. **Núcleo local:** parser de comandos, tareas, notas, reloj, almacenamiento con adapter.
2. **Ajustes:** pantalla de configuración con validación de `baseUrl`/`apiKey`/`model` y botón de "probar conexión".
3. **Modo modelo:** `LlmProvider`, streaming, manejo de errores y cancelación.
4. **Calidad de vida:** recordatorios, exportar/importar, atajos de teclado, tema claro/oscuro.
5. **Pulido:** accesibilidad, rendimiento, empaquetado.

---

## 11. Decisiones abiertas (completá y borrá lo que no aplique)

- Plataforma objetivo: `____` (web / desktop / móvil)
- Framework de UI: `____`
- Almacenamiento local: `____` (IndexedDB / SQLite / archivos)
- Proveedor de API por defecto sugerido: `____`
- ¿Soporte multi-idioma a futuro? `____`
