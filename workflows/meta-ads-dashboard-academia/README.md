# 📊 Meta Ads Dashboard - Academia

**Categoría:** Dashboards y paneles  
**Nodos:** 18  
**Disparador:** Webhook, respondToWebhook

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#meta-ads-dashboard-academia)

## Qué hace

Dashboard web de Meta Ads: un webhook consulta la Graph API en lote y responde una página con KPIs, campañas, audiencia y un chatbot de IA.

## Integraciones

- Esperas y aprobaciones
- Google Analytics
- HTTP / APIs REST
- JavaScript (Code)
- Meta Graph API
- Webhooks

## Nodos principales

<details><summary>Ver lista</summary>

1. Webhook
1. Preparar consultas
1. Meta API (batch)
1. Calcular métricas
1. Generar dashboard HTML
1. Responder con el dashboard
1. Habilitar chat (sandbox n8n)
1. Preparar Google Analytics
1. Google Analytics API
1. Agregar Google Analytics
1. Usar caché de Analytics
1. Revisar respuestas de Analytics
1. ¿Terminó Analytics?
1. Esperar 1,5 s
1. Preparar WhatsApp
1. WhatsApp API (batch)
1. Agregar WhatsApp
1. Elegir cuenta de WhatsApp

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `facebookGraphApi`
   - `googleAnalyticsOAuth2`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
