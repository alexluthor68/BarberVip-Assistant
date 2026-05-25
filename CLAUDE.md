# BarberVip AI — Asistente Claude Code

Sistema de automatización completo para la barbería BarberVip construido en n8n.

---

## Contexto del Proyecto

Este proyecto gestiona dos cosas:

1. **Sistema de automatización n8n** — workflows activos para la barbería (agendamiento, recordatorios, seguimiento de clientes)
2. **Herramientas complementarias en Python** — scripts de soporte (reseñas Google, configuración local)

---

## Stack Tecnológico

| Herramienta | Detalle |
|---|---|
| **n8n** (self-hosted) | Motor de automatización — `https://whatsapp-n8n.3fnehl.easypanel.host` |
| **Evolution API** | Mensajería WhatsApp — instancia: `barberia-real` |
| **Google Calendar** | Disponibilidad y agendamiento de turnos |
| **Google Sheets** | Base de datos de citas — sheet: `Control Citas Barberia` |
| **MCP n8n** | Acceso directo a n8n desde Claude (configurado en `.mcp.json`) |

---

## Workflows en n8n

### Activos

| # | Nombre | ID | Función |
|---|---|---|---|
| 1 | Agente Recepcionista BarberVip | `I13HRTVFq1cgHAZS` | Bot WhatsApp 24/7 — agenda, cancela y reagenda turnos |
| 2 | BarberVip - [Tool] Calendar Operations | `7oySsiP2qjJsVAIF` | Sub-workflow de calendario (lo llama el Recepcionista internamente) |
| 3 | BarberVip - ALERTAS DE ERROR | `YlDm2uUdvgyVbc9O` | Notifica al admin por WhatsApp si falla cualquier workflow |
| 4 | BarberVip - RECORDATORIOS AUTOMATICOS | `JQ16eGbfadDtnZmb` | Envía WhatsApp 24h y 1h antes de cada turno |
| 5 | BarberVip - LIMPIEZA Y CIERRE DE CITAS | `WQxcwcGcITXKHuJQ` | 23:30 diario — cierra turnos del día y lanza seguimiento 3 días después |
| 6 | ONBOARDING AUTOMÁTICO | `hvpKaCtSqL72Ndnj` | Trigger: nueva fila en "Respuestas de formulario 1" → provisiona Sheet, instancia WA, 6 workflows clonados y configurados para la barbería nueva |
| 7 | Agente Email Scrapper | `X2S3AHq2PzHB6Bhk` | **INACTIVO** — Scraper Google Maps → extrae emails → Hoja 1. Desactivado para barberías (no exponen emails). Reservado para nichos futuros (clínicas, B2B). |
| 8 | Agente WA Scrapper | `jxvTYmxXX81gKPlW` | Scraper Google Maps → extrae teléfonos → WA Leads (filtro: 50–300 reseñas, 4.0+ rating) |
| 9 | Agente Email Icebreaker | `EXEhZGDZBdvVv7Yt` | Lee Hoja 1 Estado=Nuevo → genera email OpenAI → Gmail (CTA al Embudo) |
| 10 | Agente WA Icebreaker | `jmruO4u1SBe7MkDK` | Lee WA Leads Estado=Nuevo → genera msg OpenAI → Evolution API my-whatsapp (anti-spam 2-5 min) |
| 11 | Embudo Ventas WhatsApp | `PHts2pyN9QMQRUDf` | Webhook my-whatsapp → embudo de ventas → precios dinámicos por Nivel (Alto/Medio/Bajo) |
| 12 | Embudo Ventas - Seguimiento Automático | `29EOYBm3oAImdUw0` | Cada hora → followup 6h/24h a prospectos en Prospectos tab |

### Inactivo — activar manualmente después de pruebas reales

| # | Nombre | ID | Función |
|---|---|---|---|
| 13 | BarberVip - RECORDATORIO ASISTENCIA | `2tt82DLNgVuRNY3y` | 7:00 AM — confirma asistencia del día, marca posible no-asistencia |

