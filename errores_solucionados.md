Log de Errores y Soluciones: Workflow Backup Diario
1. Error 403: Access Denied / Forbidden (Google Drive)
Causa: Intentamos usar una Service Account (Cuenta de Servicio) para subir archivos, pero Google Drive bloqueaba el acceso por falta de permisos de dominio o configuración de "Shared Drives".

Solución: Se migró la autenticación de Service Account a OAuth2 Personal. Esto permitió que n8n actuara directamente con tus permisos de usuario de Google, eliminando la restricción de acceso.

2. Error 403: Invalid Permissions / Forbidden (Airtable)
Causa: El Personal Access Token de Airtable no tenía los "Scopes" (permisos) necesarios para realizar acciones. Por defecto, muchos tokens se crean solo con lectura (data.records:read).

Solución: Se editaron los permisos del Token en el panel de desarrolladores de Airtable para incluir el scope data.records:write. También se aseguró que el token tuviera acceso explícito a la Base de datos correspondiente.

3. Error 422: Invalid Multiple Choice Options (Airtable)
Causa: n8n intentó enviar el texto "Éxito" a una columna de tipo Single Select en Airtable. Como la opción "Éxito" no existía en la lista predefinida de la columna, Airtable rechazó el registro.

Solución: Se añadió manualmente la opción "Éxito" (exactamente con esa ortografía y tilde) en la configuración del campo en Airtable. Alternativamente, se puede cambiar el tipo de campo a Single line text.

4. Error de Sintaxis: Comilla Faltante en JSON (n8n)
Causa: En el nodo "Registrar Airtable", la estructura del JSON tenía un error de puntuación: 'Nombre del Archivo: .... Faltaba la comilla de cierre antes de los dos puntos (:), lo que hacía que Airtable no reconociera el nombre de la columna.

Solución: Se corrigió la sintaxis a: 'Nombre del Archivo': .... Esto permitió que los nombres de los flujos se inyectaran correctamente en la columna.

5. Datos Vacíos: Referencia de Nodo Incorrecta
Causa: Se intentó usar $json.name desde un nodo que no entregaba esa propiedad, o se intentó usar el id pensando que era el nombre. Esto resultaba en filas de Airtable con la columna de nombre vacía.

Solución: Se cambió la referencia dinámica para apuntar al nodo Preparar Items Loop usando la propiedad workflow_name, que es la fuente más fiable para el nombre original del flujo.

6. Error de Lógica: El flujo se detiene en "Buscar Carpetas Viejas"
Causa: El nodo no devolvía datos y el flujo no continuaba.

Explicación/Solución: Se identificó que no es un error, sino un comportamiento esperado. Al no haber carpetas con más de 30 días de antigüedad, el nodo no tiene resultados que pasar al siguiente paso, por lo que el proceso de "limpieza" termina correctamente al no haber nada que limpiar.

Error EAI_AGAIN / DNS Failure (9/5/2026): El backup falló porque el servidor no pudo resolver la URL de la API. Solución: Se activaron 3 reintentos automáticos (Retries) en el nodo de petición HTTP para manejar fallas temporales de red.

Error 500 Internal Error - Google Drive (12/05/2026):

Problema: El nodo 'Buscar Carpetas Viejas1' falló por un error interno del servidor de Google durante la fase de limpieza.

Solución: Se activó la opción 'Execute Once' para evitar peticiones redundantes y se configuraron 3 reintentos automáticos para manejar inestabilidades temporales de la API de Google.

Error 503 Service Unavailable - Google Sheets API (12/05/2026):

Workflow: 10 - BarberVip - RECORDATORIOS AUTOMATICOS
Nodo: Leer Citas
Hora: 1:03:57 PM

Causa: La API de Google Sheets devolvió un error 503 UNAVAILABLE transitorio. No fue un bug en el código ni en la configuración — fue una interrupción momentánea del lado de Google.

Solución: Se habilitó retryOnFail en los 3 nodos Google Sheets del workflow (Leer Citas, Marcar Recordatorio Enviado, Marcar Recordatorio 12h) con 3 intentos y 5 segundos de espera entre intentos. Si Google se recupera dentro de ese lapso, el workflow continúa sin disparar alerta.

