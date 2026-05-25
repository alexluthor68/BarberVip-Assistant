# CHECKLIST INTERNO — Activación y Verificación de Workflows BarberVip

Uso: ejecutar completo al activar un cliente nuevo via ONBOARDING, o al auditar un sistema existente.

---

## 0. Pre-requisitos (antes de activar cualquier workflow)

- [ ] Instancia Evolution API creada y conectada (QR escaneado, estado: `open`)
- [ ] Google Sheet de citas creado desde la plantilla y compartido con la service account (rol: Editor)
- [ ] Google Calendar compartido con la service account (rol: "Hacer cambios en eventos")
- [ ] `Calendar_ID` actualizado en la columna correspondiente de DB_Agentes_IA_Barberia
- [ ] `Sheets_ID` actualizado en DB_Agentes_IA_Barberia y en el nodo `Config Clinica` de cada workflow

---

## 1. Agente Recepcionista BarberVip

### Webhook Evolution API
- [ ] URL del webhook copiada del nodo `Webhook Evolution API` (modo Production)
- [ ] Webhook configurado en Evolution API → instancia del cliente → `messages.upsert`
- [ ] Test: enviar mensaje de WhatsApp y verificar que el webhook recibe el `body.event = messages.upsert`

### Filtros de entrada (nodo `Solo Chats Privados`)
- [ ] Condición `fromMe = false` presente
- [ ] Condición `remoteJid` no contiene `@g.us` (grupos bloqueados)
- [ ] Condición `remoteJid` no contiene el número de admin del cliente (anti-loop)
- [ ] Condición `event = messages.upsert` presente
- [ ] Condición `messageType` no vacío presente

### Simple Memory
- [ ] `sessionKey` usa formato dinámico: `{{ $json.phoneNumber + '_' + $now.toFormat('yyyyMMddHH') }}`
- [ ] `contextWindowLength` = 8 (no más — evita acumulación de errores)

### Conexión de herramientas al agente (via `ai_tool`, NO `main`)
- [ ] `Ver Disponibilidad Calendar` → conectado por `ai_tool`
- [ ] `Crear Cita Calendar` → conectado por `ai_tool`
- [ ] `Actualizar Cita Calendar` → conectado por `ai_tool`
- [ ] `Eliminar Cita Calendar` → conectado por `ai_tool`
- [ ] `Buscar Cita` → conectado por `ai_tool`
- [ ] `Buscar Cita por Nombre` → conectado por `ai_tool`
- [ ] `Buscar Cliente` → conectado por `ai_tool`
- [ ] `Registrar Cliente` → conectado por `ai_tool`
- [ ] `Guardar Cita` → conectado por `ai_tool`
- [ ] `Escalar a Humano` → conectado por `ai_tool`

### Config Barberia (nodo Code)
- [ ] `whatsapp_instance` = slug correcto de la instancia del cliente
- [ ] `sheets_id` = ID del Google Sheet del cliente
- [ ] `calendar_id` = ID del Google Calendar del cliente
- [ ] `admin_phone` = número del dueño con código de país (ej: `573204754309`)
- [ ] `barber_name` = nombre del barbero/negocio

### Error Workflow
- [ ] `errorWorkflow` en Settings apunta a `YlDm2uUdvgyVbc9O` (Alertas de Error)

---

## 2. BarberVip - [Tool] Calendar Operations

- [ ] Credencial Google Calendar activa y con scope `calendar.events`
- [ ] `Calendar_ID` correcto en nodo `Config Clinica`
- [ ] Probar cada operación: disponibilidad, crear, actualizar, eliminar
- [ ] Error Workflow configurado → `YlDm2uUdvgyVbc9O`

---

## 3. BarberVip - [Tool] Guardar Cita

> Este workflow es **compartido** entre todos los clientes. No se clona. Recibe `sheets_id` dinámico del Recepcionista.

- [ ] Schema de columnas en el nodo Sheets coincide exactamente con las columnas actuales del Sheet:
  `ID, Event_ID_Google, Cliente_Nombre, Cliente_Telefono, Fecha_Cita, Hora_Cita, Servicio, Estado, Notas, Recordatorio_24h, Recordatorio_1h, Fecha_creacion, Recordatorio_12h, Barbero_preferido, Precio, Origen, row_number`
