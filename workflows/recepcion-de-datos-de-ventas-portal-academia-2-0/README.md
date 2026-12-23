# Recepción de Datos de Ventas - Portal Academia 2.0

**Categoría:** CRM, ventas y cobranza  
**Nodos:** 22  
**Disparador:** Webhook

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#recepcion-de-datos-de-ventas-portal-academia-2-0)

## Qué hace

Recibe ventas del portal por webhook, las registra en Google Sheets según su tipo y sincroniza el contacto en ChatLevel (busca, crea si no existe) disparando el flujo de WhatsApp correspondiente.

## Integraciones

- ChatLevel (CRM + WhatsApp)
- Esperas y aprobaciones
- Google Sheets
- HTTP / APIs REST
- Webhooks

## Nodos principales

<details><summary>Ver lista</summary>

1. Webhook
1. Wait
1. If
1. Edit Fields
1. Append row in sheet
1. Wait1
1. HTTP Request: GET contacto
1. IF: ¿existe el contacto?
1. HTTP Request: POST enviar flow
1. HTTP Request: POST crear contacto
1. HTTP Request: POST enviar flow1
1. No Operation, do nothing
1. No Operation, do nothing1
1. Wait2
1. Wait3
1. Wait4
1. Wait5
1. If1
1. Append row in sheet1
1. Wait6
1. Append row in sheet2
1. No Operation, do nothing2

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `googleSheetsOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
