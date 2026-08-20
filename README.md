# Desafío Técnico CSM — MotorTech × Toyota Colombia
**Plataforma:** ATOM (atomchat.io) — Flow Builder  
**Candidato:** Guillermo Camahuali  
**Fecha:** Agosto 2026

---

## Descripción del Reto

Construcción de un chatbot de atención al cliente vía WhatsApp para **MotorTech – Toyota Colombia**, con dos caminos de atención automatizada:

| Camino | Descripción | Integración |
|--------|-------------|-------------|
| **A — Ventas** | Asesor IA responde consultas sobre el catálogo Toyota y captura datos para cotización | CRM vía API REST |
| **B — Posventa** | Asistente agenda citas de taller recopilando 4 datos del cliente | Google Sheets (Apps Script) |

---

## Arquitectura del Flujo

```
Inicio de flujo (WhatsApp)
  └─ Smarton #1: Clasificador MotorTech
       ├─ Intención: ventas
       │    └─ Smarton #3: Asesor Ventas Toyota
       │         └─ Intención: cotizacion
       │              └─ HTTP #2: GET Token CRM
       │                   └─ HTTP #3: POST CRM Crear Contacto
       │                        └─ Mensaje: Confirmación Registro
       └─ Intención: posventa
            └─ Smarton #2: Asistente Taller Posventa
                 └─ Intención: cita_agendada
                      └─ HTTP #1: POST Google Apps Script
                           └─ Mensaje: Confirmación Cita ✅
```

---

## Nodos del Flujo

### Smarton #1 — Clasificador MotorTech
- **Tipo:** Genérico
- **Función:** Detecta si el cliente quiere Ventas o Posventa
- **Salidas:** `ventas` / `posventa` / Error de contexto / Sin respuesta

### Smarton #2 — Asistente Taller Posventa
- **Tipo:** Genérico
- **Función:** Recopila 4 datos para agendar cita de taller
- **Campos capturados:**
  - `{{client.full_name}}` — Nombre completo
  - `{{client.custom_placa_vehiculo}}` — Placa del vehículo
  - `{{client.custom_descripcion_del_problema_taller}}` — Motivo
  - `{{client.custom_fecha_deseada_cita_taller}}` — Fecha y hora

### Smarton #3 — Asesor Ventas Toyota
- **Tipo:** Genérico con base de conocimiento
- **Función:** Responde consultas sobre catálogo Toyota y recopila 6 datos para cotización
- **Base de conocimiento:** `Base Conocimiento MotorTech.xlsx`
- **Campos capturados:**
  - `{{client.name}}` / `{{client.last_name}}` / `{{client.email}}`
  - `{{client.custom_marca_de_interes}}` / `{{client.custom_modelo_de_interes}}`
  - `{{client.custom_tiempo_de_compra}}`

### HTTP #1 — POST Citas Taller (Posventa)
- **Método:** POST
- **URL:** Google Apps Script Web App (hoja "Citas")
- **Body:**
```json
{
  "nombre": "{{client.full_name}}",
  "placa": "{{client.custom_placa_vehiculo}}",
  "motivo": "{{client.custom_descripcion_del_problema_taller}}",
  "fecha_hora": "{{client.custom_fecha_deseada_cita_taller}}"
}
```

### HTTP #2 — GET Token CRM (Ventas)
- **Método:** GET
- **URL:** `https://atom-chat.app.n8n.cloud/webhook/gen-token?tuNombre=Guillermo-Camahuali`
- **Header:** `Authorization: Bearer mccafdv_sadasdkuw34vdka-3yfedbh4`
- **Guarda:** campo `token` → variable de flujo `crm_token`

### HTTP #3 — POST CRM Crear Contacto (Ventas)
- **Método:** POST
- **URL:** Google Apps Script CRM
- **Body:**
```json
{
  "action": "create",
  "token": "{{flow_field.crm_token}}",
  "data": {
    "Nombre": "{{client.name}}",
    "Apellido": "{{client.last_name}}",
    "Correo": "{{client.email}}",
    "Teléfono": "{{client.phone}}",
    "Marca": "{{client.custom_marca_de_interes}}",
    "Modelo de interés": "{{client.custom_modelo_de_interes}}",
    "Tiempo estimado de compra": "{{client.custom_tiempo_de_compra}}"
  }
}
```

---

## Catálogo Toyota — Base de Conocimiento