- [ ] Si se agrega o renombra una columna en el Sheet → actualizar `parameters.columns.value` y `parameters.columns.schema` manualmente (n8n no re-detecta automáticamente)
- [ ] Error Workflow configurado → `YlDm2uUdvgyVbc9O`

---

## 4. BarberVip - RECORDATORIOS AUTOMÁTICOS

- [ ] Trigger: cada hora (Cron `0 * * * *`)
- [ ] Credencial Google Sheets activa
- [ ] Instancia WhatsApp del cliente correcta en `Config Clinica`
- [ ] Columnas `Recordatorio_12h` y `Recordatorio_1h` presentes en el Sheet (tipo: booleano/texto)
- [ ] Probar con una cita de prueba en estado `Confirmada` con fecha próxima
- [ ] Error Workflow configurado → `YlDm2uUdvgyVbc9O`

---

## 5. BarberVip - LIMPIEZA Y CIERRE DE CITAS

- [ ] Trigger: Cron `30 23 * * *` (23:30 diario)
- [ ] Brazo 1 (cierre del día): verifica estados `Confirmada` y `Recordatorio Enviado` → marca `Completada` o `No Asistió`
- [ ] Brazo 2 (seguimiento): espera 3 días → envía WhatsApp post-servicio
- [ ] Instancia WhatsApp correcta en `Config Clinica`
- [ ] Error Workflow configurado → `YlDm2uUdvgyVbc9O`

---

## 6. BarberVip - ALERTAS DE ERROR

- [ ] Sin trigger propio — solo es invocado como `errorWorkflow` por los demás
- [ ] Número de admin en el nodo de envío WhatsApp = número real del dueño del negocio (con código de país)
- [ ] Instancia de envío = `barberia-real` (o la instancia principal de la agencia)
- [ ] Verificar que TODOS los workflows del cliente tienen este workflow como `errorWorkflow` en Settings

---

## 7. BarberVip - RECORDATORIO ASISTENCIA

> **Mantener INACTIVO** hasta completar al menos 2 semanas de operación real con el cliente.

- [ ] Trigger: Cron `0 7 * * *` (7:00 AM diario)
- [ ] Credencial Google Sheets activa
- [ ] Instancia WhatsApp correcta en `Config Clinica`
- [ ] Error Workflow configurado → `YlDm2uUdvgyVbc9O`
- [ ] Activar solo tras confirmación del cliente de que el flujo principal funciona correctamente

---

## 8. Configuración de Retries (anti-errores DNS / red)

Aplicar en **todos los nodos HTTP Request y nodos de API externa** de cada workflow:

- [ ] `Retries` = 3
- [ ] `Wait Between Retries` = 5000 ms (5 segundos)
- [ ] Nodos prioritarios donde aplicar: peticiones a Evolution API, Google Calendar, Google Sheets, llamadas a sub-workflows vía HTTP

---

## 9. Verificación OAuth2 Google Drive (solo BACKUP DIARIO)

- [ ] Credencial usada: **OAuth2 Personal** ("Google Drive - Alexander Personal") — NO Service Account
- [ ] Si aparece error 403: regenerar token OAuth2 desde las credenciales de n8n
- [ ] Carpeta destino del backup existe en Drive y es accesible con la cuenta OAuth2

---

## 10. Verificación Airtable (solo BACKUP DIARIO)

- [ ] Personal Access Token tiene scopes: `data.records:read` + `data.records:write`
- [ ] Token tiene acceso explícito a la base `appA8qMQ1mypIgJPc`
- [ ] Columna `Estado` en Airtable tiene la opción `Éxito` definida (Single Select — con tilde)
- [ ] Si aparece error 422: verificar que la opción existe exactamente como `Éxito` en la configuración del campo

---

## 11. Prueba de humo final

- [ ] Enviar mensaje de WhatsApp al número del cliente → bot responde en menos de 10 segundos
- [ ] Agendar una cita de prueba completa: fecha, hora, servicio, barbero
- [ ] Verificar que aparece en Google Calendar (evento creado)
- [ ] Verificar que aparece en Google Sheet (fila nueva, estado `Pendiente`)
- [ ] Cancelar la cita de prueba → verificar estado `Cancelada` en Sheet y evento eliminado en Calendar
- [ ] Forzar un error (ej: desactivar credentials temporalmente) → verificar que llega alerta WhatsApp al admin
