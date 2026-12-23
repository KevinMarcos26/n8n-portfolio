# Zoom Recording to Vimeo (Pull) informes

**Categoría:** Contenido y medios  
**Nodos:** 10  
**Disparador:** Webhook, respondToWebhook

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#zoom-recording-to-vimeo-pull-informes)

## Qué hace

Webhook de Zoom que, cuando una grabación termina de procesarse, toma el MP4 y lo sube a **Vimeo por pull**. Incluye la validación de URL que exige Zoom.

## Integraciones

- HTTP / APIs REST
- JavaScript (Code)
- Vimeo
- Webhooks
- Zoom

## Nodos principales

<details><summary>Ver lista</summary>

1. Webhook
1. Es URL Validation?
1. Generar Token Validacion
1. Respond Validation
1. Respond OK
1. Es Recording Completed?
1. Crear Video en Vimeo (Pull)
1. Extraer MP

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
3. Prueba con una ejecución manual antes de activarlo.
