# Sistema de Prospección y Embudo BarberVip — Plan de Implementación

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Conectar los 6 workflows de prospección de n8n a través del Sheet central `LEAD SCRAPING CONTROL`, añadir filtro de calidad por reseñas/rating, control anti-spam, precios dinámicos por nivel y seguimiento automatizado.

**Architecture:** Cada workflow se actualiza vía MCP (n8n_update_partial_workflow / n8n_update_full_workflow). Los scrapers añaden nodos de filtro de calidad nuevos. Los icebreakers, embudo y seguimiento reciben actualizaciones de parámetros en nodos existentes. El Sheet actúa como base de datos central compartida.

**Tech Stack:** n8n MCP (n8n_get_workflow, n8n_update_partial_workflow, n8n_update_full_workflow), Google Sheets API (dentro de n8n), Evolution API (instancia my-whatsapp), OpenAI GPT-4o, Gmail OAuth.

**Spec de referencia:** `docs/superpowers/specs/2026-05-16-prospeccion-embudo-design.md`

---

## IDs de Workflows

| Workflow | ID |
|---|---|
| Email Scrapper | `X2S3AHq2PzHB6Bhk` |
| Email Icebreaker | `EXEhZGDZBdvVv7Yt` |
| WA Scrapper | `jxvTYmxXX81gKPlW` |
| WA Icebreaker | `jmruO4u1SBe7MkDK` |
| Embudo WhatsApp | `PHts2pyN9QMQRUDf` |
| Seguimiento Automático | `29EOYBm3oAImdUw0` |

**Sheet ID central:** `1YBzPwJbKqeVb-XPGOocIP98TwPR6e8xvprMF4K594ds`

---

## Tarea 0: Preparar el Google Sheet (MANUAL — hacer antes de todo)

**No requiere n8n. Abrir el Sheet "LEAD SCRAPING CONTROL" en el navegador.**

- [ ] **0.1 — Agregar columnas a pestaña `Hoja 1`**

  Abrir la pestaña `Hoja 1`. Al final de las columnas existentes (después de `Estado`), agregar en orden:
  - Columna E: `Reseñas`
  - Columna F: `Rating`
  - Columna G: `Nivel`

- [ ] **0.2 — Agregar columnas a pestaña `WA Leads`**

  Abrir la pestaña `WA Leads`. Al final de las columnas existentes (después de `Fecha_Envio`), agregar:
  - Columna G: `Reseñas`
  - Columna H: `Rating`
  - Columna I: `Nivel`

- [ ] **0.3 — Agregar columna `Nivel` a pestaña `Prospectos`**

  Abrir la pestaña `Prospectos`. Después de la columna `Estado`, agregar:
  - Columna E (o la siguiente disponible): `Nivel`

- [ ] **0.4 — Verificar columnas existentes**

  Confirmar que `Prospectos` tiene estas columnas (en cualquier orden):
  `ID`, `Telefono`, `Nombre`, `Estado`, `Nivel`, `Followup_6h`, `Followup_24h`, `Ultimo_Contacto`, `Fecha_Ingreso`

  Si falta alguna, agregarla ahora.

---

## Tarea 1: Email Scrapper — Config + Filtro de Calidad

**Workflow:** `X2S3AHq2PzHB6Bhk` (Agente Email Scrapper - Conseguir Clientes)

**Contexto:** El nodo `Config Prospección` es un Set node. El flujo pasa por `Split Out → Loop Over Items → Filter → Limpiamos web`. El filtro de calidad va entre `Filter` y `Limpiamos web`. Se agregan 2 nodos nuevos: `Filtrar Calidad` y `Calcular Nivel`.

- [ ] **1.1 — Obtener workflow completo**

  ```
  n8n_get_workflow(id="X2S3AHq2PzHB6Bhk", mode="full")
  ```

  Guardar el JSON completo. Se necesita para el update full.

- [ ] **1.2 — Actualizar Config Prospección**

  Usar `n8n_update_partial_workflow` con operación `updateNode`:

  ```json
  {
    "operations": [
      {
        "type": "updateNode",
        "name": "Config Prospección",
        "updates": {
          "parameters.assignments.assignments": [
            {
              "id": "cfg-1",
              "name": "ciudad_actual",
              "value": "Bucaramanga",
              "type": "string"
            },
            {
              "id": "cfg-2",
              "name": "min_resenas",
              "value": "80",
              "type": "number"
            },
            {
              "id": "cfg-3",
              "name": "min_rating",
              "value": "4.0",
              "type": "number"
            },
            {
              "id": "cfg-4",
              "name": "resenas_alto",
              "value": "150",
              "type": "number"
            },
            {
              "id": "cfg-5",
              "name": "sheets_id",
              "value": "1YBzPwJbKqeVb-XPGOocIP98TwPR6e8xvprMF4K594ds",
              "type": "string"
            }
          ]
        }
      }
    ]
  }
  ```

- [ ] **1.3 — Agregar nodo `Filtrar Calidad` (Code node)**

  Usar `addNode` en `n8n_update_partial_workflow`. El nodo va entre `Filter` y `Limpiamos web` (posición aproximada `[-1080, 928]`):

  ```json
  {
    "operations": [
      {
        "type": "addNode",
        "node": {
          "id": "filtrar-calidad-email-001",
          "name": "Filtrar Calidad",
          "type": "n8n-nodes-base.code",
          "position": [-1080, 928],
          "parameters": {
            "jsCode": "const item = $input.first().json;\nconst config = $('Config Prospección').first().json;\n\nconst reviews = item.user_ratings_total || item.userRatingCount || item.reviews_count || 0;\nconst rating = parseFloat(item.rating || 0);\nconst minResenas = parseInt(config.min_resenas || 80);\nconst minRating = parseFloat(config.min_rating || 4.0);\n\nif (reviews < minResenas || rating < minRating) {\n  return [];\n}\n\nreturn [{ json: { ...item, _reviews: reviews, _rating: rating } }];"
          }
        }
      }
    ]
  }
  ```

