# SEACE Multi-Keyword Monitor 2.0

**Categoría:** Prospección y generación de leads  
**Nodos:** 7  
**Disparador:** Webhook

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#seace-multi-keyword-monitor-2-0)

## Qué hace

Detección de **oportunidades B2B en compras públicas** (SEACE, Perú). Scrapers en Apify (Playwright + proxy residencial) buscan ~20 palabras clave varias veces al día y envían los resultados a este webhook. n8n deduplica por ID de procedimiento, agrupa por palabra clave y envía un reporte HTML al equipo comercial. Cada oportunidad trae un botón que abre el formulario de descarga **precargado** con los datos del procedimiento.

## Integraciones

- Gmail
- JavaScript (Code)
- SEACE
- Webhooks

## Nodos principales

<details><summary>Ver lista</summary>

1. Webhook - Resultados SEACE
1. Armar Email
1. ¿Hay vigentes?
1. Sin vigentes (log)
1. Enviar Gmail
1. Enviar Gmail1
1. Sin vigentes (log)1

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `gmailOAuth2`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
