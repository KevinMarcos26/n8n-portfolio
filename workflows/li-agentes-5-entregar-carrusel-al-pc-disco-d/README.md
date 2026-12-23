# LI Agentes 5 · Entregar carrusel al PC (disco D)

**Categoría:** Agentes de contenido (YouTube y LinkedIn)  
**Nodos:** 4  
**Disparador:** Webhook, respondToWebhook

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#li-agentes-5-entregar-carrusel-al-pc-disco-d)

## Qué hace

Webhook con token que devuelve las slides de un post de carrusel para que un script local arme el PDF.

## Integraciones

- Data Tables de n8n
- Webhooks
- YouTube

## Nodos principales

<details><summary>Ver lista</summary>

1. Pedido desde el PC
1. Leer post
1. Enviar slides al PC

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
3. Prueba con una ejecución manual antes de activarlo.