- [ ] **1.4 — Agregar nodo `Calcular Nivel` (Code node)**

  Posición `[-940, 928]`, va después de `Filtrar Calidad`:

  ```json
  {
    "operations": [
      {
        "type": "addNode",
        "node": {
          "id": "calcular-nivel-email-001",
          "name": "Calcular Nivel",
          "type": "n8n-nodes-base.code",
          "position": [-940, 928],
          "parameters": {
            "jsCode": "const item = $input.first().json;\nconst config = $('Config Prospección').first().json;\nconst reviews = item._reviews || 0;\nconst resenas_alto = parseInt(config.resenas_alto || 150);\n\nconst nivel = reviews >= resenas_alto ? 'Alto' : 'Medio';\n\nreturn [{ json: { ...item, nivel_lead: nivel, resenas_count: reviews, rating_value: parseFloat(item._rating || 0) } }];"
          }
        }
      }
    ]
  }
  ```

- [ ] **1.5 — Reconectar nodos**

  ```json
  {
    "operations": [
      {
        "type": "removeConnection",
        "source": "Filter",
        "target": "Limpiamos web",
        "sourceOutput": "main",
        "targetInput": "main"
      },
      {
        "type": "addConnection",
        "source": "Filter",
        "target": "Filtrar Calidad",
        "sourceOutput": "main",
        "targetInput": "main"
      },
      {
        "type": "addConnection",
        "source": "Filtrar Calidad",
        "target": "Calcular Nivel",
        "sourceOutput": "main",
        "targetInput": "main"
      },
      {
        "type": "addConnection",
        "source": "Calcular Nivel",
        "target": "Limpiamos web",
        "sourceOutput": "main",
        "targetInput": "main"
      }
    ]
  }
  ```

- [ ] **1.6 — Actualizar nodo `Google Sheets2` (destino del guardado)**

  Verificar con `n8n_get_workflow` que `Google Sheets2` apunta a `LEAD SCRAPING CONTROL` pestaña `Hoja 1`. Si el `sheetId` o `documentId` es incorrecto, actualizarlo:

  ```json
  {
    "operations": [
      {
        "type": "updateNode",
        "name": "Google Sheets2",
        "updates": {
          "parameters.documentId": "1YBzPwJbKqeVb-XPGOocIP98TwPR6e8xvprMF4K594ds",
          "parameters.sheetName": "Hoja 1"
        }
      }
    ]
  }
  ```

  Además, verificar que el nodo escribe las columnas `Reseñas`, `Rating`, `Nivel` y `Estado`. Si usa modo `autoMapInputData`, verificar que los campos `nivel_lead` → `Nivel`, `resenas_count` → `Reseñas`, `rating_value` → `Rating` estén en el mapping. Si usa mapping manual, agregar las tres columnas.

- [ ] **1.7 — Verificar resultado**

  ```
  n8n_get_workflow(id="X2S3AHq2PzHB6Bhk", mode="structure")
  ```

  Confirmar que la cadena de nodos incluye: `Filter → Filtrar Calidad → Calcular Nivel → Limpiamos web`.

---

## Tarea 2: WA Scrapper — Config + Filtro de Calidad

**Workflow:** `jxvTYmxXX81gKPlW` (Agente WhatsApp Scrapper - Conseguir Clientes)

**Contexto:** El `Config Prospección` es un Code node. El filtro de calidad va entre `Loop Over Items` (output branch 1, el que procesa) y `Filter Tiene Teléfono`.

- [ ] **2.1 — Actualizar Config Prospección (Code node)**

  ```json
  {
    "operations": [
      {
        "type": "updateNode",
        "name": "Config Prospección",
        "updates": {
          "parameters.jsCode": "return [{\n  json: {\n    ciudad_actual: 'Bucaramanga',\n    min_resenas: 80,\n    min_rating: 4.0,\n    resenas_alto: 150,\n    sheets_id: '1YBzPwJbKqeVb-XPGOocIP98TwPR6e8xvprMF4K594ds',\n    max_por_dia: 20\n  }\n}];"
        }
      }
    ]
  }
  ```

- [ ] **2.2 — Agregar nodo `Filtrar Calidad` (Code node)**

  Posición `[-1104, 160]` (encima de `Filter Tiene Teléfono`), va entre el loop y `Filter Tiene Teléfono`:

  ```json
  {
    "operations": [
      {
        "type": "addNode",
        "node": {
          "id": "filtrar-calidad-wa-001",
          "name": "Filtrar Calidad",
          "type": "n8n-nodes-base.code",
          "position": [-1104, 160],
          "parameters": {
            "jsCode": "const item = $input.first().json;\nconst config = $('Config Prospección').first().json;\n\nconst reviews = item.user_ratings_total || item.userRatingCount || item.reviews_count || 0;\nconst rating = parseFloat(item.rating || 0);\nconst minResenas = parseInt(config.min_resenas || 80);\nconst minRating = parseFloat(config.min_rating || 4.0);\n\nif (reviews < minResenas || rating < minRating) {\n  return [];\n}\n\nreturn [{ json: { ...item, _reviews: reviews, _rating: rating } }];"
          }
        }
      }
    ]
  }
  ```

- [ ] **2.3 — Agregar nodo `Calcular Nivel` (Code node)**

  Posición `[-880, 160]`:

  ```json
  {
    "operations": [
      {
        "type": "addNode",
        "node": {
          "id": "calcular-nivel-wa-001",
          "name": "Calcular Nivel",
          "type": "n8n-nodes-base.code",
          "position": [-880, 160],
          "parameters": {
            "jsCode": "const item = $input.first().json;\nconst config = $('Config Prospección').first().json;\nconst reviews = item._reviews || 0;\nconst resenas_alto = parseInt(config.resenas_alto || 150);\n\nconst nivel = reviews >= resenas_alto ? 'Alto' : 'Medio';\n\nreturn [{ json: { ...item, nivel_lead: nivel, resenas_count: reviews, rating_value: parseFloat(item._rating || 0) } }];"
          }
        }
      }
    ]
  }
  ```

