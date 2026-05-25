# Diseño: Sistema de Prospección y Embudo de Ventas BarberVip

**Fecha:** 2026-05-16  
**Estado:** Aprobado  
**Enfoque:** B — Implementación completa combinada

---

## 1. Objetivo

Interconectar los 6 workflows de prospección existentes en n8n usando `LEAD SCRAPING CONTROL` como base de datos central. El sistema captura barberías de alto potencial en Google Maps, las contacta por WhatsApp y email, y las pasa por un embudo de ventas hasta el cierre.

---

## 2. Workflows involucrados

| ID | Nombre | Estado actual |
|---|---|---|
| `X2S3AHq2PzHB6Bhk` | Agente Email Scrapper | Inactivo — requiere ajustes |
| `EXEhZGDZBdvVv7Yt` | Agente Email Icebreaker | Inactivo — requiere ajustes |
| `jxvTYmxXX81gKPlW` | Agente WA Scrapper | Inactivo — requiere ajustes |
| `jmruO4u1SBe7MkDK` | Agente WA Icebreaker | Inactivo — requiere ajustes |
| `PHts2pyN9QMQRUDf` | Embudo Ventas WhatsApp | Inactivo — requiere ajustes |
| `29EOYBm3oAImdUw0` | Seguimiento Automático | Inactivo — requiere ajustes |

---

## 3. Base de datos central

**Sheet:** `LEAD SCRAPING CONTROL`  
**ID:** `1YBzPwJbKqeVb-XPGOocIP98TwPR6e8xvprMF4K594ds`

### Pestaña `Hoja 1` (leads email)

| Columna | Descripción |
|---|---|
| `Web` | URL del sitio web del negocio |
| `Correo` | Email extraído del sitio |
| `CorreoIcebreaker` | Contenido del email enviado |
| `Estado` | `Nuevo` / `Contactado` |
| `Reseñas` | Número de reseñas en Google Maps |
| `Rating` | Calificación promedio (ej: 4.6) |
| `Nivel` | `Alto` (150+) / `Medio` (80–149) |

### Pestaña `WA Leads` (leads WhatsApp)

| Columna | Descripción |
|---|---|
| `Web` | URL del sitio web |
| `Telefono` | Número formateado con código de país |
| `Nombre` | Nombre del negocio |
| `Estado` | `Nuevo` / `Contactado` / `Sin WhatsApp` |
| `Mensaje WA` | Contenido del mensaje enviado |
| `Fecha_Envio` | Timestamp del envío |
| `Reseñas` | Número de reseñas en Google Maps |
| `Rating` | Calificación promedio |
| `Nivel` | `Alto` (150+) / `Medio` (80–149) |

### Pestaña `Prospectos` (pipeline activo)

| Columna | Descripción |
|---|---|
| `ID` | Identificador único |
| `Telefono` | Número del prospecto |
| `Nombre` | Nombre del negocio |
| `Estado` | Ver máquina de estados abajo |
| `Nivel` | Copiado desde WA Leads al crear |
| `Followup_6h` | `Enviado` / vacío |
| `Followup_24h` | `Enviado` / vacío |
| `Ultimo_Contacto` | Timestamp última interacción |
| `Fecha_Ingreso` | Fecha de creación del registro |

---

## 4. Máquina de estados

### WA Leads / Hoja 1
```
Nuevo → Contactado
Nuevo → Sin WhatsApp  (solo WA Leads, cuando falla el envío)
```

### Prospectos
```
Interesado → Demo enviada → Cierre
                          → No interesado
```

---

## 5. Filtro de calidad (ambos Scrapers)

Aplicado después del scraping de Google Maps, antes de guardar en Sheet.

**Reglas:**
- `user_ratings_total >= 80` Y `rating >= 4.0` → pasa
- Cualquier otro caso → descartar (vuelve al loop sin guardar)

**Cálculo de Nivel:**
```js
if (reviews >= 150) nivel = "Alto"
else if (reviews >= 80) nivel = "Medio"
```

---

## 6. Config nodes

### Config Prospección (Email Scrapper + WA Scrapper)