---

## Configuración del Sistema

```
WhatsApp instancia:   barberia-real
Google Calendar ID:   2a97fa691a8caa4e65c85ab6576a80a72c5c3f49c3725d673bcf7da3206f3ee3@group.calendar.google.com
Google Sheet nombre:  Control Citas Barberia
Google Sheet ID:      1KkuYoD06Ye_24_PI2JBl3i8y5jAHTqllkHNEdZviYa0
Sheet pestaña:        Citas
Admin WhatsApp:       3204754309
Country code:         57
Bot Jana número:      573125857043 (instancia barberia-real)
Bot Jana nombre:      Jana
```

### Configuración Embudo Ventas

```
WhatsApp instancia Embudo:  my-whatsapp (573138084360)
API Key Evolution (global):  429683C4C977415CAAFCCE10F7D57E11
Sheet Leads nombre:         LEAD SCRAPING CONTROL
Sheet Leads ID:             1YBzPwJbKqeVb-XPGOocIP98TwPR6e8xvprMF4K594ds
Webhook Embudo URL:         https://whatsapp-n8n.3fnehl.easypanel.host/webhook/embudo-ventas
demo_link_completa:         https://youtu.be/z9rV1mLaI6g  (Demo-1 — usada en Embudo Ventas cuando el prospecto ya mostró interés)
demo_link_corta:            https://youtu.be/t6KyXQ3Ip6g  (Demo-2 "Small" — usada en Icebreaker para primer contacto en frío)
wa_contact_embudo:          https://wa.me/573138084360    (link directo al WA de prospección — incluido en Enviar Demo Link y followup 24h)
```

### Configuración Sistema de Prospección

```
Sheet LEAD SCRAPING CONTROL:  1YBzPwJbKqeVb-XPGOocIP98TwPR6e8xvprMF4K594ds
Pestaña leads email:          Hoja 1  (columnas: Web, Correo, Correo Icebreaker, Estado, Reseñas, Rating, Nivel)
Pestaña leads WA:             WA Leads  (columnas: Web, Telefono, Nombre, Estado, Mensaje WA, Fecha_Envio, Reseñas, Rating, Nivel)
Pestaña pipeline:             Prospectos  (columnas: ID, Telefono, Nombre, Estado, Nivel, Followup_6h, Followup_24h, Ultimo_Contacto, Fecha_Ingreso)
Instancia WA outbound:        my-whatsapp (573138084360)
Demo link YouTube:            https://youtu.be/z9rV1mLaI6g
Ciudades prospectar:          Bucaramanga, Floridablanca, Piedecuesta, Barrancabermeja
Rotación ciudad:              Manual — cambiar 'ciudad_actual' en Config Prospección c/3-4 días
Filtro calidad leads:         min 60 reseñas, max 300 reseñas, rating >= 4.3
Nivel Alto:                   150–300 reseñas → Setup $1.000.000 / Mant $180.000
Nivel Medio:                  80–149 reseñas → Setup $800.000 / Mant $150.000
Nivel Bajo:                   60–79 reseñas → Setup $600.000 / Mant $120.000
Nota filtro:                  Rango 60–300 captura barberías medianas. Excluye micro-negocios (<60) y cadenas grandes (>300) que ya tienen sistemas. Para ciudades pequeñas como Piedecuesta bajar min_resenas a 15 en Config Prospección de ambos scrapers.
Límite diario WA icebreaker:  20 mensajes/día, intervalo 2-5 min entre envíos
Límite diario email:          20 emails/día
```

### Estados del Embudo (Prospectos tab)

```
sin_contactar → esperando_respuesta (tras Enviar Breaker)
esperando_respuesta → esperando_calificacion (tras Switch Intención)
esperando_calificacion → [cierre manual] (Resp Si o No + Cierre)
```

### Instancias Evolution API

