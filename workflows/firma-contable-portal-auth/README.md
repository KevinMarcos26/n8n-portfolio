# 🔐 Firma Contable - Portal & Auth

**Categoría:** Dashboards y paneles  
**Nodos:** 10  
**Disparador:** Webhook, respondToWebhook

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#firma-contable-portal-auth)

## Qué hace

Portal con acceso por correo y contraseña (token de 12 h) que enlaza el panel y los formularios internos sin pedir otra clave.

## Integraciones

- JavaScript (Code)
- Webhooks

## Nodos principales

<details><summary>Ver lista</summary>

1. GET Portal
1. Revisar token
1. ¿Sesión válida?
1. Página del portal
1. Enviar portal
1. Página de acceso
1. Enviar acceso
1. POST Login
1. Validar acceso
1. Responder acceso

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
3. Prueba con una ejecución manual antes de activarlo.
