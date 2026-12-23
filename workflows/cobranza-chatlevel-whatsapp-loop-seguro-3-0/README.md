# Cobranza ChatLevel WhatsApp - Loop Seguro 3.0

**Categoría:** CRM, ventas y cobranza  
**Nodos:** 38  
**Disparador:** Programado (cron)

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#cobranza-chatlevel-whatsapp-loop-seguro-3-0)

## Qué hace

**Cobranza automática semanal**. Lee las matrículas en cuotas desde Google Sheets, calcula para cada alumno la deuda vencida (cuotas, vencimientos y días de atraso), y para quienes tienen deuda actualiza los campos del contacto en ChatLevel (curso, total, cantidad y detalle de cuotas) y envía una plantilla de WhatsApp de cobranza. Procesa uno por uno con pausas para no saturar la API.

## Integraciones

- ChatLevel (CRM + WhatsApp)
- Esperas y aprobaciones
- Google Sheets
- HTTP / APIs REST
- JavaScript (Code)
- Procesamiento por lotes
- Programación (cron)

## Nodos principales

<details><summary>Ver lista</summary>

1. ⏰ Trigger Semanal (Lunes 9AM)
1. 📋 Leer Google Sheets - Inscritos
1. 🔍 Filtrar Solo Cuotas
1. 🧮 Calcular Deuda Vencida
1. 🚦 ¿Tiene Deuda Vencida?
1. 🚫 No aplica (Contado)
1. No Operation, do nothing
1. IF: ¿existe el contacto?1
1. HTTP Request: POST enviar flow2
1. HTTP Request: POST crear contacto1
1. Wait4
1. Wait5
1. Wait7
1. HTTP Request: GET contacto1
1. HTTP Request: POST23
1. Wait
1. HTTP Request: POST24
1. Wait2
1. HTTP Request: POST25
1. Wait3
1. HTTP Request: POST26
1. Wait8
1. HTTP Request: POST27
1. Wait9
1. HTTP Request: POST enviar flow
1. Wait10
1. HTTP Request: POST
1. Wait1
1. HTTP Request: POST28
1. Wait6
1. HTTP Request: POST29
1. Wait11
1. HTTP Request: POST30
1. Wait12
1. HTTP Request: POST31
1. Wait13
1. Loop Over Items
1. No Operation, do nothing1

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `googleSheetsOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
