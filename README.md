# ULTRON Assistant 2.5 — Multi-AI / Multi-Agent + Background Workers

ULTRON combina una interfaz web local, un backend Node.js, autenticación de cuenta propietaria, adaptadores para proveedores de IA, memoria persistente y una lista cerrada de herramientas locales. Incluye páginas separadas de registro, inicio de sesión y dashboard, además del workspace principal y el módulo de visión artificial facial.

## Capacidades

- **Modelos cloud:** OpenAI Responses API, Claude Messages API, Google Gemini `generateContent` y xAI Grok Chat Completions.
- **Modelos locales:** Ollama y LM Studio mediante endpoints compatibles con OpenAI.
- **Orquestación multiagente:** cuatro roles configurables (Arquitecto, Investigador, Desarrollador y Revisor), con ejecución paralela, secuencial o en Consejo con síntesis final. Cada agente puede usar un proveedor y modelo diferente. Resultados parciales se conservan cuando falla un proveedor.
- **Gateways adicionales:** endpoint personalizado compatible con `/v1/chat/completions` (por ejemplo, un gateway o router que el usuario administre).
- **Aplicaciones externas:** apertura confirmada de AionUI, Perplexity Comet y Google Chrome. Se puede indicar el ejecutable local en `.env`.
- **Tareas, memoria e historial:** CRUD completo de tareas y notas con persistencia JSON bajo `data/`; creación, edición, actualización de estado y eliminación desde la interfaz. La memoria no se adjunta al contexto del modelo salvo que se active la opción explícita en Configuración.
- **Background workers:** cola persistente para workflows multiagente, concurrencia configurable, trabajos inmediatos o diferidos, cancelación propagada al proveedor, reintento controlado, programaciones periódicas, pausa/reanudación y recuperación de ejecuciones interrumpidas.
- **Herramientas permitidas:** consulta de información general de Node/sistema/memoria y apertura de URLs HTTP(S) o de aplicaciones enumeradas. No existe un endpoint de shell arbitrario.
- **Visión artificial:** detección facial con webcam y comparación opcional con perfiles consentidos, procesada en el navegador mediante Human 3.3.6.
- **Voz:** dictado y lectura con las capacidades del navegador.
- **Autenticación local:** registro de la primera cuenta propietaria, login, logout, sesión mediante cookie `HttpOnly` y protección de páginas/API. La contraseña se deriva con `scrypt`; no se guarda en texto plano. Las sesiones se invalidan al reiniciar el backend.
- **Páginas:** `/login.html`, `/register.html`, `/dashboard.html`, `/background.html` y `/index.html`. La raíz redirige a registro inicial, login o dashboard según el estado de la sesión.

## Requisitos

- Node.js 20 o superior.
- Para webcam: navegador compatible con `getUserMedia` y acceso a `localhost` o HTTPS.
- Para modelos locales: Ollama o LM Studio ejecutándose por separado, con al menos un modelo descargado y cargado.
- Para proveedores cloud: una API key válida y un model ID admitido por la cuenta/proveedor.

## Inicio rápido

1. Extraé el proyecto en una carpeta local.
2. Copiá `.env.example` a `.env`.
3. Agregá únicamente las claves que vas a usar en `.env` (ver tabla siguiente).
4. Ejecutá `start-ultron.bat` en Windows o `./start-ultron.sh` en Linux/macOS/Termux para modo interactivo. Para dejarlo en segundo plano, usá los lanzadores de servicio indicados abajo.
5. Abrí `http://127.0.0.1:8765`.
6. En la primera ejecución se abre `/register.html`. Creá la cuenta propietaria una sola vez; las siguientes visitas requieren `/login.html`.
7. Desde `/dashboard.html`, abrí el asistente o **Background Control** en `/background.html`. Entrá en **Ecosistema IA** para ver proveedores y aplicaciones. En **Configuración**, elegí proveedor y model ID para el chat.
8. Presioná **Probar conexión** antes de conversar.
9. Abrí **Agentes**, asigná proveedor y modelo a al menos dos especialistas y ejecutá una misión. El modo Consejo realiza una llamada adicional de síntesis.

## Cuenta propietaria y acceso