- [ ] **2.4 — Reconectar nodos**

  El branch que llega a `Filter Tiene Teléfono` viene de `Loop Over Items` output 1. Reconectar:

  ```json
  {
    "operations": [
      {
        "type": "removeConnection",
        "source": "Loop Over Items",
        "target": "Filter Tiene Teléfono",
        "sourceOutput": "main",
        "targetInput": "main"
      },
      {
        "type": "addConnection",
        "source": "Loop Over Items",
        "target": "Filtrar Calidad",
        "sourceOutput": "main",
        "targetInput": "main"
      },
      {
        "type": "addConnection",
        "source": "Filtrar Calidad",
        "target": "Calcular Nivel",
        "sourceOutput": "main",
        "targetInput": "main"
      },
      {
        "type": "addConnection",
        "source": "Calcular Nivel",
        "target": "Filter Tiene Teléfono",
        "sourceOutput": "main",
        "targetInput": "main"
      }
    ]
  }
  ```

  **Nota:** `Loop Over Items` tiene dos outputs. El output 0 es "done" (vacío cuando termina), el output 1 es el batch activo. Verificar índices con `n8n_get_workflow` si la conexión falla.

- [ ] **2.5 — Actualizar nodo `Guardar WA Lead`**

  Verificar que apunta a `WA Leads` del Sheet correcto y añadir columnas `Reseñas`, `Rating`, `Nivel` al mapping:

  ```json
  {
    "operations": [
      {
        "type": "updateNode",
        "name": "Guardar WA Lead",
        "updates": {
          "parameters.documentId": "1YBzPwJbKqeVb-XPGOocIP98TwPR6e8xvprMF4K594ds",
          "parameters.sheetName": "WA Leads"
        }
      }
    ]
  }
  ```

  Confirmar que las columnas `Reseñas` (← `resenas_count`), `Rating` (← `rating_value`), `Nivel` (← `nivel_lead`) están en el mapping de columnas del nodo. Si usa autoMap, renombrar los campos en `Calcular Nivel` para que coincidan exactamente.

- [ ] **2.6 — Verificar estructura**

  ```
  n8n_get_workflow(id="jxvTYmxXX81gKPlW", mode="structure")
  ```

  Confirmar cadena: `Loop Over Items → Filtrar Calidad → Calcular Nivel → Filter Tiene Teléfono → Formatear Teléfono → Deduplicar Teléfonos → Guardar WA Lead`.

---

## Tarea 3: Email Icebreaker — Config + Estado + CTA

**Workflow:** `EXEhZGDZBdvVv7Yt` (Agente icebreacker Conseguir Clientes)

**Contexto:** Lee de `Google Sheets2` con filtro por estado. Actualmente filtra "Pendientes" — cambiar a "Nuevo". Agregar límite de 20/día. Actualizar estado a "Contactado" tras envío. Añadir CTA al Embudo en el email.

- [ ] **3.1 — Actualizar Config Prospección**

  ```json
  {
    "operations": [
      {
        "type": "updateNode",
        "name": "Config Prospección",
        "updates": {
          "parameters.assignments.assignments": [
            {
              "id": "cfg-1",
              "name": "max_por_dia",
              "value": "20",
              "type": "number"
            },
            {
              "id": "cfg-2",
              "name": "demo_link",
              "value": "https://youtu.be/z9rV1mLaI6g",
              "type": "string"
            },
            {
              "id": "cfg-3",
              "name": "sheets_id",
              "value": "1YBzPwJbKqeVb-XPGOocIP98TwPR6e8xvprMF4K594ds",
              "type": "string"
            },
            {
              "id": "cfg-4",
              "name": "embudo_wa_link",
              "value": "https://wa.me/573138084360",
              "type": "string"
            }
          ]
        }
      }
    ]
  }
  ```

- [ ] **3.2 — Actualizar nodo `Google Sheets2` (lectura)**

  Verificar que lee de `LEAD SCRAPING CONTROL` pestaña `Hoja 1` y que el filtro apunta a `Estado = Nuevo`:

  ```json
  {
    "operations": [
      {
        "type": "updateNode",
        "name": "Google Sheets2",
        "updates": {
          "parameters.documentId": "1YBzPwJbKqeVb-XPGOocIP98TwPR6e8xvprMF4K594ds",
          "parameters.sheetName": "Hoja 1"
        }
      }
    ]
  }
  ```

- [ ] **3.3 — Actualizar `Filter Pendientes` para usar estado "Nuevo"**

  Obtener el workflow full y verificar qué valor compara `Filter Pendientes`. Si compara contra "Pendientes", actualizar:

  ```json
  {
    "operations": [
      {
        "type": "updateNode",
        "name": "Filter Pendientes",
        "updates": {
          "parameters.conditions.conditions": [
            {
              "id": "cond-1",
              "leftValue": "={{ $json.Estado }}",
              "rightValue": "Nuevo",
              "operator": {
                "type": "string",
                "operation": "equals"
              }
            }
          ]
        }
      }
    ]
  }
  ```

- [ ] **3.4 — Agregar nodo `Limitar 20 por Día` (Code node)**

  Va entre `Filter Pendientes` y `Loop Over Items1`. Posición `[-2240, 304]`:

  ```json
  {
    "operations": [
      {
        "type": "addNode",
        "node": {
          "id": "limitar-20-email-001",
          "name": "Limitar 20 por Día",
          "type": "n8n-nodes-base.code",
          "position": [-2240, 304],
          "parameters": {
            "jsCode": "const items = $input.all();\nconst maxPorDia = 20;\nreturn items.slice(0, maxPorDia);"
          }
        }
      }
    ]
  }
  ```

