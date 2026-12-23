# Recepción de Leads de Chat Level

**Categoría:** CRM, ventas y cobranza  
**Nodos:** 4  
**Disparador:** Webhook, respondToWebhook

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#recepcion-de-leads-de-chat-level)

## Qué hace

Webhook que recibe los leads capturados por el chatbot de ChatLevel y los crea como contactos en **Google Contacts**, respondiendo al webhook al terminar.

## Integraciones

- Google Contacts
- Webhooks

## Nodos principales

<details><summary>Ver lista</summary>

1. Create a contact
1. Webhook
1. Respond to Webhook
1. No Operation, do nothing

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `googleContactsOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