- El primer registro crea una única cuenta propietaria para esta instalación. El registro se cierra después de crearla; no es un sistema multiusuario ni de aislamiento de datos por cuenta.
- La contraseña debe tener entre 12 y 256 caracteres. Se almacena un hash `scrypt` con salt aleatorio; la contraseña original no se persiste ni se devuelve por API.
- El login crea una sesión aleatoria de 12 horas en una cookie `HttpOnly`, `SameSite=Strict` y `Path=/`. En conexiones HTTPS agrega `Secure`; el servidor incluido escucha solo en `127.0.0.1` por HTTP local.
- Ocho intentos de inicio de sesión fallidos desde el mismo proceso local bloquean nuevos intentos de esa dirección durante 15 minutos.
- Las sesiones viven en memoria y se invalidan cuando se reinicia Node.js; después del reinicio hay que iniciar sesión otra vez.
- Los endpoints de trabajo (`/api/chat`, tareas, memoria, agentes, proveedores y herramientas) requieren una sesión válida. `/api/health` y `/api/auth/status` permanecen públicos para detectar el backend y mostrar el flujo inicial.
- La comprobación de `Origin` rechaza solicitudes de otros orígenes y la cookie `SameSite=Strict` reduce el riesgo CSRF. No expongas este servidor a una LAN o Internet ni lo uses como servicio multiusuario.
- Si necesitás cambiar la cuenta propietaria, detené ULTRON, hacé una copia de seguridad de `data/` y eliminá únicamente `data/users.json`; esto vuelve a habilitar el registro. La eliminación de `users.json` no borra memorias, tareas ni ejecuciones. También invalida el acceso; los archivos de datos siguen sin cifrado.

No abras el HTML con `file://`: el backend Node sirve el frontend y la webcam precisa un contexto seguro.

## Android 16 / Termux

Instalá Node.js desde Termux si todavía no está disponible:

```bash
pkg update
pkg install nodejs-lts
node --version
```

Copiá el proyecto a Termux, ejecutá `chmod +x start-ultron.sh` y luego `./start-ultron.sh`. Abrí `http://127.0.0.1:8765` en Chrome o en el navegador Android y autorizá la webcam. Este script inicia el backend Node completo; no hace falta usar el servidor estático de Python.

El backend detecta Termux y abre enlaces mediante intents Android (`am start`). Chrome usa `CHROME_PACKAGE` (predeterminado `com.android.chrome`). Para abrir Comet o AionUI como aplicaciones Android, primero confirmá el nombre de paquete instalado y configurá `COMET_PACKAGE` o `AIONUI_PACKAGE`. Sin ellos, ULTRON abre la página de Comet o el repositorio de AionUI en el navegador predeterminado. La construcción de intents se probó con procesos simulados, no en el dispositivo físico.


## Backend y procesos en segundo plano

ULTRON incluye un worker dentro del proceso Node.js y una cola JSON persistente. No necesita Redis, RabbitMQ ni dependencias npm externas para el modo local. La pantalla protegida `/background.html` permite crear trabajos, programar workflows y supervisar su estado.

### Tipos de trabajo

- `agent.workflow`: ejecuta un equipo de 2 a 4 agentes usando los proveedores y modelos elegidos.
- Trabajos inmediatos o diferidos con fecha ISO 8601, hasta 30 días en el futuro.
- Programaciones periódicas con intervalos entre 1 minuto y 30 días. Al reactivarlas, el siguiente disparo se calcula desde el momento de reanudación.

### Operación del worker

- Concurrencia predeterminada: 2 trabajos, configurable con `ULTRON_BACKGROUND_CONCURRENCY` (1 a 4).
- Los trabajos guardan estado, payload del workflow, resultado, error, fechas e intentos en `data/background-jobs.json`.
- Las programaciones se guardan en `data/background-schedules.json`. Se conservan hasta 500 trabajos y 100 programaciones.
- Los estados incluyen `queued`, `scheduled`, `running`, `cancelling`, `retrying`, `completed`, `partial`, `failed`, `cancelled` e `interrupted`.
- El reintento automático es opcional por trabajo (1 a 3 intentos), con espera exponencial de 1 s, 2 s y hasta 60 s. El valor predeterminado es 1 intento para evitar costes inesperados.
- Se puede cancelar un trabajo en espera o uno activo; la cancelación activa envía un `AbortSignal` al fetch del proveedor. Un proveedor que no respete la cancelación puede tardar en cerrar su solicitud.
- Si el proceso se reinicia mientras un trabajo estaba en `running` o `cancelling`, se marca `interrupted` y **no se vuelve a ejecutar automáticamente**, para no duplicar llamadas o cargos. Los trabajos en cola y los programados se conservan.
- Las programaciones periódicas no se solapan: si el trabajo anterior de esa programación sigue activo, se omite ese intervalo y se contabiliza en `skippedRuns`.

