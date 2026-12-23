# Academia - Portal & Auth 2.0

**Categoría:** Dashboards y paneles  
**Nodos:** 11  
**Disparador:** respondToWebhook, Webhook

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#academia-portal-auth-2-0)

## Qué hace

**Portal interno con login** construido solo con n8n: página de login, validación de credenciales, emisión de un token firmado con HMAC y verificación del token en cada visita al portal (que enlaza a los dashboards y herramientas del equipo).

## Integraciones

- JavaScript (Code)
- Webhooks

## Nodos principales

<details><summary>Ver lista</summary>

1. Respond: Portal HTML
1. GET Portal
1. Code: Portal HTML1
1. Code: Check Token
1. IF: Authenticated?
1. Code: Login HTML
1. Respond: Login Page
1. POST Login
1. Code: Validate Login
1. Respond: Auth Result
1. Code: Tarjeta de costos

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
3. Prueba con una ejecución manual antes de activarlo.