- [ ] **3.5 — Reconectar para incluir el límite**

  ```json
  {
    "operations": [
      {
        "type": "removeConnection",
        "source": "Filter Pendientes",
        "target": "Loop Over Items1",
        "sourceOutput": "main",
        "targetInput": "main"
      },
      {
        "type": "addConnection",
        "source": "Filter Pendientes",
        "target": "Limitar 20 por Día",
        "sourceOutput": "main",
        "targetInput": "main"
      },
      {
        "type": "addConnection",
        "source": "Limitar 20 por Día",
        "target": "Loop Over Items1",
        "sourceOutput": "main",
        "targetInput": "main"
      }
    ]
  }
  ```

- [ ] **3.6 — Actualizar `Google Sheets1` (escritura post-envío)**

  Este nodo debe escribir `CorreoIcebreaker` y cambiar `Estado` a `"Contactado"`. Verificar que el nodo escribe en `Hoja 1` del Sheet correcto:

  ```json
  {
    "operations": [
      {
        "type": "updateNode",
        "name": "Google Sheets1",
        "updates": {
          "parameters.documentId": "1YBzPwJbKqeVb-XPGOocIP98TwPR6e8xvprMF4K594ds",
          "parameters.sheetName": "Hoja 1"
        }
      }
    ]
  }
  ```

- [ ] **3.7 — Verificar que el prompt del agente OpenAI incluye CTA**

  Obtener el workflow full y leer los parámetros del nodo `Agente creador de Email IceBreaker1`. El prompt debe incluir instrucción para añadir CTA. Si no lo tiene, actualizar:

  ```json
  {
    "operations": [
      {
        "type": "updateNode",
        "name": "Agente creador de Email IceBreaker1",
        "updates": {
          "parameters.messages.values": [
            {
              "role": "system",
              "content": "Eres un experto en ventas B2B. Escribe un email frío breve y personalizado para una barbería basándote en su sitio web. El objetivo es que el dueño quiera conocer nuestro asistente IA BarberVip. Incluye al final un CTA claro: 'Mira la demo aquí: {{ $('Config Prospección').first().json.demo_link }} o escríbenos directo por WhatsApp: {{ $('Config Prospección').first().json.embudo_wa_link }}'. Máximo 150 palabras. Tono cercano, profesional."
            }
          ]
        }
      }
    ]
  }
  ```

  **Nota:** Si el nodo usa `prompt` en lugar de `messages`, ajustar el parámetro correcto según lo que muestre `n8n_get_workflow`.

- [ ] **3.8 — Verificar estructura**

  ```
  n8n_get_workflow(id="EXEhZGDZBdvVv7Yt", mode="structure")
  ```

  Confirmar: `Config Prospección → Google Sheets2 → Filter Pendientes → Limitar 20 por Día → Loop Over Items1 → Code → Scrape Company URLs1 → ... → Agente creador → Gmail1 + Google Sheets1`.

---

## Tarea 4: WA Icebreaker — Config + Anti-spam + Columnas

**Workflow:** `jmruO4u1SBe7MkDK` (Agente WhatsApp Icebreaker - Conseguir Clientes)

**Contexto:** Ya tiene `Limitar 15 por Día` — subir a 20. Agregar `Wait` aleatorio antes de `Enviar WhatsApp`. Verificar que escribe `Mensaje WA`, `Fecha_Envio`, `Estado=Contactado` en WA Leads.

- [ ] **4.1 — Actualizar Config Prospección**

  ```json
  {
    "operations": [
      {
        "type": "updateNode",
        "name": "Config Prospección",
        "updates": {
          "parameters.assignments.assignments": [
            {
              "id": "cfg-1",
              "name": "max_por_dia",
              "value": "20",
              "type": "number"
            },
            {
              "id": "cfg-2",
              "name": "intervalo_min",
              "value": "120",
              "type": "number"
            },
            {
              "id": "cfg-3",
              "name": "intervalo_max",
              "value": "300",
              "type": "number"
            },
            {
              "id": "cfg-4",
              "name": "demo_link",
              "value": "https://youtu.be/z9rV1mLaI6g",
              "type": "string"
            },
            {
              "id": "cfg-5",
              "name": "sheets_id",
              "value": "1YBzPwJbKqeVb-XPGOocIP98TwPR6e8xvprMF4K594ds",
              "type": "string"
            }
          ]
        }
      }
    ]
  }
  ```

- [ ] **4.2 — Subir límite de 15 a 20**

  ```json
  {
    "operations": [
      {
        "type": "updateNode",
        "name": "Limitar 15 por Día",
        "updates": {
          "parameters.jsCode": "const items = $input.all();\nconst maxPorDia = parseInt($('Config Prospección').first().json.max_por_dia || 20);\nreturn items.slice(0, maxPorDia);"
        }
      }
    ]
  }
  ```

- [ ] **4.3 — Actualizar `Leer WA Leads` para apuntar al Sheet correcto**

  ```json
  {
    "operations": [
      {
        "type": "updateNode",
        "name": "Leer WA Leads",
        "updates": {
          "parameters.documentId": "1YBzPwJbKqeVb-XPGOocIP98TwPR6e8xvprMF4K594ds",
          "parameters.sheetName": "WA Leads"
        }
      }
    ]
  }
  ```