| Número | Instancia | Uso |
|---|---|---|
| 573125857043 | barberia-real | Bot Jana — Recepcionista BarberVip (inbound) |
| 573138084360 | my-whatsapp | Embudo Ventas (outbound prospección) |
| 573222416544 | pruebas-tests | Pruebas y desarrollo |

---

## Ciclo de Vida de Estados de Turno

```
Pendiente → Confirmada → Recordatorio Enviado → Posible No Asistencia → No Asistió
                                                                       ↘ Completada
Modificada (desde Confirmada o Pendiente — cuando se cambia fecha/hora/servicio)
Cancelada (en cualquier momento)
```

---

## Columnas del Google Sheet "Citas"

| Columna | Descripción |
|---|---|
| `ID` | Identificador único del turno |
| `Event_ID_Google` | ID del evento en Google Calendar |
| `Cliente_Nombre` | Nombre del cliente |
| `Cliente_Telefono` | Teléfono (sin código de país) |
| `Fecha_Cita` | Formato: `d/M/yyyy` |
| `Hora_Cita` | Formato: `H:mm` |
| `Servicio` | Tipo de servicio (corte, barba, corte+barba, etc.) |
| `Estado` | Estado actual del turno |
| `Notas` | Observaciones adicionales |
| `Recordatorio_24h` | Sin uso activo (columna heredada, no eliminar) |
| `Recordatorio_1h` | TRUE/FALSE — si ya se envió recordatorio de 1h |
| `Fecha_creacion` | Fecha en que se creó el turno |
| `Recordatorio_12h` | TRUE/FALSE — si ya se envió recordatorio de 12h |
| `Barbero_preferido` | Barbero asignado o preferido por el cliente |
| `Precio` | Precio del servicio |
| `Origen` | Canal por el que llegó la cita (WhatsApp, etc.) |
| `row_number` | Número de fila (gestionado automáticamente por n8n) |

### Protecciones del Sheet (aplicadas por el ONBOARDING)

El nodo `Configurar Sheet Citas` aplica estas protecciones automáticamente vía Google Sheets API al provisionar cada cliente nuevo:

| Rango | Tipo | Efecto |
|---|---|---|
| Fila 1 (encabezados) | Duro (`warningOnly: false`) | Nadie puede renombrar ni eliminar columnas |
| Filas 2-1000, columnas A-G | Duro (`warningOnly: false`) | Cliente no puede editar ID, Event_ID, Nombre, Teléfono, Fecha, Hora, Servicio |
| Filas 2-1000, columnas J-Q | Duro (`warningOnly: false`) | Cliente no puede editar Recordatorios, Fecha_creacion, Barbero, Precio, Origen, row_number |
| Columna H — `Estado` | Sin protección | Cliente puede editar libremente (dropdown con 8 estados) |
| Columna I — `Notas` | Sin protección | Cliente puede editar libremente (texto libre) |

**Efecto sobre eliminación de filas:** Al tener las columnas A-G y J-Q con bloqueo duro, Google Sheets impide borrar cualquier fila de datos — el cliente no puede eliminar citas accidentalmente.

**n8n no se ve afectado:** La cuenta OAuth que crea el sheet es propietaria y siempre puede escribir en todas las celdas, independientemente de las protecciones.

**Nota:** Estas protecciones aplican solo a sheets creados con el ONBOARDING desde el 18/05/2026. Sheets anteriores (incluido `Control Citas Barberia` de BarberVip) no tienen este bloqueo duro — solo el aviso suave original.

---

## Herramientas MCP Disponibles

El servidor MCP de n8n está configurado en `.mcp.json`. Permite acceso directo a n8n:

- `n8n_list_workflows` — listar todos los workflows
- `n8n_get_workflow` — obtener detalle de un workflow
- `n8n_create_workflow` — crear workflow nuevo
- `n8n_update_full_workflow` — actualizar workflow completo
- `n8n_update_partial_workflow` — actualizar parcialmente (activar, cambiar nodos, etc.)
- `n8n_delete_workflow` — eliminar workflow
- `n8n_executions` — ver historial de ejecuciones
- `n8n_health_check` — verificar conexión con n8n