Nota técnica: retryOnFail, maxTries y waitBetweenTries son propiedades raíz del nodo (no parameters.*). El MCP no puede configurarlas via updateNode — deben activarse manualmente en la pestaña Settings de cada nodo en la UI de n8n.

Error 400 Bad Request - Evolution API "instance requires property text" (13/05/2026):

Workflow: 10 - Agente Recepcionista BarberVip
Nodo: Enviar texto
Contexto: El bot Jana completó el registro de un cliente nuevo (llamó Registrar Cliente exitosamente) pero al intentar enviar la respuesta de confirmación, Evolution API rechazó la petición.

Causa: El AI Agent (LangChain) ocasionalmente devuelve un output de texto vacío ("") después de completar una cadena de tool calls. El nodo "Enviar texto" usaba la expresión $json.guardrailsInput || $('Recepcionista Virtual').first().json.output — ambas vacías → el campo text llegó nulo a Evolution API → error 400.

Solución en dos capas:
1. Fallback en messageText: se actualizó la expresión a:
   ($json.guardrailsInput || $('Recepcionista Virtual').first().json.output || '').toString().trim() || 'Disculpa, ocurrió un error procesando tu solicitud. Por favor, intenta de nuevo.'
   Esto evita el crash aunque el AI output esté vacío.

2. Regla en el prompt del sistema (Preparar Sistema): se añadió al array systemMessage la sección "REGLA CRITICA - RESPUESTA OBLIGATORIA" que instruye al LLM a siempre terminar con texto tras cualquier tool call. Patch aplicado via patchNodeField buscando ].join('\\n'); (con \\n escapado para coincidir con el literal JS).

---

Error 503 + "Instala este nodo" — googleSheetsTrigger typeVersion inválido (14/05/2026):

Workflows afectados: 00 - [CORE] BarberVip - ONBOARDING AUTOMÁTICO (`hvpKaCtSqL72Ndnj`) y Clínica Dental - ONBOARDING AUTOMÁTICO (`g3RgkZIVg319v4rN`)
Nodo: Nueva Respuesta Formulario
Hora alerta: 10:41:06 AM

Problema 1 — Alerta 503:
Se recibió alerta "Service unavailable" del workflow ONBOARDING. El nodo `Nueva Respuesta Formulario` (googleSheetsTrigger) realiza polling automático a Google Sheets cada minuto. En ese momento Google devolvió un 503 transitorio. Como falló durante el polling (no durante una ejecución activa), el ALERTAS recibió Ejecución: N/A y Nodo: Desconocido. No requirió acción — error transitorio sin datos perdidos.

Problema 2 — "Instala este nodo para usarlo":
Al inspeccionar el nodo en la UI de n8n, el panel de Parámetros y Ajustes no aparecía. El mismo problema afectaba a ambos workflows ONBOARDING. El nodo era funcional en runtime (polling ejecutaba y `staticData.lastIndexChecked` se actualizaba), pero la UI no podía renderizarlo.

Causa: El nodo fue creado con `typeVersion: 4` para `n8n-nodes-base.googleSheetsTrigger`. n8n 2.53.0 no registra esa versión en su UI — typeVersion inválido generado por Claude Code al crear el workflow original en el proyecto de la Clínica Dental.

Solución: Se cambió `typeVersion` de `4` a `1` via MCP en ambos workflows simultáneamente:
  { "type": "updateNode", "name": "Nueva Respuesta Formulario", "updates": { "typeVersion": 1 } }

Notas técnicas adicionales:
- Versión real de n8n: 2.53.0 (el "2.0.0" en personalization_survey es solo el valor ingresado en el onboarding del usuario, no la versión del servidor).
- El trigger mira el sheet "Respuestas de formulario 1" directamente (respuestas del Google Form). DB_Agentes_IA_Barberia es destino del onboarding, no su disparador.

Error en Guardrails1 / OpenAI API (15/05/2026):

Problema: Error interno de OpenAI durante una DEMO en vivo ("The service was not able to process your request").

Causa: Inestabilidad temporal en los servidores de OpenAI.

Acción tomada: Se activaron reintentos automáticos (Retries) en el nodo para que el bot persista en la validación antes de disparar la alerta de error.