- [ ] **4.4 — Agregar nodo `Wait Anti-spam` antes de `Enviar WhatsApp`**

  Posición `[-204, 160]`. Va entre `Agente WhatsApp GPT` y `Enviar WhatsApp`:

  ```json
  {
    "operations": [
      {
        "type": "addNode",
        "node": {
          "id": "wait-antispam-wa-001",
          "name": "Wait Anti-spam",
          "type": "n8n-nodes-base.code",
          "position": [-204, 160],
          "parameters": {
            "jsCode": "const config = $('Config Prospección').first().json;\nconst min = parseInt(config.intervalo_min || 120);\nconst max = parseInt(config.intervalo_max || 300);\nconst segundos = Math.floor(Math.random() * (max - min + 1)) + min;\n\nawait new Promise(resolve => setTimeout(resolve, segundos * 1000));\n\nreturn $input.all();"
          }
        }
      }
    ]
  }
  ```

  **Nota:** Si el nodo `Wait` nativo de n8n es preferible (mejor para workflows largos), usar tipo `n8n-nodes-base.wait` con `resume: "timeInterval"` y calcular el intervalo. El Code node con `setTimeout` también funciona para esperas cortas (< 5 min).

- [ ] **4.5 — Reconectar para incluir el Wait**

  ```json
  {
    "operations": [
      {
        "type": "removeConnection",
        "source": "Agente WhatsApp GPT",
        "target": "Enviar WhatsApp",
        "sourceOutput": "main",
        "targetInput": "main"
      },
      {
        "type": "addConnection",
        "source": "Agente WhatsApp GPT",
        "target": "Wait Anti-spam",
        "sourceOutput": "main",
        "targetInput": "main"
      },
      {
        "type": "addConnection",
        "source": "Wait Anti-spam",
        "target": "Enviar WhatsApp",
        "sourceOutput": "main",
        "targetInput": "main"
      }
    ]
  }
  ```

- [ ] **4.6 — Verificar nodo `Actualizar Estado` escribe todas las columnas**

  Este nodo debe actualizar en `WA Leads`: `Mensaje WA`, `Fecha_Envio` y `Estado = "Contactado"`. Obtener el workflow full y verificar los parámetros. Si faltan columnas:

  ```json
  {
    "operations": [
      {
        "type": "updateNode",
        "name": "Actualizar Estado",
        "updates": {
          "parameters.documentId": "1YBzPwJbKqeVb-XPGOocIP98TwPR6e8xvprMF4K594ds",
          "parameters.sheetName": "WA Leads"
        }
      }
    ]
  }
  ```

  El mapping de columnas debe incluir:
  - `Estado` = `"Contactado"` (string fijo)
  - `Mensaje WA` = `={{ $('Agente WhatsApp GPT').first().json.message?.content || $('Agente WhatsApp GPT').first().json.text || '' }}`
  - `Fecha_Envio` = `={{ $now.toISO() }}`

  Si el nodo usa `matchingColumns` para buscar la fila a actualizar, usar `Telefono` como columna de match.

- [ ] **4.7 — Verificar nodo `Marcar Sin WhatsApp`**

  Debe actualizar `Estado = "Sin WhatsApp"` en `WA Leads`, buscando por `Telefono`:

  ```json
  {
    "operations": [
      {
        "type": "updateNode",
        "name": "Marcar Sin WhatsApp",
        "updates": {
          "parameters.documentId": "1YBzPwJbKqeVb-XPGOocIP98TwPR6e8xvprMF4K594ds",
          "parameters.sheetName": "WA Leads"
        }
      }
    ]
  }
  ```

- [ ] **4.8 — Verificar estructura**

  ```
  n8n_get_workflow(id="jmruO4u1SBe7MkDK", mode="structure")
  ```

  Confirmar: `... → Agente WhatsApp GPT → Wait Anti-spam → Enviar WhatsApp → Verificar Envío → Actualizar Estado / Marcar Sin WhatsApp`.

---

## Tarea 5: Embudo WhatsApp — Demo Link + Precios Dinámicos + Nivel

**Workflow:** `PHts2pyN9QMQRUDf` (Embudo Ventas WhatsApp - BarberVip)

**Contexto:** El `Config Embudo` es un Code node. El nodo `Enviar Demo Link` hace HTTP Request a Evolution API. El nodo `Resp Si + Cierre` envía el precio. El precio debe ser dinámico según el `Nivel` del prospecto.

- [ ] **5.1 — Actualizar Config Embudo**

  ```json
  {
    "operations": [
      {
        "type": "updateNode",
        "name": "Config Embudo",
        "updates": {
          "parameters.jsCode": "return [{\n  json: {\n    precio_setup_alto: 1300000,\n    precio_mant_alto: 200000,\n    precio_setup_medio: 900000,\n    precio_mant_medio: 150000,\n    demo_link: 'https://youtu.be/z9rV1mLaI6g',\n    instancia_wa: 'my-whatsapp',\n    sheets_id: '1YBzPwJbKqeVb-XPGOocIP98TwPR6e8xvprMF4K594ds',\n    sheets_tab_prospectos: 'Prospectos',\n    sheets_tab_wa_leads: 'WA Leads'\n  }\n}];"
        }
      }
    ]
  }
  ```

- [ ] **5.2 — Actualizar `Enviar Demo Link` con la URL real**

  Obtener el workflow full y revisar el body del HTTP Request. El mensaje de texto debe incluir el demo_link:

  ```json
  {
    "operations": [
      {
        "type": "updateNode",
        "name": "Enviar Demo Link",
        "updates": {
          "parameters.body.text": "={{ '¡Hola! Te comparto la demo de BarberVip Assistant, nuestro asistente IA para barberías: ' + $('Config Embudo').first().json.demo_link }}"
        }
      }
    ]
  }
  ```

  **Nota:** Verificar el nombre exacto del parámetro de texto en el HTTP Request (puede ser `parameters.body.text`, `parameters.body.message`, etc.). Usar `n8n_get_workflow(mode='full')` para confirmarlo.