---

## Reglas de Desarrollo en n8n

### Lenguaje en nodos Code
Usar siempre **JavaScript** en nodos Code dentro de n8n. Python daña las expresiones n8n al serializar.

### Patrón de referencia a Config
```js
// Siempre usar .first() — funciona en sub-ejecuciones (Wait, AI Agent)
$('Config Clinica').first().json.CAMPO
```

### Nodo Config Clinica
Cada workflow tiene un nodo `Config Clinica` (Code node) con todos los valores hardcodeados de BarberVip. Es el único lugar donde cambiar configuración.

### Error Workflow
Todos los workflows de BarberVip apuntan al Alertas de Error (`YlDm2uUdvgyVbc9O`) como `errorWorkflow` en sus settings.

### retryOnFail — no configurable via MCP
`retryOnFail`, `maxTries` y `waitBetweenTries` son propiedades raíz del nodo (nivel hermano de `parameters`), NO campos dentro de `parameters`. El MCP ignora silenciosamente estas claves en `updateNode`. Deben configurarse **manualmente** en la pestaña Settings de cada nodo en la UI de n8n.

### patchNodeField — encoding de strings JS
Al buscar código JS que contiene `'\n'` literal (ej: `].join('\n')`), la cadena de búsqueda en el JSON de la operación debe usar `\\n` (doble escape) para que después de decodificación JSON quede el backslash-n literal que existe en el código fuente JS:
```json
{ "find": "].join('\\n');", "replace": "...nuevo contenido...].join('\\n');" }
```
Si el find contiene caracteres Unicode como `á`, `é`, `ó` con tildes, puede fallar la búsqueda. Usar cadenas exclusivamente ASCII para los anchors de búsqueda.

---

## Bugs Conocidos y Soluciones (Lecciones Aprendidas)

### 1. toolWorkflow debe conectarse por `ai_tool`, no por `main`
**Síntoma:** El agente nunca llama a la herramienta. Las citas no se guardan en el Sheet aunque el bot dice que sí.
**Causa:** Un nodo de tipo `toolWorkflow` conectado al agente por `main` en lugar de `ai_tool` es invisible para el LLM.
**Solución:**
```json
{ "type": "removeConnection", "source": "Guardar Cita", "target": "Recepcionista Virtual", "sourceOutput": "main", "targetInput": "main" }
{ "type": "addConnection",    "source": "Guardar Cita", "target": "Recepcionista Virtual", "sourceOutput": "ai_tool", "targetInput": "ai_tool" }
```
**Afectados y corregidos:** `I13HRTVFq1cgHAZS` (Recepcionista BarberVip).

### 2. Simple Memory — session key permanente contamina conversaciones
**Síntoma:** Al iniciar un chat nuevo el bot ya sale con error ("no puedo completar la acción") heredado de la sesión anterior.
**Causa:** Session key fija (`_v9`) + ventana grande (20 mensajes) acumula errores de tool calls fallidas.
**Solución:**
```js
// sessionKey con reset horario — cada hora = contexto limpio
sessionKey: "={{ $json.phoneNumber + '_' + $now.toFormat('yyyyMMddHH') }}"
contextWindowLength: 8
```
**Afectados y corregidos:** `I13HRTVFq1cgHAZS` (Recepcionista BarberVip).

### 3. Google Sheets — "Column names were updated after node's setup"
**Síntoma:** El nodo Sheets falla con error de schema aunque las expresiones parezcan correctas.
**Causa:** El schema cacheado en el nodo tiene columnas que ya no existen en el Sheet real (ej. `Fecha_registro` renombrada a `Email`).
**Solución:** Actualizar `parameters.columns.value` y `parameters.columns.schema` para que coincidan exactamente con las columnas actuales del Sheet. No hay forma de "forzar re-detección" via API — hay que parchear el schema manualmente.
**Afectados y corregidos:** `GqevdYoY523JV7so` (BarberVip - [Tool] Guardar Cita), nodo "Registrar o Actualizar Cliente".