### Dejar ULTRON activo en segundo plano

**Linux / macOS / Termux**

```bash
chmod +x ultron-service.sh
./ultron-service.sh start
./ultron-service.sh status
./ultron-service.sh stop
./ultron-service.sh restart
```

El servicio guarda el PID en `data/ultron.pid` y los registros en `data/server.log`. En Termux usa `termux-wake-lock` cuando está instalado y libera el wake lock al detenerse. Android puede finalizar procesos por restricciones de batería; desactivá la optimización de batería para Termux si necesitás continuidad. El wake lock no garantiza que Android mantenga el proceso vivo ante cierres forzados o reinicios.

**Windows**

- `start-ultron-background.bat`: inicia Node en una ventana oculta y guarda PID/logs.
- `status-ultron-background.bat`: verifica el proceso y consulta `/api/health`.
- `stop-ultron-background.bat`: detiene únicamente el PID cuyo comando corresponde a `server/index.js`.

El cierre forzado en Windows puede dejar un trabajo activo como `interrupted`; el backend nunca lo repite automáticamente. Para uso continuo como servicio de producción en Windows se recomienda instalarlo como servicio administrado por el sistema y proteger esa instalación.

La cola es local a una sola instancia de ULTRON: no debe compartirse entre múltiples procesos Node ni exponerse a una LAN. No hay ejecución de shell arbitrario.

## Configuración de proveedores

| Proveedor             | Variables `.env`                                   | Endpoint predeterminado / formato                         |
| --------------------- | -------------------------------------------------- | --------------------------------------------------------- |
| OpenAI                | `OPENAI_API_KEY`, opcional `OPENAI_BASE_URL`       | `https://api.openai.com/v1/responses`                     |
| Claude                | `ANTHROPIC_API_KEY`, opcional `ANTHROPIC_BASE_URL` | `https://api.anthropic.com/v1/messages`                   |
| Gemini                | `GEMINI_API_KEY`, opcional `GEMINI_BASE_URL`       | `.../models/{model}:generateContent`                      |
| Grok                  | `XAI_API_KEY`, opcional `XAI_BASE_URL`             | `https://api.x.ai/v1/chat/completions`                    |
| Ollama                | opcional `OLLAMA_BASE_URL`                         | `http://127.0.0.1:11434/v1/chat/completions`              |
| LM Studio             | opcional `LMSTUDIO_BASE_URL`                       | `http://127.0.0.1:1234/v1/chat/completions`               |
| Gateway personalizado | `CUSTOM_API_BASE_URL`, opcional `CUSTOM_API_KEY`   | Base URL que termine en `/v1` o dirección raíz compatible |

Las claves de API se leen exclusivamente desde el backend. No las introduzcas en el HTML, chat, historial o campos del navegador. Si una clave se expuso públicamente, revocala en el proveedor y generá otra.

### Ollama

```bash
ollama serve
ollama launch claude | openai | gemini
ollama pull llama3.2
```

Elegí `Ollama (local)` en Configuración, presioná **Listar** y elegí el modelo disponible. La lista automática depende de que el servidor local esté activo.

### LM Studio

1. Abrí LM Studio.
2. Descargá y cargá un modelo compatible.
3. Iniciá el servidor local desde la sección de Developer/Local Server.
4. Usá la URL predeterminada `http://127.0.0.1:1234` o indicá otra en `LMSTUDIO_BASE_URL`.
5. En ULTRON seleccioná `LM Studio (local)` y presioná **Listar**.

### Gateway / router adicional

Para OpenRouter u otro servicio con API compatible, podés usar `openaiCompatible`:

```dotenv
CUSTOM_API_BASE_URL=https://TU-ENDPOINT-COMPATIBLE/v1
CUSTOM_API_KEY=tu_clave
```

Elegí `Gateway OpenAI-compatible` e ingresá el model ID que ofrece tu gateway. No se asume que todos los proveedores implementen exactamente las mismas funciones.

## Aplicaciones externas

ULTRON puede abrir aplicaciones con una confirmación del usuario. Rutas opcionales en `.env`:

