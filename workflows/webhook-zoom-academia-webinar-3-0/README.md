# Webhook Zoom Academia Webinar 3.0

**Categoría:** CRM, ventas y cobranza  
**Nodos:** 101  
**Disparador:** Webhook, respondToWebhook

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#webhook-zoom-academia-webinar-3-0)

## Qué hace

Gestión de **inscritos a webinars de Zoom**. Recibe los eventos del webhook de Zoom, normaliza los datos del registrante según el webinar, los registra en Google Sheets y sincroniza el contacto en ChatLevel para enviar confirmaciones y recordatorios por WhatsApp.

## Integraciones

- ChatLevel (CRM + WhatsApp)
- Esperas y aprobaciones
- Google Sheets
- HTTP / APIs REST
- JavaScript (Code)
- Webhooks
- Zoom

## Nodos principales

<details><summary>Ver lista</summary>

1. Webhook
1. Code in JavaScript
1. Respond to Webhook
1. If
1. Code: normalizar datos del registrante
1. HTTP Request: GET contacto
1. IF: ¿existe el contacto?
1. HTTP Request: POST enviar flow
1. HTTP Request: POST crear contacto
1. HTTP Request: POST enviar flow1
1. Wait
1. Wait1
1. Append row in sheet
1. Append row in sheet1
1. No Operation, do nothing
1. No Operation, do nothing1
1. Wait2
1. Wait3
1. Respond to Webhook1
1. If1
1. Code: normalizar datos del registrante1
1. HTTP Request: GET contacto1
1. IF: ¿existe el contacto?1
1. HTTP Request: POST enviar flow2
1. HTTP Request: POST crear contacto1
1. HTTP Request: POST enviar flow3
1. Wait4
1. Wait5
1. Append row in sheet2
1. Append row in sheet3
1. No Operation, do nothing3
1. No Operation, do nothing4
1. Wait6
1. Wait7
1. Respond to Webhook3
1. If3
1. If2
1. Respond to Webhook4
1. Code: normalizar datos del registrante2
1. HTTP Request: GET contacto2
1. IF: ¿existe el contacto?2
1. Wait8
1. HTTP Request: POST enviar flow4
1. HTTP Request: POST crear contacto2
1. HTTP Request: POST enviar flow5
1. Wait9
1. No Operation, do nothing5
1. No Operation, do nothing6
1. Wait10
1. Wait11
1. If4
1. Respond to Webhook5
1. HTTP Request: GET contacto3
1. IF: ¿existe el contacto?3
1. Wait12
1. HTTP Request: POST enviar flow6
1. HTTP Request: POST crear contacto3
1. HTTP Request: POST enviar flow7
1. Wait13
1. No Operation, do nothing7
1. No Operation, do nothing8
1. Wait14
1. Wait15
1. Code: normalizar datos del registrante3
1. Append row in sheet4
1. Append row in sheet5
1. Append row in sheet6
1. Append row in sheet7
1. If5
1. No Operation, do nothing2
1. Respond to Webhook6
1. HTTP Request: GET contacto4
1. IF: ¿existe el contacto?4
1. Wait16
1. HTTP Request: POST enviar flow8
1. HTTP Request: POST crear contacto4
1. HTTP Request: POST enviar flow9
1. Wait17
1. No Operation, do nothing9
1. No Operation, do nothing10
1. Wait18
1. Wait19
1. Code: normalizar datos del registrante4
1. Append row in sheet8
1. Append row in sheet9
1. HTTP Request: POST8
1. Wait20
1. HTTP Request: POST
1. Wait21
1. HTTP Request: POST1
1. Wait22
1. HTTP Request: POST2
1. Wait23
1. HTTP Request: POST9
1. Wait24
1. HTTP Request: POST3
1. Wait25
1. HTTP Request: POST4
1. Wait26
1. HTTP Request: POST5
1. Wait27

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `googleSheetsOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