### 4. Google Drive node v3 — nodos de búsqueda son intratables, usar HTTP Request
**Síntoma:** El nodo "Buscar Carpeta Mes" devuelve errores variados (binary file, sin resultados, 0 items). Múltiples intentos de configuración fallaron.
**Causa raíz doble:**
1. Sin `operation` explícito, el nodo v3 defaultea a "upload" → error binary file.
2. Con `operation: "search"` y sin resultados, el nodo emite **0 items** → los nodos downstream NO se ejecutan (n8n los omite completamente), rompiendo el flujo silenciosamente.
**Solución definitiva:** Reemplazar los nodos Google Drive de búsqueda con **HTTP Request** que llama directamente a `GET https://www.googleapis.com/drive/v3/files`. Siempre retorna `{files: [...]}` (nunca 0 items), lo que permite al IF downstream evaluar correctamente.
```json
{
  "type": "n8n-nodes-base.httpRequest",
  "parameters": {
    "method": "GET",
    "url": "https://www.googleapis.com/drive/v3/files",
    "authentication": "predefinedCredentialType",
    "nodeCredentialType": "googleApi",
    "sendQuery": true,
    "queryParameters": {
      "parameters": [
        { "name": "q", "value": "={{ \"name = '\" + $('Preparar Contexto').first().json.month + \"' and mimeType = 'application/vnd.google-apps.folder' and '\" + $('Preparar Contexto').first().json.rootFolderId + \"' in parents and trashed = false\" }}" },
        { "name": "fields", "value": "files(id,name)" },
        { "name": "pageSize", "value": "1" }
      ]
    }
  },
  "credentials": { "googleDriveOAuth2Api": { "name": "Google Drive - Alexander Personal" } }
}
```
El IF downstream debe verificar `={{ ($json.files || []).length > 0 }}` y "Resolver ID Mes" debe extraer `$json.files[0].id` (si la carpeta ya existía) o `$json.id` (si fue recién creada por el nodo Drive create).
**⚠️ Credencial:** Usar siempre **OAuth2 Personal** ("Google Drive - Alexander Personal"), NO Service Account. La service account da error 403 en Drive del BACKUP DIARIO.
**Afectados y corregidos (2026-05-08 — testeado exitosamente):** `4uPZnf20IzPRD9dZ` (BACKUP DIARIO), nodos "Buscar Carpeta Mes" y "Buscar Carpetas Viejas".

### 5. n8n_update_partial_workflow — formato correcto de conexiones
**Nota técnica:** El MCP usa `source`/`target` (no `sourceNode`/`targetNode`). Remove y Add deben ir en el mismo batch para evitar "nodo desconectado".
```json
[
  { "type": "removeConnection", "source": "NodoA", "target": "NodoB", "sourceOutput": "main",    "targetInput": "main"    },
  { "type": "addConnection",    "source": "NodoA", "target": "NodoB", "sourceOutput": "ai_tool", "targetInput": "ai_tool" }
]
```

### 6. Evolution API 404 — instancia con tilde en el nombre

**Síntoma:** Peticiones a Evolution API fallan con 404 aunque la instancia exista.
**Causa:** El nombre `barbería-real` (con tilde) en la URL genera un 404. Evolution API no normaliza caracteres especiales.
**Solución:** En el nodo `Config Barberia`, normalizar el nombre antes de usarlo en la URL:

```js
whatsapp_instance: "barberia-real".normalize('NFD').replace(/[̀-ͯ]/g, '')
// resultado: "barberia-real" (sin tilde)
```

**Afectados y corregidos:** `I13HRTVFq1cgHAZS` (Recepcionista BarberVip).

### 7. Buscar Cliente — nodo devuelve todos los registros sin filtro