```dotenv
CHROME_PATH=
AIONUI_EXECUTABLE=
AIONUI_URL=
COMET_EXECUTABLE=
CHROME_PACKAGE=com.android.chrome
COMET_PACKAGE=
AIONUI_PACKAGE=
```

- **Chrome:** se intenta localizar el ejecutable; `CHROME_PATH` permite indicar uno específico. En Termux se usa `CHROME_PACKAGE`; la acción abre una URL HTTP(S).
- **Comet:** se inicia `COMET_EXECUTABLE` o `COMET_PACKAGE`; si no está configurado, se abre su página oficial.
- **AionUI:** se inicia `AIONUI_EXECUTABLE` o `AIONUI_PACKAGE`; alternativamente se abre `AIONUI_URL` o el repositorio oficial.

Esta entrega no controla pestañas ni automatiza conversaciones dentro de Chrome o Comet, tampoco llama APIs privadas de AionUI. Para flujos de navegador se requiere un conector oficial y permisos separados. La aplicación externa conserva su propia autenticación, proveedores, sesiones y políticas.

## Herramientas del sistema y permisos

El backend solo escucha en `127.0.0.1`. Protege las API de trabajo mediante sesión local, limita a dos orquestaciones simultáneas y conserva las últimas 50 ejecuciones. La lista permitida está en `server/integrations.js`:

- `system.status`: lectura de versión Node, plataforma, arquitectura, hostname, memoria total/libre y uptime.
- `browser.open`: apertura de URL HTTP(S) en el navegador predeterminado.
- `app.openChrome`, `app.openComet`, `app.openAionUi`: acciones de apertura enumeradas.

La interfaz pide confirmación antes de abrir aplicaciones externas. No se ofrece `exec`, `eval`, PowerShell, CMD, Bash ni lectura arbitraria del sistema de archivos. No expongas el backend a la LAN ni a Internet. La autenticación es de una sola cuenta propietaria; no separa datos por usuario.

## API local

| Método            | Ruta                                    | Función                                                              |
| ----------------- | --------------------------------------- | -------------------------------------------------------------------- |
| `GET`             | `/api/health`                           | Estado y versión del backend                                         |
| `GET`             | `/api/auth/status`                      | Comprobar si existe la cuenta y si la sesión actual está autenticada |
| `POST`            | `/api/auth/register`                    | Crear la primera y única cuenta propietaria e iniciar sesión         |
| `POST`            | `/api/auth/login`                       | Validar credenciales e iniciar sesión                                |
| `GET`             | `/api/auth/me`                          | Obtener el perfil de la sesión actual                                |
| `POST`            | `/api/auth/logout`                      | Revocar la sesión actual y borrar la cookie                          |
| `GET`             | `/api/providers`                        | Catálogo sin secretos                                                |
| `GET`             | `/api/models?provider=ollama\|lmstudio` | Modelos locales disponibles                                          |
| `POST`            | `/api/chat`                             | Chat del modelo y persistencia de turnos                             |
| `POST`            | `/api/chat/test`                        | Prueba de proveedor sin guardar historial                            |
| `GET`             | `/api/agents/catalog`                   | Catálogo de roles sin credenciales                                   |
| `POST`            | `/api/agents/run`                       | Ejecutar equipo paralelo, secuencial o Consejo                       |
| `GET/DELETE`      | `/api/agents/runs`                      | Consultar o borrar historial multiagente                             |
| `GET`             | `/api/agents/runs/:id`                  | Consultar una ejecución                                              |
| `GET/POST/DELETE` | `/api/memories`                         | Consultar, guardar o borrar todas las notas                          |
| `PATCH/DELETE`    | `/api/memories/:id`                     | Editar o borrar una nota individual                                  |
| `GET/POST/DELETE` | `/api/tasks`                            | Consultar, crear o borrar tareas                                     |
| `PATCH/DELETE`    | `/api/tasks/:id`                        | Editar, completar o borrar una tarea                                 |
| `DELETE`          | `/api/tasks/completed`                  | Borrar tareas completadas                                            |
| `GET/DELETE`      | `/api/history`                          | Consultar o borrar historial                                         |
| `GET`             | `/api/tools`                            | Catálogo de herramientas permitidas                                  |
| `POST`            | `/api/tools/execute`                    | Ejecutar una acción permitida                                        |
| `GET`             | `/api/background/status`                | Estado del worker, cola y programaciones                             |
| `GET/POST`        | `/api/background/jobs`                  | Listar o encolar un workflow multiagente                             |
| `GET`             | `/api/background/jobs/:id`              | Consultar un trabajo                                                 |
| `POST`            | `/api/background/jobs/:id/cancel`       | Cancelar trabajo en espera o en curso                                |
| `POST`            | `/api/background/jobs/:id/retry`        | Reintentar trabajo fallido, parcial o interrumpido                   |
| `DELETE`          | `/api/background/jobs/:id`              | Eliminar trabajo terminal                                            |
| `GET/POST`        | `/api/background/schedules`             | Listar o crear programación periódica                                |
| `PATCH/DELETE`    | `/api/background/schedules/:id`         | Pausar/reanudar o eliminar programación                              |

