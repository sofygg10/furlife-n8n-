# FurLife — Asistente IA "Luna" en n8n

Automatización en **n8n** para **FurLife**, una app del vertical de mascotas y veterinarios. El workflow expone un asistente conversacional con IA ("Luna") y un sistema proactivo de recordatorios diarios para las citas del día siguiente.

> Proyecto de portafolio: integra **Google Gemini**, **Google Calendar**, **Gmail**, **búsqueda web (Serper)** y comunicación bidireccional con un frontend mediante *action codes*.

---

## Arquitectura

El workflow contiene dos flujos independientes en el mismo canvas.

### 🤖 Flujo 1 — Chat de Luna (reactivo)

```
[Webhook POST /production]
        │
        ▼
   [AI Agent] ──► herramientas: google_search (Serper), calendar_manager (Google Calendar)
        │        memoria: ventana por session_id
        ▼
[Code JS]  ── extrae action_code del texto y limpia la respuesta
        │
        ▼
[Respond to Webhook]  ── { status, response, action_code }
```

- **Modelo:** Google Gemini Flash (rápido y económico para chat).
- **Memoria:** `memoryBufferWindow` indexada por `session_id` enviado en el body, así cada usuario mantiene su contexto.
- **Tool calling:**
  - `google_search` → HTTP a `google.serper.dev/search` para datos en tiempo real.
  - `calendar_manager` → crea eventos en el calendario del veterinario.
- **Action codes:** Luna puede sugerir a la app abrir pantallas (`OPEN_VACCINES_SCREEN`, `START_APP_TOUR`, `OPEN_PET_PROFILE`). El nodo de código separa ese JSON del texto y lo devuelve aparte, así el frontend reacciona sin mostrar JSON crudo al usuario.

### 📅 Flujo 2 — Recordatorio diario por email (proactivo)

```
[Schedule Trigger 08:00] ─► [Get many events (mañana)] ─► [AI Agent (Gemini)] ─► [Gmail]
```

- Cada día a las 8 AM consulta los eventos de **mañana** en el calendario configurado.
- Un segundo agente Gemini redacta un mensaje corto y cariñoso con emojis 🐾.
- Se envía por Gmail al dueño de la mascota.

---

## Stack

| Capa | Tecnología |
|---|---|
| Orquestación | n8n (Docker) |
| LLM | Google Gemini Flash |
| Búsqueda web | Serper.dev |
| Calendario | Google Calendar (OAuth2) |
| Email | Gmail (OAuth2) |
| Infra local | Docker Compose |

---

## Setup

### 1. Requisitos
- Docker y Docker Compose
- Credenciales de Google (OAuth2) para Calendar y Gmail
- API key de [Serper.dev](https://serper.dev)
- API key de Google AI Studio (Gemini)

### 2. Variables de entorno
Copia el ejemplo y rellena tus valores:

```bash
cp .env.example .env
```

### 3. Levantar n8n
```bash
docker compose up -d
```
n8n queda disponible en `http://localhost:5678`.

### 4. Importar el workflow
1. Entra a la UI de n8n.
2. **Workflows → Import from File** → selecciona `furlife-workflow.json`.
3. Conecta las credenciales en cada nodo:
   - Google Gemini (PaLM API)
   - Google Calendar OAuth2
   - Gmail OAuth2
4. Reemplaza los placeholders:
   - `YOUR_VET_CALENDAR_ID@group.calendar.google.com` → el ID real de tu calendario veterinario (en el system prompt de **AI Agent** y en el nodo **Get many events**).
   - `owner@example.com` → el correo del destinatario en el nodo **Send a message**.
5. Activa el workflow.

### 5. Probar el chat
```bash
curl -X POST http://localhost:5678/webhook/production \
  -H "Content-Type: application/json" \
  -d '{
    "session_id": "user-123",
    "body": {
      "message": "Hola Luna, quiero ver las vacunas de mi perro",
      "session_id": "user-123"
    }
  }'
```

Respuesta esperada:
```json
{
  "status": "success",
  "response": "¡Hola! 🐾 Claro, te llevo a la pantalla de vacunas...",
  "action_code": "OPEN_VACCINES_SCREEN"
}
```

---

## Decisiones técnicas

- **Gemini Flash** en lugar de modelos más grandes: latencia y costo bajos, suficiente para un chat de soporte.
- **Memoria por `session_id`** y no global: cada usuario es independiente.
- **`action_code` separado del texto**: desacopla la IA del frontend. La app reacciona a códigos estables aunque el modelo varíe su redacción.
- **Dos flujos en un mismo workflow**: muestra el patrón reactivo (webhook) junto al proactivo (cron + email).

---

## Estructura del repo

```
.
├── docker-compose.yml      # Servicio n8n + volumen persistente
├── furlife-workflow.json   # Workflow exportado (importar a n8n)
├── .env.example            # Variables de entorno (plantilla)
├── .gitignore
└── README.md
```

---

## Roadmap

- [ ] Reemplazar Gmail por WhatsApp (Twilio o Cloud API) para los recordatorios.
- [ ] Agregar Flujo 3: confirmación/cancelación de cita por respuesta del usuario.
- [ ] Persistir historial de chat en una DB (Postgres/Supabase) en lugar de la memoria volátil de n8n.
- [ ] Test de carga del webhook.