**Síntoma:** El agente identifica clientes incorrectamente o confunde conversaciones entre usuarios distintos.
**Causa:** El nodo Google Sheets "Buscar Cliente" no tenía `filtersUI` configurado, devolviendo toda la hoja. El LLM elegía el registro equivocado.
**Solución:** Agregar `filtersUI` con `lookupColumn: Telefono` y `lookupValue` igual al teléfono del webhook:

```js
filtersUI: { values: [{ lookupColumn: "Telefono", lookupValue: "={{ $('Preparar Datos').first().json.phoneNumber }}" }] }
```

**Afectados y corregidos:** `I13HRTVFq1cgHAZS` (Recepcionista BarberVip), nodo "Buscar Cliente".

### 8. Syntax error en nodo Code — newlines literales dentro de strings JS

**Síntoma:** El nodo `Preparar Sistema` falla con error de sintaxis al ejecutarse.
**Causa:** Al editar el código JS via MCP o API, se introducen saltos de línea literales dentro de strings entre comillas, que JavaScript no acepta.
**Solución:** Usar concatenación explícita en lugar de `\n` directo:

```js
// Incorrecto (genera syntax error):
const msg = "línea 1
línea 2";

// Correcto:
const msg = "línea 1" + String.fromCharCode(10) + "línea 2";
```

**Afectados y corregidos:** `I13HRTVFq1cgHAZS` (Recepcionista BarberVip), nodo "Preparar Sistema".

### 9. Bot loop entre instancias — número de admin sin filtrar

**Síntoma:** Dos bots se responden entre sí en bucle cuando el número de admin recibe una notificación automática (ej: alerta de error). El loop puede durar horas.
**Causa:** El nodo `Solo Chats Privados` filtraba `fromMe = false` y grupos (`@g.us`), pero no el número del admin. Si el admin tiene otro bot en su número personal, ese bot responde a la barbería y el Recepcionista lo procesa como cliente.
**Solución temporal (2026-05-11):** Se agregó `condition_no_admin` (5ª condición) al nodo `Solo Chats Privados` para filtrar `remoteJid notContains 3204754309`.
**Reversión (2026-05-13):** La condición se eliminó porque la instancia `barberia-test-mebuc-desan` (que corría en 3204754309) fue desactivada. Mantener el filtro bloqueaba al admin de usar el bot normalmente. Si en el futuro el admin vuelve a tener un bot en su número personal, hay que restaurar la condición.
**Afectados:** `I13HRTVFq1cgHAZS` (Recepcionista BarberVip), nodo "Solo Chats Privados".

### 10. IF V2 — `conditions.options` desaparece al agregar condiciones via MCP

**Síntoma:** El nodo IF falla con `Cannot read properties of undefined (reading 'caseSensitive')` al ejecutarse.
**Causa:** Al usar la operación `addCondition` del MCP para agregar condiciones a un nodo IF V2, el MCP reconstruye el objeto `conditions` sin incluir el campo `options` requerido internamente por n8n. El resultado es un objeto `conditions` sin `options`, que falla en runtime.
**Solución:** Nunca usar `addCondition` para IF V2. En su lugar, usar `updateNode` con `updates: {"parameters.conditions": {...}}` pasando el objeto completo con `options` incluido:
```json
{
  "options": {"caseSensitive": true, "leftValue": "", "typeValidation": "strict", "version": 2},
  "conditions": [...todas las condiciones...],
  "combinator": "and"
}
```
**Afectados y corregidos (2026-05-13):** `I13HRTVFq1cgHAZS` (Recepcionista BarberVip), nodo "Solo Chats Privados".

### 11. Evolution API 400 — AI Agent devuelve output vacío tras tool calls

