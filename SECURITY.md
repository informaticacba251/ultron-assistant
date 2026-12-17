# Política de seguridad

Gracias por ayudar a mantener ULTRON seguro. Esta política explica cómo reportar vulnerabilidades y qué podés esperar de nuestra parte.

## Versiones con soporte

| Versión | Soporte de seguridad |
|---------|----------------------|
| Última versión publicada (rama `main`) | ✅ |
| Versiones anteriores | ❌ Actualizá a la última |

Mientras el proyecto esté en `0.x`, solo se corrigen vulnerabilidades en la última versión.

## Cómo reportar una vulnerabilidad

**No abras un issue ni un pull request público.** Usá alguno de estos canales privados:

1. **GitHub → pestaña Security → "Report a vulnerability"** (reporte privado), o
2. Por correo a **`<TU-EMAIL-DE-SEGURIDAD>`** *(completá este dato antes de publicar el repo)*.

Incluí, en lo posible:

- Descripción del problema e impacto
- Pasos para reproducirlo (o una prueba de concepto mínima)
- Versión, commit y entorno afectados
- Componente: `frontend`, `server`, `python`, `integrations/n8n`, `freellmapi`, etc.
- Si ya lo compartiste con alguien más

No incluyas datos personales reales ni claves en el reporte.

## Qué podés esperar

| Etapa | Objetivo |
|-------|----------|
| Acuse de recibo | 3 días hábiles |
| Evaluación inicial y severidad | 7 días hábiles |
| Corrección de vulnerabilidades críticas/altas | lo antes posible, con prioridad sobre todo lo demás |
| Divulgación coordinada | una vez publicada la corrección, de común acuerdo con quien reportó |

Son objetivos de buena fe, no garantías contractuales. Te mantendremos al tanto del avance y, si querés, te damos crédito en el CHANGELOG.

## Alcance

**Dentro del alcance**
- Autenticación, sesiones y control de acceso (incluido el rol `admin`)
- Inyección (SQL, comandos, plantillas) y XSS
- Exposición de secretos, API keys o datos de usuario
- SSRF y redirecciones abiertas
- Debilidades en webhooks e integraciones (n8n)
- Ejecución de herramientas de agentes sin la confirmación requerida
- Fugas de memoria, notas o tareas hacia un modelo sin acción explícita del usuario
- Configuración insegura por defecto en Docker o `config/`

**Fuera del alcance**
- Vulnerabilidades en software de terceros sin un impacto específico en ULTRON (reportalas al proyecto original)
- Ataques que requieren acceso físico o una máquina ya comprometida
- Denegación de servicio por volumen masivo de tráfico
- Ingeniería social contra mantenedores o usuarios
- Reportes de scanners automáticos sin un impacto demostrado
- Comportamiento de un modelo de lenguaje sin consecuencia de seguridad concreta (por ejemplo, respuestas incorrectas)

## Riesgos propios de las aplicaciones con LLM

Nos interesan especialmente reportes sobre:

- **Inyección de instrucciones (prompt injection)** que logre ejecutar herramientas, filtrar datos o saltear confirmaciones.
- **Salida del modelo tratada como confiable**: renderizado de HTML, ejecución de código o llamadas a herramientas sin validar.
- **Exfiltración de contexto**: envío al proveedor de más datos de los necesarios.

## Principios de seguridad del proyecto

- Los secretos viven en variables de entorno; nunca en el repositorio ni en logs.
- Sin telemetría; en modo local no hay tráfico saliente.
- Las herramientas con efectos (escribir, borrar, enviar, ejecutar) piden confirmación explícita.
- El control de acceso se verifica en el servidor, no en la interfaz.
- Toda entrada (usuario, webhooks, salida del modelo) se valida y sanea.
- Las migraciones de base de datos son append-only.
- Dependencias auditadas de forma periódica.

## Recomendaciones para quien hospeda ULTRON

- Usá HTTPS y no expongas Postgres, Redis, Ollama, Open WebUI ni n8n directamente a Internet.
- Cambiá todas las credenciales por defecto antes de poner el servicio en uso.
- Generá un `JWT_SECRET` largo y aleatorio, y rotalo si sospechás filtración.
- Configurá `CORS_ORIGIN` con tu dominio real, nunca con `*`.
- Hacé backups cifrados de la base y probá restaurarlos.
- Mantené actualizados el sistema, Docker y las dependencias.
- Si se filtra una API key de modelo, **revocala de inmediato** en el proveedor y generá otra.

## Divulgación responsable y puerto seguro

Si actuás de buena fe, respetás la privacidad de los usuarios, evitás romper o degradar el servicio, no accedés a datos más allá de lo necesario para demostrar el problema y nos das un plazo razonable para corregirlo antes de divulgar, no vamos a iniciar acciones legales en tu contra por esa investigación.
