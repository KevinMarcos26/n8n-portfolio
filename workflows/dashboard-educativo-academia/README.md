# 🎓 Dashboard Educativo - Academia

**Categoría:** Dashboards y paneles  
**Nodos:** 6  
**Disparador:** Webhook, respondToWebhook

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#dashboard-educativo-academia)

## Qué hace

Dashboard educativo que unifica encuestas a docentes, iniciales y finales: satisfacción, programas, tendencia y voz del alumno.

## Integraciones

- HTTP / APIs REST
- JavaScript (Code)
- Webhooks
- Zoom

## Nodos principales

<details><summary>Ver lista</summary>

1. Webhook
1. Leer todas las encuestas
1. Unificar respuestas
1. Generar dashboard HTML
1. Responder con el dashboard
1. Agregar Plataforma y servicios

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `googleSheetsOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