El servidor solo publica `login.html`, `register.html`, `dashboard.html`, `background.html` e `index.html`; las páginas `dashboard.html`, `background.html` e `index.html` requieren sesión. No publica `.env`, `data/`, código del backend ni archivos de pruebas.

## Memoria y privacidad

- La memoria persistente se escribe en `data/memories.json`; las tareas, en `data/tasks.json`; el historial, en `data/history.json`; y las ejecuciones de agentes, en `data/agent-runs.json`.
- El almacenamiento usa escritura temporal y renombrado atómico. Los archivos creados en sistemas POSIX se escriben con permisos de archivo restrictivos.
- La opción **Usar memoria como contexto** viene desactivada. Al habilitarla, parte de las notas recientes se envía al proveedor configurado con cada solicitud. La sección **Agentes** tiene una casilla de consentimiento separada para adjuntar notas a una orquestación.
- Los proveedores cloud reciben el texto que se envía en la conversación; revisá sus condiciones de privacidad y retención.
- No uses `.env` compartido, sincronizado o versionado. `.env` está excluido por `.gitignore`.
- El servidor escucha solo en loopback, pero otros procesos bajo tu usuario pueden intentar acceder a él. Usalo en una cuenta y equipo de confianza.

## Módulo Face Detection / Face Recognition

- La cámara solo se solicita al pulsar **Iniciar webcam**.
- La detección y comparación se ejecutan en el navegador.
- El reconocimiento se activa manualmente. Registrar una persona exige confirmar consentimiento.
- Se guardan descriptores y alias en IndexedDB; no se guardan imágenes ni se envían fotogramas al modelo de chat.
- La plantilla biométrica no está cifrada por IndexedDB. Protegé el perfil del navegador y eliminá registros cuando dejen de ser necesarios.
- La similitud no es una probabilidad ni una prueba de identidad. No usar como único mecanismo de acceso ni para vigilar personas sin consentimiento.

## Pruebas

```bash
npm test
```

La batería usa `node:test` y simulaciones de red para verificar los contratos HTTP de los proveedores, los flujos multiagente y del backend; no consume créditos ni API keys reales. También comprueba persistencia, privacidad del contexto, lista permitida de herramientas, protección del frontend y características faciales. No demuestra conectividad real con cuentas cloud, instalación de AionUI/Comet, funcionamiento de GPU, webcam física ni automatización de pestañas.

## Estructura

```text
ultron-assistant/
├── index.html
├── login.html            # Inicio de sesión
├── register.html         # Registro único de cuenta propietaria
├── dashboard.html        # Dashboard protegido
├── background.html       # Cola de trabajos y programaciones
├── server/				  # Backend
│   ├── index.js          # API local, seguridad de loopback y rutas
│   ├── auth.js           # Hash scrypt, sesiones y cookies HttpOnly
│   ├── providers.js      # Adaptadores cloud/local
│   ├── agents.js         # Roles y orquestación multiagente
│   ├── background.js     # Cola persistente, worker y scheduler
│   ├── integrations.js   # Lista permitida de herramientas del SO
│   └── store.js          # Persistencia JSON atómica
├── tests/
│   ├── auth.test.js
│   ├── agents.test.js
│   ├── providers.test.js
│   ├── integrations.test.js
│   ├── server.test.js
│   ├── background.test.js
│   └── validate.js
├── .env.example
├── .gitignore
├── package.json
├── start-ultron.bat
├── abrir-ultron.bat
└── start-ultron.sh
```


`ULTRON_DATA_DIR` es opcional y permite guardar los datos persistentes en una ruta absoluta separada del código.
