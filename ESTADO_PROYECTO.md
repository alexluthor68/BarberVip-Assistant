# BarberVip AI - Sistema de Agendamiento Inteligente

**Última actualización:** 2026-04-24

---

## Estado General

El workflow **Agente Recepcionista BarberVip** (`I13HRTVFq1cgHAZS`) está en **fase de pruebas finales** en n8n (EasyPanel). El agente responde por WhatsApp, gestiona citas en Google Calendar y registra clientes y citas en Google Sheets.

---

## Completado

- [x] Workflow n8n principal activo: `Agente Recepcionista BarberVip`
- [x] Sub-workflow de calendario activo: `BarberVip - [Tool] Calendar Operations`
- [x] Conexión WhatsApp vía Evolution API (instancia `barberia-real`)
- [x] Nodos de Google Sheets conectados a la hoja **CONTROL CITAS BARBERIA**
  - Pestaña `Clientes`: registro de clientes con teléfono, nombre, email
  - Pestaña `Citas`: 16 columnas (ID, Event_ID_Google, Cliente_Nombre, Cliente_Telefono, Fecha_Cita, Hora_Cita, Servicio, Estado, Notas, Recordatorio_24h, Recordatorio_1h, Fecha_creacion, Recordatorio_12h, Barbero_preferido, Precio, Origen)
- [x] Google Calendar integrado con Service Account (sin errores OAuth2)
- [x] Flujo de 8 pasos en prompt del sistema para agendar citas correctamente
- [x] Filtro por teléfono en `Buscar Cliente` (evita confusión entre clientes)
- [x] Protección anti-duplicados en `Guardar Cita` y `Crear Cita Calendar`

---

## Pendiente / En revisión

- [ ] Probar reagendamiento de citas (Alejandro reportó que el bot no respondió a las 6:10pm — fue por syntax error en Preparar Sistema, ya corregido)
- [ ] Verificar que el bot maneja correctamente clientes nuevos vs. existentes en prueba real
- [ ] Migrar nodo `Leer DB Agentes` de OAuth2 a Service Account (actualmente funcional pero con credencial dental)
- [ ] Configurar recordatorios automáticos 1h y 12h antes de la cita

---

## Arquitectura

| Componente | Detalle |
| :--- | :--- |
| n8n | EasyPanel — `https://whatsapp-n8n.3fnehl.easypanel.host` |
| WhatsApp | Evolution API, instancia `barberia-real` |
| Base de datos | Google Sheets (`CONTROL CITAS BARBERIA`) |
| Calendario | Google Calendar vía Service Account |
| LLM | OpenAI (modelo configurado en nodo AI Agent) |

---

## Archivos de referencia

- [reglas_negocio.md](reglas_negocio.md) — Horarios, precios y políticas de citas
- [claudememory.md](claudememory.md) — IDs, credenciales y errores resueltos