- [ ] **5.3 — Actualizar `Crear Prospecto` para incluir Nivel**

  Agregar nodo `Preparar Nivel` (Code node) entre `Es Prospecto Existente` (output branch "No existe") y `Crear Prospecto`. Este nodo usa `$input.first().json` (datos del prospecto recibidos por el Embudo) y cae en "Medio" si no hay nivel disponible — el operador puede corregirlo manualmente en el Sheet para leads "Alto":

  ```json
  {
    "operations": [
      {
        "type": "addNode",
        "node": {
          "id": "preparar-nivel-001",
          "name": "Preparar Nivel",
          "type": "n8n-nodes-base.code",
          "position": [1200, 500],
          "parameters": {
            "jsCode": "const datos = $input.first().json;\n// nivel_lead puede venir si el Embudo fue disparado por el WA Icebreaker con contexto adicional.\n// En la mayoria de casos el Embudo recibe solo el mensaje entrante, sin nivel.\n// Default 'Medio' es seguro; corregir manualmente a 'Alto' en el Sheet si corresponde.\nconst nivel = datos.nivel_lead || datos.Nivel || 'Medio';\n\nreturn [{ json: { ...datos, nivel_resuelto: nivel } }];"
          }
        }
      }
    ]
  }
  ```

- [ ] **5.4 — Reconectar para incluir `Preparar Nivel`**

  ```json
  {
    "operations": [
      {
        "type": "removeConnection",
        "source": "Es Prospecto Existente",
        "target": "Crear Prospecto",
        "sourceOutput": "main",
        "targetInput": "main"
      },
      {
        "type": "addConnection",
        "source": "Es Prospecto Existente",
        "target": "Preparar Nivel",
        "sourceOutput": "main",
        "targetInput": "main"
      },
      {
        "type": "addConnection",
        "source": "Preparar Nivel",
        "target": "Crear Prospecto",
        "sourceOutput": "main",
        "targetInput": "main"
      }
    ]
  }
  ```

  **Nota:** `Es Prospecto Existente` tiene 2 outputs: output 0 = existe, output 1 = no existe. Verificar cuál output apuntaba a `Crear Prospecto` antes de reconectar.

- [ ] **5.5 — Actualizar `Crear Prospecto` para guardar Nivel**

  ```json
  {
    "operations": [
      {
        "type": "updateNode",
        "name": "Crear Prospecto",
        "updates": {
          "parameters.documentId": "1YBzPwJbKqeVb-XPGOocIP98TwPR6e8xvprMF4K594ds",
          "parameters.sheetName": "Prospectos"
        }
      }
    ]
  }
  ```

  Verificar que el mapping incluye `Nivel` ← `={{ $('Preparar Nivel').first().json.nivel_resuelto }}`.

- [ ] **5.6 — Actualizar `Buscar Prospecto` para apuntar al Sheet correcto**

  ```json
  {
    "operations": [
      {
        "type": "updateNode",
        "name": "Buscar Prospecto",
        "updates": {
          "parameters.documentId": "1YBzPwJbKqeVb-XPGOocIP98TwPR6e8xvprMF4K594ds",
          "parameters.sheetName": "Prospectos"
        }
      }
    ]
  }
  ```

- [ ] **5.7 — Actualizar `Resp Si + Cierre` con precio dinámico**

  ```json
  {
    "operations": [
      {
        "type": "updateNode",
        "name": "Resp Si + Cierre",
        "updates": {
          "parameters.body.text": "={{ (() => { const cfg = $('Config Embudo').first().json; const nivel = $('Buscar Prospecto').first().json.Nivel || 'Medio'; const setup = nivel === 'Alto' ? cfg.precio_setup_alto : cfg.precio_setup_medio; const mant = nivel === 'Alto' ? cfg.precio_mant_alto : cfg.precio_mant_medio; return '¡Excelente! Esto lo estoy implementando desde $' + setup.toLocaleString('es-CO') + ' de configuración + $' + mant.toLocaleString('es-CO') + ' de mantenimiento mensual. ¿Cuándo te viene bien para coordinar los detalles?'; })() }}"
        }
      }
    ]
  }
  ```

  **Nota:** Verificar el nombre del parámetro de texto (puede ser `body.text`, `body.message`, etc.). Confirmar con `n8n_get_workflow(mode='full')`.

- [ ] **5.8 — Verificar estructura**

  ```
  n8n_get_workflow(id="PHts2pyN9QMQRUDf", mode="structure")
  ```

  Confirmar: `Es Prospecto Existente [output no-existe] → Preparar Nivel → Crear Prospecto → Switch Estado`.

---

## Tarea 6: Seguimiento Automático — Actualizar Columnas Followup

**Workflow:** `29EOYBm3oAImdUw0` (Embudo Ventas - Seguimiento Automático)

**Contexto:** Los nodos `Enviar Followup 6h` y `Enviar Followup 24h` son HTTP Requests a Evolution API. Después de cada envío hay que agregar un nodo que actualice las columnas `Followup_6h`, `Followup_24h` y `Ultimo_Contacto` en `Prospectos`.

- [ ] **6.1 — Actualizar Config Embudo**

  ```json
  {
    "operations": [
      {
        "type": "updateNode",
        "name": "Config Embudo",
        "updates": {
          "parameters.jsCode": "return [{\n  json: {\n    instancia_wa: 'my-whatsapp',\n    sheets_id: '1YBzPwJbKqeVb-XPGOocIP98TwPR6e8xvprMF4K594ds',\n    sheets_tab_prospectos: 'Prospectos',\n    ciudad_actual: 'Bucaramanga',\n    msg_followup_6h: 'Hola {nombre} 👋 Quería contarte que estamos implementando el asistente IA en barberías de {ciudad} esta semana. Solo quedan 2 cupos disponibles. ¿Te interesa ver la demo?',\n    msg_followup_24h: 'Hola {nombre}, último mensaje de mi parte. Si no es el momento indicado, no hay problema. Pero si cambias de opinión, aquí estaré. 🙌'\n  }\n}];"
        }
      }
    ]
  }
  ```

