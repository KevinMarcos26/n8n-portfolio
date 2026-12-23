# Academia - Dashboard de Métricas

**Categoría:** Dashboards y paneles  
**Nodos:** 11  
**Disparador:** Webhook, respondToWebhook

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#academia-dashboard-de-metricas)

## Qué hace

Dashboard web servido por n8n: un webhook GET lee leads, eventos y ventas desde Google Sheets, combina los datos, calcula métricas y responde con una página HTML del dashboard.

## Integraciones

- Esperas y aprobaciones
- Google Sheets
- JavaScript (Code)
- Webhooks

## Nodos principales

<details><summary>Ver lista</summary>

1. Leer Leads
1. Leer Eventos
1. Leer Ventas
1. Combinar datos
1. Webhook
1. Respond to Webhook
1. Wait
1. Wait1
1. Wait2
1. Calcular métricas1
1. Generar Dashboard HTML1

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `googleSheetsOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