```js
ciudad_actual:  "Bucaramanga"   // cambiar manualmente cada 3-4 días
                                // opciones: Bucaramanga, Floridablanca,
                                //           Piedecuesta, Barrancabermeja
min_resenas:    80
min_rating:     4.0
resenas_alto:   150
sheets_id:      "1YBzPwJbKqeVb-XPGOocIP98TwPR6e8xvprMF4K594ds"
```

### Config Prospección (Icebreakers)

```js
max_por_dia:    20
intervalo_min:  120    // segundos
intervalo_max:  300    // segundos
demo_link:      "https://youtu.be/z9rV1mLaI6g"
sheets_id:      "1YBzPwJbKqeVb-XPGOocIP98TwPR6e8xvprMF4K594ds"
```

### Config Embudo (Embudo + Seguimiento)

```js
precio_setup_alto:   1300000
precio_mant_alto:    200000
precio_setup_medio:  900000
precio_mant_medio:   150000
demo_link:           "https://youtu.be/z9rV1mLaI6g"
instancia_wa:        "my-whatsapp"
sheets_id:           "1YBzPwJbKqeVb-XPGOocIP98TwPR6e8xvprMF4K594ds"
```

---

## 7. Arquitectura de cada workflow

### 7.1 Email Scrapper (`X2S3AHq2PzHB6Bhk`)

```
Schedule Trigger
→ Config Prospección
→ Scrapeo Google Maps (query: "barberias en {ciudad_actual}")
→ Split Out
→ Loop Over Items
  → Filtrar Calidad (reviews >= 80 AND rating >= 4.0)
    → Calcular Nivel
    → Extraer emails (HTTP Request al sitio web)
    → Deduplicar URLs
    → Deduplicar emails
    → Guardar en "Hoja 1" (Web, Correo, Reseñas, Rating, Nivel, Estado: "Nuevo")
    → vuelve al Loop
```

### 7.2 WA Scrapper (`jxvTYmxXX81gKPlW`)

```
Schedule Trigger
→ Config Prospección
→ Scrapeo Google Maps (query: "barberias en {ciudad_actual}")
→ Split Out
→ Loop Over Items
  → Filtrar Calidad (reviews >= 80 AND rating >= 4.0)
    → Filtrar Tiene Teléfono
    → Calcular Nivel
    → Formatear Teléfono
    → Deduplicar Teléfonos
    → Guardar en "WA Leads" (Web, Telefono, Nombre, Reseñas, Rating, Nivel, Estado: "Nuevo")
    → vuelve al Loop
```

### 7.3 Email Icebreaker (`EXEhZGDZBdvVv7Yt`)

```
Schedule Trigger
→ Config Prospección
→ Leer "Hoja 1" (filter: Estado = "Nuevo")
→ Filter Pendientes
→ Limitar 20 por Día
→ Loop Over Items
  → Scrape Company URL
  → Limpiar HTML
  → Agente OpenAI (generar email personalizado con CTA al Embudo WA)
  → Gmail (enviar)
  → Actualizar "Hoja 1":
      CorreoIcebreaker = mensaje generado
      Estado = "Contactado"
  → vuelve al Loop
```

**CTA en email:** incluye link `https://whatsapp-n8n.3fnehl.easypanel.host/webhook/embudo-ventas` con texto invitando a conocer la demo.

### 7.4 WA Icebreaker (`jmruO4u1SBe7MkDK`)

```
Schedule Trigger
→ Config Prospección
→ Leer "WA Leads" (filter: Estado = "Nuevo")
→ Filter Pendientes
→ Limitar 20 por Día   ← actualizar de 15 a 20
→ Loop Over Items
  → Preparar URL
  → Scrape Web
  → Limpiar HTML
  → Agente OpenAI (generar mensaje personalizado)
  → Wait aleatorio 120–300 segundos  ← anti-spam
  → Evolution API (instancia: my-whatsapp)
  → Verificar Envío
    Éxito →
      Actualizar "WA Leads":
        Mensaje WA = mensaje generado
        Fecha_Envio = timestamp actual
        Estado = "Contactado"
    Fallo → Marcar Estado = "Sin WhatsApp"
  → vuelve al Loop
```

