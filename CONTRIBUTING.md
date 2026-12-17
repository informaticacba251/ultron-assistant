# Contribuyendo a ULTRON

¡Gracias por querer sumar! Esta guía te ayuda a que el proceso sea fluido para todos.

## Código de conducta

Respeto mutuo y comunicación directa. Ver [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## Antes de empezar

- **Vulnerabilidades:** no abras un issue; seguí [SECURITY.md](SECURITY.md).
- **Dudas generales:** revisá el [README](README.md) y `docs/` antes de preguntar.
- **Cambios grandes:** abrí un issue primero y esperá feedback antes de implementar.

## Reportar un bug

1. Buscá que no exista un issue abierto similar.
2. Abrí un issue con la plantilla **Bug Report**.
3. Incluí pasos para reproducir, resultado esperado vs. actual, y entorno (SO, versión de Node/Python, modo local o modelo).

## Proponer una funcionalidad

1. Abrí un issue con la plantilla **Feature Request**.
2. Explicá el problema que resuelve, no solo la solución.
3. Esperá feedback antes de escribir código.

## Proceso de contribución

### 1. Fork y rama

```bash
git clone https://github.com/informaticacba/<repo>.git
cd <repo>
git checkout -b feat/mi-cambio
```

Prefijos de rama: `feat/`, `fix/`, `docs/`, `refactor/`, `test/`, `chore/`.

### 2. Entorno

```bash
cp .env.example .env
```

Completá `.env` y seguí la sección de instalación del [README](README.md).

### 3. Hacer los cambios

- **Ubicá el cambio en su capa** (ver [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)): las rutas no tienen lógica, los servicios no escriben SQL, las features del frontend no se importan entre sí.
- Un commit por cambio lógico.
- Tests para todo código nuevo; un bug corregido lleva un test que lo reproduce.
- No agregues dependencias sin justificarlas en el PR.

### 4. Commits

[Conventional Commits](https://www.conventionalcommits.org/es/v1.0.0/) en español:

```
feat(assistant): agrega comando /nota
fix(tasks): corrige el orden de tareas con fecha
docs: actualiza la guía de instalación
```

Tipos: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `security`.

### 5. Pull Request

- Título: `feat(módulo): descripción corta`
- Descripción: qué cambia, por qué y cómo probarlo
- Enlazá el issue relacionado
- Capturas si hay cambios visuales
- Completá el checklist de la plantilla de PR

## Estándares de código

- TypeScript en modo `strict`; sin `any` injustificado. Python con type hints.
- Lógica de negocio pura y testeable; los efectos van en los bordes.
- Textos de interfaz en español rioplatense, centralizados en un único archivo de strings.
- Identificadores de código en inglés.
- Comentarios que expliquen el *por qué*, no el *qué*.

## Áreas con reglas especiales

| Ruta | Regla |
|------|-------|
| `data/` | Datos de runtime. Nunca se edita ni se commitea. |
| `vendor/` | Terceros. No se edita. |
| `*/migrations/` | Append-only: se corrige con una migración nueva. |
| `freellmapi/` | Sub-proyecto independiente con su propia DB, tests y CI. Sus cambios van aparte. |

## Revisión

- Se requiere al menos 1 aprobación.
- El CI debe pasar (tipos, lint y tests).
- No se mergean PRs propios sin revisión.

## Checklist de PR

- [ ] Tests escritos y pasando
- [ ] Tipos y lint sin errores
- [ ] Documentación actualizada
- [ ] `CHANGELOG.md` actualizado (sección *Unreleased*)
- [ ] Sin secretos ni datos personales en el código
- [ ] Issue relacionado enlazado
