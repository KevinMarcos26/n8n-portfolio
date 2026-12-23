# SUS · Encuesta comunidad → ChatLevel

**Categoría:** CRM, ventas y cobranza  
**Nodos:** 17  
**Disparador:** Webhook

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#sus-encuesta-comunidad-chatlevel)

## Qué hace

Recibe cada respuesta de una encuesta de Google Forms (vía Apps Script), busca o crea el contacto en ChatLevel y dispara el flujo de bienvenida.

## Integraciones

- ChatLevel (CRM + WhatsApp)
- Data Tables de n8n
- Esperas y aprobaciones
- HTTP / APIs REST
- JavaScript (Code)
- Webhooks

## Nodos principales

<details><summary>Ver lista</summary>

1. Respuesta del formulario
1. Configuración ChatLevel
1. Normalizar respuesta
1. ¿Hay que escribirle por WhatsApp?
1. Buscar contacto en ChatLevel
1. ¿Ya existe en ChatLevel?
1. Usar contacto existente
1. Armar campos personalizados
1. Guardar campo en ChatLevel
1. Crear contacto en ChatLevel
1. Usar contacto nuevo
1. Sin WhatsApp: queda solo en la planilla
1. Esperar 3 segundos
1. Enviar flow de entrada
1. Wait
1. Registrar como comunidad

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
3. Prueba con una ejecución manual antes de activarlo.