**Síntoma:** El nodo `Enviar texto` falla con `400 - instance requires property "text"` después de que el agente ejecuta herramientas como `Registrar Cliente`.
**Causa:** El AI Agent (LangChain) ocasionalmente devuelve `output: ""` al finalizar una cadena de tool calls. La expresión `$json.guardrailsInput || $('Recepcionista Virtual').first().json.output` evalúa a cadena vacía, y Evolution API rechaza texto vacío.
**Solución en dos capas:**
1. Fallback en `messageText` del nodo `Enviar texto`:
```
={{ ($json.guardrailsInput || $('Recepcionista Virtual').first().json.output || '').toString().trim() || 'Disculpa, ocurrió un error procesando tu solicitud. Por favor, intenta de nuevo.' }}
```
2. Regla explícita en el prompt del sistema (`Preparar Sistema`) — sección `# REGLA CRITICA - RESPUESTA OBLIGATORIA` — que instruye al LLM a siempre generar texto tras cualquier tool call.
**Afectados y corregidos (2026-05-13):** `I13HRTVFq1cgHAZS` (Recepcionista BarberVip), nodo "Enviar texto" y "Preparar Sistema".

### 12. googleSheetsTrigger typeVersion inválido — nodo muestra "Instala este nodo"

**Síntoma:** El nodo `Nueva Respuesta Formulario` (trigger del ONBOARDING AUTOMÁTICO) muestra "Instala este nodo para usarlo" en la UI de n8n. No se puede acceder a Parámetros ni Ajustes desde el canvas.
**Causa:** El nodo fue creado con `typeVersion: 4` para `n8n-nodes-base.googleSheetsTrigger`, versión que n8n 2.53.0 no registra en su UI. El nodo funciona en runtime (el polling ejecuta y `staticData.lastIndexChecked` se actualiza), pero la UI no puede renderizarlo.
**Síntoma secundario:** Alerta de error 503 "Service unavailable" en el workflow — es un error transitorio de la API de Google durante el polling automático (cada minuto), no relacionado con el typeVersion. Generaba spam de hasta 16 mensajes WhatsApp al admin en una sola madrugada.
**Solución síntoma secundario — parte 1 (2026-05-20):** Se agregó nodo `Filtrar Errores Transitorios` (IF V2) en `YlDm2uUdvgyVbc9O` (ALERTAS DE ERROR) entre `Formatear Alerta` y `Enviar Alerta WhatsApp`. Condiciones AND con `caseSensitive: false`: `mensaje_alerta` notContains "unavailable" AND notContains "503". Rama `true` → envía alerta (errores reales). Rama `false` → sin conexión, ejecución termina silenciosamente.
**Problema residual:** Los errores a nivel trigger (donde `startedAt: null`) producían `errorMsg = "Sin mensaje de error"` porque `data.execution` es null en el payload del error trigger — el filtro de "unavailable" no los bloqueaba.
**Solución síntoma secundario — parte 2 (2026-05-22):** Se parcheó `Formatear Alerta` para que también lea `data.errorInfo?.primaryError?.message` y `data.errorInfo?.primaryError?.nodeName`. Ahora el error real ("Service unavailable") se extrae correctamente, el filtro existente lo bloquea, y el nodo muestra el nombre correcto ("Nueva Respuesta Formulario") en lugar de "Desconocido".
**Solución:** Cambiar `typeVersion` de `4` a `1` via MCP:
```json
{ "type": "updateNode", "name": "Nueva Respuesta Formulario", "updates": { "typeVersion": 1 } }
```
**Nota sobre el trigger:** El nodo mira directamente el sheet `"Respuestas de formulario 1"` (respuestas del Google Form). `DB_Agentes_IA_Barberia` es **destino** del onboarding, no su disparador.
**Nota sobre versión n8n:** La versión real del servidor es **2.53.0**. El "2.0.0" en los logs de error es el valor que el usuario ingresó en la encuesta de onboarding inicial — no refleja la versión real.
**Afectados y corregidos (2026-05-14):** `hvpKaCtSqL72Ndnj` (ONBOARDING BarberVip) y `g3RgkZIVg319v4rN` (ONBOARDING Clínica Dental).

### 13. addConnection MCP — `sourceOutputIndex` no funciona para output > 0