### 7.5 Embudo Ventas WhatsApp (`PHts2pyN9QMQRUDf`)

```
Webhook Evolution API (inbound my-whatsapp)
→ Config Embudo
→ Filtro Entrada (ignorar mensajes propios, grupos)
→ Preparar Datos (extraer phoneNumber, texto)
→ Buscar Prospecto en "Prospectos" (por Telefono)
→ Es Prospecto Existente?
  No  → Crear Prospecto:
          ID = uuid, Telefono, Nombre
          Nivel = buscar en WA Leads por Telefono; si no está, buscar en Hoja 1 por Correo;
                  si no está en ninguna, default = "Medio"
          Estado = "Interesado", Fecha_Ingreso = hoy, Ultimo_Contacto = ahora
  Sí  → continúa
→ Switch Estado:
  "Interesado" →
      Enviar Demo: "https://youtu.be/z9rV1mLaI6g"
      Actualizar Estado = "Demo enviada", Ultimo_Contacto = ahora
  "Demo enviada" →
      Switch Intención (analizar texto del mensaje):
        Interés →
          Enviar "¿Te gustaría tener esto en tu barbería?"
          Actualizar Estado = "Calificación"
        Neutro → Enviar breaker de reenganche
  "Calificación" →
      Switch Calificación:
        Sí/Interés →
          Determinar precio por Nivel:
            Alto  → Setup $1.300.000 / Mantenimiento $200.000
            Medio → Setup $900.000  / Mantenimiento $150.000
          Enviar mensaje de cierre con precio
          Actualizar Estado = "Cierre", Ultimo_Contacto = ahora
        No →
          Enviar mensaje de objeción
          Actualizar Estado = "No interesado"
```

### 7.6 Seguimiento Automático (`29EOYBm3oAImdUw0`)

```
Cada Hora (Schedule Trigger)
→ Config Embudo
→ Leer "Prospectos" (Estado = "Interesado" O "Demo enviada")
→ Loop Prospectos
  → Calcular Horas (diferencia entre ahora y Ultimo_Contacto)
  → IF Followup 6h:
      horas >= 6 AND Followup_6h vacío →
        Enviar msg escasez por ciudad (Evolution API, my-whatsapp)
        Actualizar Prospectos: Followup_6h = "Enviado", Ultimo_Contacto = ahora
      else → IF Followup 24h
  → IF Followup 24h:
      horas >= 24 AND Followup_24h vacío →
        Enviar msg urgencia (Evolution API, my-whatsapp)
        Actualizar Prospectos: Followup_24h = "Enviado", Ultimo_Contacto = ahora
  → vuelve al Loop
```

---

## 8. Mensajes de seguimiento (variables editables en Config)

Los mensajes de gatillo de escasez hacen referencia a la ciudad. Ejemplos:

**Followup 6h:**
> "Hola [Nombre] 👋 Quería contarte que estamos implementando el asistente IA en barberías de [ciudad_actual] esta semana. Solo quedan 2 cupos disponibles. ¿Tienes 5 minutos para ver la demo?"

**Followup 24h:**
> "Hola [Nombre], último mensaje de mi parte. Si no es el momento indicado, no hay problema. Pero si cambias de opinión, aquí estaré. 🙌"

---

## 9. Anti-spam

| Control | Valor |
|---|---|
| Máximo WA por día | 20 (WA Icebreaker) |
| Máximo emails por día | 20 (Email Icebreaker) |
| Intervalo mínimo entre WA | 120 segundos |
| Intervalo máximo entre WA | 300 segundos (aleatorio) |
| Instancia WA de outbound | `my-whatsapp` (573138084360) — NO usar `barberia-real` |

---

## 10. Dependencias técnicas

- Credenciales Google Sheets: deben tener acceso a `LEAD SCRAPING CONTROL`
- Evolution API: instancia `my-whatsapp` activa y conectada
- OpenAI: credencial válida en ambos icebreakers
- Gmail: credencial OAuth válida en Email Icebreaker
- Google Maps API: key válida en ambos scrapers