| Modelo | Precio (COP) | Motor | Tipo |
|--------|-------------|-------|------|
| Yaris Sedán | $87.9M | 1.5L 107HP | Sedán urbano |
| Yaris Cross HEV | $132.9M | Híbrido 116HP | SUV híbrido |
| Corolla | $109.9M | 2.0L 170HP | Sedán familiar |
| Corolla Cross HEV | $135.9M | Híbrido 1.8L | SUV híbrido |
| Rush | $118.9M | 1.5L 102HP | SUV 7 puestos |
| Fortuner | $239.9M | Diésel 2.8L 201HP | SUV 4x4 |
| Hilux | $175.9M | Diésel 2.8L 204HP | Pickup |
| Land Cruiser Prado | $299M | 4x4 premium | SUV lujo |
| Land Cruiser 300 GR-S | $648.5M | V6 Biturbo | SUV tope línea |
| Hiace | $180M | Diésel | Transporte |

---

## Prueba — Camino B: Posventa ✅

**Conversación simulada:**

> 👤 `hola`  
> 🤖 ¡Hola! Bienvenido a MotorTech – Toyota Colombia...

> 👤 `mi motor esta fallando`  
> 🤖 Lamento escuchar que tu vehículo presenta una falla. ¿Podrías indicarme tu nombre completo?

> 👤 `guillermo jesus camahuali privat`  
> 🤖 Muchas gracias, Guillermo. ¿Podrías indicarme la placa de tu vehículo?

> 👤 `fx90095`  
> 🤖 Gracias, Guillermo. He registrado la placa FX90095. ¿Qué día y hora preferirías?

> 👤 `lunes a las 3pm`  
> 🤖 ✅ ¡Tu cita ha sido agendada exitosamente! Te esperamos en MotorTech Toyota.

**Resultado:** HTTP #1 ejecutado con éxito → datos escritos en Google Sheets ✅

---

## Prueba — Camino A: Ventas ✅

**Conversación simulada:**

> 👤 `hola`  
> 🤖 ¡Hola! Bienvenido a MotorTech – Toyota Colombia. ¿Estás buscando información sobre nuestros vehículos o necesitas servicio para tu auto actual?

> 👤 `quiero info sobre camioneta toyota`  
> 🤖 ¡Con gusto! Te ayudaré con tu solicitud de VENTAS. Contamos con la Hilux ($175.9M) y la Fortuner ($239.9M). ¿Tienes algún modelo en específico?

**Flujo:** Smarton #3 (con base de conocimiento) → recopila 6 datos → HTTP #2 GET token → HTTP #3 POST CRM ✅

---

## Imágenes de Evidencia

| Archivo | Descripción |
|---------|-------------|
| `imagenes/01_clasificador_ventas.png` | Clasificador detecta intención de ventas |
| `imagenes/02_posventa_recopilacion.png` | Asistente taller recopila datos |
| `imagenes/03_posventa_confirmacion.png` | Cita agendada + HTTP #1 con éxito |
| `imagenes/04_canvas_flujo_completo.png` | Vista del canvas completo en ATOM |

> ⚠️ Copiar las capturas de pantalla a la carpeta `imagenes/` antes de subir.

---

## Archivos del Repositorio

| Archivo | Descripción |
|---------|-------------|
| `motortech_flow.json` | JSON exportado del flujo ATOM — importable directamente |
| `README.md` | Esta documentación |
| `imagenes/` | Capturas de pantalla de la simulación |

---

## Cómo Importar el Flujo

1. En ATOM → **Automatizaciones → Flujos → Gestión de flujos**
2. Clic en **"Crear Flujo"** → **"Importar JSON"**
3. Seleccionar el archivo `motortech_flow.json`
4. Después del import, configurar manualmente en cada Smarton: **"Guardar en campo de información"** (los field IDs son específicos por cuenta)
5. En Smarton #3, subir el archivo de base de conocimiento

---

## Stack Tecnológico

- **Plataforma chatbot:** ATOM atomchat.io — Flow Builder
- **IA:** Gemini 3.1 Flash Lite (nativo de ATOM)
- **Canal:** WhatsApp
- **Integración Posventa:** Google Apps Script Web App → Google Sheets
- **Integración Ventas:** CRM REST API (n8n + Google Apps Script)
- **Variables de flujo:** `{{flow_field.crm_token}}`
- **Campos de cliente:** `{{client.*}}` y `{{client.custom_*}}`