**Síntoma:** Al usar la operación `addConnection` del MCP con `sourceOutputIndex: 1` (para conectar la salida 1 de un `splitInBatches`), la conexión se crea igualmente en `main[0]` ignorando el índice especificado.
**Causa:** El parámetro `sourceOutputIndex` en `addConnection` del MCP no es respetado por la implementación. Siempre conecta en el output 0 sin importar el valor pasado.
**Solución:** Para conexiones en outputs con índice > 0, usar `n8n_update_full_workflow` con el objeto completo de `connections` donde el array `main` tiene arrays vacíos en los índices que no deben conectar:
```json
"Loop Prospectos": {
  "main": [
    [],
    [{"node": "Calcular Horas", "type": "main", "index": 0}]
  ]
}
```
El array vacío `[]` en `main[0]` indica "sin conexión en esta salida"; el nodo del batch activo va en `main[1]`.
**Afectados y corregidos (2026-05-17):** `29EOYBm3oAImdUw0` (Embudo Ventas - Seguimiento Automático), nodo "Loop Prospectos".

### 14. n8n_update_full_workflow — requiere el parámetro `name` obligatoriamente

**Síntoma:** Llamada a `n8n_update_full_workflow` falla con `"Invalid request: request/body must have required property 'name'"` aunque se pasen `nodes` y `connections` correctamente.
**Causa:** La API de n8n exige el campo `name` en el body del update full aunque no se quiera cambiar el nombre. El MCP no lo inyecta automáticamente.
**Solución:** Siempre incluir `name` con el nombre actual del workflow al llamar `n8n_update_full_workflow`:
```
n8n_update_full_workflow(id="...", name="Nombre Exacto Del Workflow", nodes=[...], connections={...})
```
**Afectados (2026-05-17):** Cualquier llamada a `n8n_update_full_workflow` sin `name`.

---

---

## Relación entre Workflows

```
Recepcionista WhatsApp
  └── llama internamente → [Tool] Calendar Operations
      (availability / create / update / delete en Google Calendar)

Ejecutar Cada Hora
  └── RECORDATORIOS AUTOMATICOS → lee Citas → envía WhatsApp 24h / 1h antes

23:30 Diario
  └── LIMPIEZA Y CIERRE
      ├── Brazo 1: marca estados finales (Completada / No Asistió)
      └── Brazo 2: espera 3 días → WhatsApp de seguimiento post-servicio

7:00 AM Diario (INACTIVO)
  └── RECORDATORIO ASISTENCIA → confirma asistencia → marca Posible No Asistencia

Cualquier fallo
  └── ALERTAS DE ERROR → WhatsApp al admin (3204754309)
```

---

## Cómo Trabajar con n8n desde Este Proyecto

1. Verificar conexión: pedir a Claude que ejecute `n8n_health_check`
2. Ver workflows activos: `n8n_list_workflows`
3. Antes de modificar un workflow: obtenerlo con `n8n_get_workflow` mode `full`
4. Para cambios pequeños: usar `n8n_update_partial_workflow` con operaciones específicas
5. Validar antes de crear: usar `n8n_validate_workflow` si hay dudas
6. Nunca editar workflows activos directamente — primero desactivar o hacer cambios parciales con cuidado

---

## Archivos del Proyecto

| Archivo | Función |
|---|---|
| `CLAUDE.md` | Este archivo — instrucciones permanentes para Claude |
| `CHECKLIST_INTERNO.md` | Lista técnica de verificación para activar/auditar un cliente |
| `CHECKLIST_CLIENTE.md` | Guía para el dueño del negocio — qué aportar y cómo usar el sistema |
| `errores_solucionados.md` | Log de errores del BACKUP DIARIO con soluciones aplicadas |
| `ESTADO_PROYECTO.md` | Estado actual del proyecto y pendientes |
| `reglas_negocio.md` | Reglas y políticas de la barbería |
| `resenas_google.md` | Gestión de reseñas Google |
| `config.py` | Configuración para scripts Python locales |
| `requirements.txt` | Dependencias Python del proyecto |
| `.mcp.json` | Credenciales del servidor MCP de n8n (no subir a git) |