- [ ] **6.2 — Actualizar `Leer Prospectos Pendientes` para apuntar al Sheet correcto**

  ```json
  {
    "operations": [
      {
        "type": "updateNode",
        "name": "Leer Prospectos Pendientes",
        "updates": {
          "parameters.documentId": "1YBzPwJbKqeVb-XPGOocIP98TwPR6e8xvprMF4K594ds",
          "parameters.sheetName": "Prospectos"
        }
      }
    ]
  }
  ```

- [ ] **6.3 — Agregar nodo `Marcar Followup 6h` (Google Sheets update)**

  Va después de `Enviar Followup 6h`. Posición `[1200, 48]`:

  ```json
  {
    "operations": [
      {
        "type": "addNode",
        "node": {
          "id": "marcar-followup-6h-001",
          "name": "Marcar Followup 6h",
          "type": "n8n-nodes-base.googleSheets",
          "position": [1440, 48],
          "parameters": {
            "operation": "update",
            "documentId": "1YBzPwJbKqeVb-XPGOocIP98TwPR6e8xvprMF4K594ds",
            "sheetName": "Prospectos",
            "columns": {
              "mappingMode": "defineBelow",
              "matchingColumns": ["Telefono"],
              "values": {
                "Followup_6h": "Enviado",
                "Ultimo_Contacto": "={{ $now.toISO() }}"
              }
            }
          }
        }
      }
    ]
  }
  ```

- [ ] **6.4 — Agregar nodo `Marcar Followup 24h` (Google Sheets update)**

  Va después de `Enviar Followup 24h`. Posición `[1440, 304]`:

  ```json
  {
    "operations": [
      {
        "type": "addNode",
        "node": {
          "id": "marcar-followup-24h-001",
          "name": "Marcar Followup 24h",
          "type": "n8n-nodes-base.googleSheets",
          "position": [1440, 304],
          "parameters": {
            "operation": "update",
            "documentId": "1YBzPwJbKqeVb-XPGOocIP98TwPR6e8xvprMF4K594ds",
            "sheetName": "Prospectos",
            "columns": {
              "mappingMode": "defineBelow",
              "matchingColumns": ["Telefono"],
              "values": {
                "Followup_24h": "Enviado",
                "Ultimo_Contacto": "={{ $now.toISO() }}"
              }
            }
          }
        }
      }
    ]
  }
  ```

- [ ] **6.5 — Reconectar para incluir los nodos de marcado**

  ```json
  {
    "operations": [
      {
        "type": "addConnection",
        "source": "Enviar Followup 6h",
        "target": "Marcar Followup 6h",
        "sourceOutput": "main",
        "targetInput": "main"
      },
      {
        "type": "addConnection",
        "source": "Marcar Followup 6h",
        "target": "Loop Prospectos",
        "sourceOutput": "main",
        "targetInput": "main"
      },
      {
        "type": "addConnection",
        "source": "Enviar Followup 24h",
        "target": "Marcar Followup 24h",
        "sourceOutput": "main",
        "targetInput": "main"
      },
      {
        "type": "addConnection",
        "source": "Marcar Followup 24h",
        "target": "Loop Prospectos",
        "sourceOutput": "main",
        "targetInput": "main"
      }
    ]
  }
  ```

  **Nota:** Si `Loop Prospectos` ya tiene conexión de retorno desde los HTTP Request, verificar antes de agregar para no duplicar.

- [ ] **6.6 — Verificar estructura**

  ```
  n8n_get_workflow(id="29EOYBm3oAImdUw0", mode="structure")
  ```

  Confirmar: `Enviar Followup 6h → Marcar Followup 6h → Loop Prospectos` y `Enviar Followup 24h → Marcar Followup 24h → Loop Prospectos`.

---

## Tarea 7: Verificación de credenciales Google Sheets

**Antes de activar los workflows, confirmar que todos los nodos Sheets usan credenciales con acceso al Sheet `LEAD SCRAPING CONTROL`.**

- [ ] **7.1 — Revisar credenciales en scrapers**

  Para cada nodo de tipo `googleSheets` en `X2S3AHq2PzHB6Bhk` y `jxvTYmxXX81gKPlW`, confirmar que la credencial configurada tiene acceso al Sheet `1YBzPwJbKqeVb-XPGOocIP98TwPR6e8xvprMF4K594ds`.

  Si la credencial es la de BarberVip (service account o OAuth personal), debe ser la misma que ya tiene acceso al Sheet de Citas.

- [ ] **7.2 — Compartir Sheet con la cuenta correcta (si es necesario)**

  Si los nodos Sheets usan la cuenta `alexluthor68@gmail.com` (OAuth personal), verificar que esa cuenta tiene acceso al Sheet `LEAD SCRAPING CONTROL`. Abrir el Sheet → Compartir → confirmar que `alexluthor68@gmail.com` es editor.

---

## Tarea 8: Activar workflows

- [ ] **8.1 — Activar Email Scrapper**

  ```
  n8n_update_partial_workflow(id="X2S3AHq2PzHB6Bhk", operations=[{"type": "activate"}])
  ```

  O usar `n8n_update_partial_workflow` con `{"active": true}` si `activate` no es operación soportada. Alternativamente activar desde la UI de n8n.

- [ ] **8.2 — Activar WA Scrapper**

  Activar `jxvTYmxXX81gKPlW` (mismo método).

- [ ] **8.3 — Activar Email Icebreaker**

  Activar `EXEhZGDZBdvVv7Yt`.

- [ ] **8.4 — Activar WA Icebreaker**

  Activar `jmruO4u1SBe7MkDK`.

- [ ] **8.5 — Activar Embudo WhatsApp**

  Activar `PHts2pyN9QMQRUDf`. Este workflow usa Webhook — al activar, n8n registra el webhook automáticamente.

- [ ] **8.6 — Activar Seguimiento Automático**

  Activar `29EOYBm3oAImdUw0`.

- [ ] **8.7 — Verificar estado de todos**

  ```
  n8n_list_workflows()
  ```

  Confirmar que los 6 workflows aparecen con `active: true`.

