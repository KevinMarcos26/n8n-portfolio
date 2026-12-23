# 🔧 WhatsApp - Gasto y mensajes (herramienta del chat)

**Categoría:** Inteligencia artificial  
**Nodos:** 5  
**Disparador:** Llamado por otro flujo (subflujo)

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#whatsapp-gasto-y-mensajes-herramienta-del-chat)

## Qué hace

Herramienta del chat de IA: consulta mensajes y gasto de WhatsApp Business por rango de fechas y convierte el gasto a soles.

## Integraciones

- HTTP / APIs REST
- JavaScript (Code)
- Meta Graph API
- Subflujos

## Nodos principales

<details><summary>Ver lista</summary>

1. Cuando lo llama el chat
1. Preparar consultas WhatsApp
1. WhatsApp API (batch)
1. Sumar y convertir a soles
1. Elegir cuenta de WhatsApp

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `facebookGraphApi`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
