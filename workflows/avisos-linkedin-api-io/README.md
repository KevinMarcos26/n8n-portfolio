# Avisos Linkedin API IO

**Categoría:** Prospección y generación de leads  
**Nodos:** 4  
**Disparador:** Webhook

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#avisos-linkedin-api-io)

## Qué hace

Recibe por webhook los eventos de la herramienta de outreach de LinkedIn, filtra solo las **respuestas de prospectos**, avisa al vendedor por Gmail y marca en Google Sheets que el lead respondió.

## Integraciones

- Gmail
- Google Sheets
- Webhooks

## Nodos principales

<details><summary>Ver lista</summary>

1. Webhook
1. Filtrar respuestas
1. Avisar por Gmail
1. Marcar respondió en Sheet

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `gmailOAuth2`
   - `googleSheetsOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