---

## Tarea 9: Prueba de extremo a extremo

- [ ] **9.1 — Test manual del WA Scrapper**

  Activar el workflow manualmente (usar el `Webhook Manual` que ya existe) o esperar el Schedule Trigger. Verificar en `WA Leads` que aparecen nuevas filas con columnas `Reseñas`, `Rating`, `Nivel` correctamente pobladas y que ningún registro tiene menos de 80 reseñas.

- [ ] **9.2 — Test manual del WA Icebreaker**

  Con al menos una fila en `WA Leads` con `Estado = "Nuevo"`, activar el WA Icebreaker manualmente. Verificar que:
  - Se envía mensaje por `my-whatsapp`
  - La fila en `WA Leads` cambia `Estado` a `"Contactado"`
  - Se escribe `Mensaje WA` y `Fecha_Envio`

- [ ] **9.3 — Test del Embudo**

  Enviar un mensaje de prueba al número `573138084360` (instancia `my-whatsapp`). Verificar que:
  - Se crea una fila en `Prospectos` con `Estado = "Interesado"`
  - El bot responde con la demo link `https://youtu.be/z9rV1mLaI6g`
  - Al responder "sí", el bot envía el precio correcto según el `Nivel`

- [ ] **9.4 — Verificar ejecuciones en n8n**

  ```
  n8n_executions(workflowId="PHts2pyN9QMQRUDf", limit=5)
  ```

  Confirmar que las ejecuciones terminan en `success`, no en `error`.

---

## Notas de implementación

### Campos de Google Maps por API version

El nombre del campo de reseñas varía según la versión de la API que usen los scrapers:
- Places API (Legacy): `user_ratings_total`, `rating`
- Places API (New): `userRatingCount`, `rating`
- Scraper externo (SerpAPI, etc.): campo puede variar

En los nodos `Filtrar Calidad`, el código ya maneja las tres posibilidades con `||`:
```js
const reviews = item.user_ratings_total || item.userRatingCount || item.reviews_count || 0;
```

Si ninguno funciona, usar `n8n_executions` para ver el output real del nodo `Scrapeo Google Maps` e identificar el campo correcto.

### Wait Anti-spam con nodo nativo

Si el `setTimeout` en Code node causa timeout en n8n (límite de 2 min), reemplazar `Wait Anti-spam` por un nodo `Wait` nativo:
```json
{
  "type": "n8n-nodes-base.wait",
  "parameters": {
    "unit": "seconds",
    "amount": "={{ Math.floor(Math.random() * (300 - 120 + 1)) + 120 }}"
  }
}
```
El nodo Wait nativo suspende la ejecución sin bloquear el worker.

### Activación de workflows via MCP

Si `n8n_update_partial_workflow` no soporta operación `activate`, usar:
```
n8n_update_partial_workflow(id="...", active=true)
```
O directamente desde la UI de n8n (toggle en la esquina superior derecha del workflow).

---

## Tarea 10: Actualizar CLAUDE.md

- [ ] **10.1 — Agregar workflows de prospección a la tabla de workflows activos en CLAUDE.md**

  En la sección `## Workflows en n8n`, tabla `### Activos`, agregar las 4 filas:

  | # | Nombre | ID | Función |
  |---|---|---|---|
  | 7 | Agente Email Scrapper | `X2S3AHq2PzHB6Bhk` | Scraper Google Maps → emails → Hoja 1 (filtro: 80+ reseñas, 4.0+ rating) |
  | 8 | Agente Email Icebreaker | `EXEhZGDZBdvVv7Yt` | Lee Hoja 1 Estado=Nuevo → genera email con OpenAI → Gmail (CTA al Embudo) |
  | 9 | Agente WA Scrapper | `jxvTYmxXX81gKPlW` | Scraper Google Maps → teléfonos → WA Leads (filtro: 80+ reseñas, 4.0+ rating) |
  | 10 | Agente WA Icebreaker | `jmruO4u1SBe7MkDK` | Lee WA Leads Estado=Nuevo → genera msg OpenAI → Evolution API (my-whatsapp) |

  Y mover a `### Activos` los 2 que ya existen como `### Inactivo`:

  | # | Nombre | ID | Función |
  |---|---|---|---|
  | 11 | Embudo Ventas WhatsApp | `PHts2pyN9QMQRUDf` | Webhook my-whatsapp → embudo de ventas → precios por Nivel (Alto/Medio) |
  | 12 | Embudo Ventas - Seguimiento | `29EOYBm3oAImdUw0` | Cada hora → followup 6h/24h a prospectos en Prospectos tab |

- [ ] **10.2 — Agregar configuración del sistema de prospección a CLAUDE.md**

  Bajo la sección `## Configuración del Sistema`, agregar bloque:

  ```
  ## Configuración Sistema de Prospección

  Sheet LEAD SCRAPING CONTROL:  1YBzPwJbKqeVb-XPGOocIP98TwPR6e8xvprMF4K594ds
  Pestaña leads email:          Hoja 1
  Pestaña leads WA:             WA Leads
  Pestaña pipeline:             Prospectos
  Instancia WA outbound:        my-whatsapp (573138084360)
  Demo link YouTube:            https://youtu.be/z9rV1mLaI6g
  Ciudades prospectar:          Bucaramanga, Floridablanca, Piedecuesta, Barrancabermeja
  Rotación ciudad:              Manual — cambiar 'ciudad_actual' en Config Prospección c/3-4 días
  Filtro calidad leads:         min 80 reseñas, rating >= 4.0
  Nivel Alto:                   150+ reseñas → Setup $1.300.000 / Mant $200.000
  Nivel Medio:                  80-149 reseñas → Setup $900.000 / Mant $150.000
  Límite diario WA icebreaker:  20 mensajes/día, intervalo 2-5 min entre envíos
  Límite diario email:          20 emails/día
  ```
