# Guía de Activación — Tu Asistente Virtual BarberVip

Bienvenido. Este documento te explica qué necesitamos de tu parte para activar tu asistente virtual de WhatsApp, y cómo revisar que todo funciona correctamente una vez activo.

---

## Lo que necesitamos de ti

### 1. Número de WhatsApp dedicado para el bot

- Un número de WhatsApp que será el "teléfono del negocio" (puede ser una línea nueva o una SIM dedicada)
- Este número **no puede usarse simultáneamente en la app de WhatsApp en tu celular** — queda asignado exclusivamente al bot
- Si ya tienes un número de WhatsApp Business activo para tu barbería, ese funciona perfectamente

### 2. Acceso a Google Calendar

- Una cuenta de Google donde tengas un calendario para las citas de tu barbería
- Necesitamos que compartas ese calendario con nuestro correo técnico (te lo indicamos al momento de la activación)
- Permisos requeridos: **"Hacer cambios en eventos"**
- Si no tienes un calendario creado, lo creamos juntos en la activación

### 3. Lista de servicios y precios

Necesitamos la lista de servicios que ofreces para que el bot los conozca. Ejemplo:

| Servicio | Precio |
|---|---|
| Corte de cabello | $25.000 |
| Arreglo de barba | $15.000 |
| Corte + barba | $35.000 |
| Degradado | $28.000 |

Envíanos esta lista por WhatsApp o correo antes de la activación.

### 4. Horario de atención

- Días de la semana que atiendes (ej: lunes a sábado)
- Hora de apertura y cierre (ej: 9:00 AM – 7:00 PM)
- Días festivos o de descanso recurrentes

### 5. Nombre del barbero o barberos

- Si eres el único barbero: solo tu nombre
- Si tienes equipo: nombres de cada uno y si manejan disponibilidades separadas

### 6. Tu número personal de WhatsApp (para alertas)

- El número donde quieres recibir las notificaciones del sistema (errores, resúmenes, etc.)
- Este número **no** es el del bot — es tu celular personal o el del encargado del negocio

---

## Qué hace el asistente por ti

Una vez activado, el bot atiende automáticamente tu WhatsApp del negocio las 24 horas:

- **Agenda citas**: el cliente dice cuándo quiere y qué servicio, el bot verifica disponibilidad en tu calendario y confirma
- **Cancela o reagenda**: el cliente puede cambiar su cita enviando un mensaje, sin que tengas que intervenir
- **Recuerda a tus clientes**: envía un mensaje automático 12 horas y 1 hora antes de cada cita para reducir los "no shows"
- **Te avisa si algo falla**: si hay un error técnico, te llega un WhatsApp de alerta a tu número personal
- **Registra todo**: cada cita queda anotada en tu planilla de Google con fecha, hora, servicio, estado y precio

---

## Cómo revisar tu planilla de citas (Google Sheet)

Tu planilla es el registro central de todo lo que el bot hace. Puedes abrirla desde Google Drive en cualquier momento.

### Columnas principales que debes conocer

| Columna | Qué significa |
|---|---|
| `Cliente_Nombre` | Nombre que el cliente dio al chatear |
| `Cliente_Telefono` | Número de WhatsApp del cliente |
| `Fecha_Cita` | Fecha de la cita (formato: día/mes/año) |
| `Hora_Cita` | Hora de la cita (formato: H:MM) |
| `Servicio` | Tipo de servicio solicitado |
| `Estado` | Estado actual de la cita (ver tabla abajo) |
| `Barbero_preferido` | Barbero solicitado por el cliente |
| `Precio` | Precio registrado al agendar |
| `Notas` | Observaciones adicionales del cliente |

### Estados de las citas

| Estado | Qué significa |
|---|---|
| `Pendiente` | Cita agendada, aún no confirmada |
| `Confirmada` | Cita activa y confirmada |
| `Recordatorio Enviado` | Ya se le envió el recordatorio al cliente |
| `Completada` | El cliente asistió y fue atendido |
| `No Asistió` | El cliente no apareció a su cita |
| `Cancelada` | La cita fue cancelada (por el cliente o por ti) |
| `Modificada` | Se cambió la fecha, hora o servicio |

### Buenas prácticas para la planilla

- **No elimines filas** — el sistema usa los datos históricos para funcionar correctamente
- **No renombres las columnas** — los nombres deben quedar exactamente como están
- **Sí puedes agregar filtros** para ver solo las citas de hoy, de la semana, o por estado
- **Sí puedes agregar columnas nuevas al final** si necesitas registrar información adicional (no afecta el bot)

---

## Después de la activación — pasos que haces tú

1. **Escanear el código QR de WhatsApp**: te enviamos un enlace con el código QR que debes escanear desde tu celular (igual que WhatsApp Web) para conectar el número del bot. Solo se hace una vez.
2. **Compartir el calendario**: seguir el correo que te enviamos para dar acceso al calendario (2 clics).
3. **Prueba inicial**: te pedimos que envíes un mensaje de prueba al número del bot para confirmar que responde correctamente.

---

## Preguntas frecuentes

**¿El bot responde de noche y los fines de semana?**
Sí, el bot funciona 24/7. Sin embargo, solo agenda citas dentro de tu horario de atención configurado.

**¿Qué pasa si el cliente escribe algo que el bot no entiende?**
El bot tiene una opción de escalado — si no puede resolver la consulta, te envía una notificación para que atiendas personalmente.

**¿Puedo cambiar los precios o servicios después?**
Sí. Solo avísanos y actualizamos la configuración en menos de 24 horas.

**¿Puedo ver el historial de conversaciones?**
El historial de citas queda en tu planilla de Google. Las conversaciones de WhatsApp quedan en el historial normal de tu número.

**¿Qué pasa si el bot deja de funcionar?**
Recibes una alerta automática a tu WhatsApp personal. También puedes escribirnos directamente al soporte.

---

## Contacto de soporte

Para cualquier duda técnica o ajuste en la configuración, contáctanos por WhatsApp al número de soporte de la agencia.
