# Dashboard Ventas Academia 3.0

**Categoría:** Dashboards y paneles  
**Nodos:** 6  
**Disparador:** Webhook, respondToWebhook

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#dashboard-ventas-academia-3-0)

## Qué hace

Dashboard de ventas servido como página web desde un webhook: lee las ventas de Google Sheets, calcula métricas y genera el HTML.

## Integraciones

- Esperas y aprobaciones
- Google Sheets
- JavaScript (Code)
- Webhooks

## Nodos principales

<details><summary>Ver lista</summary>

1. Webhook
1. Wait
1. Leer datos
1. Calcular métricas
1. Generar Dashboard HTML
1. Respond to Webhook

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `googleSheetsOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
