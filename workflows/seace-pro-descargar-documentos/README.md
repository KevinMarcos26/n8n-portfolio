# SEACE PRO - Descargar Documentos

**Categoría:** Prospección y generación de leads  
**Nodos:** 8  
**Disparador:** Formulario, Webhook

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#seace-pro-descargar-documentos)

## Qué hace

Versión para **SEACE PRO** (procedimientos de más de 8 UIT): el formulario recibe ID de referencia, entidad y servicio, ejecuta un actor de Apify que busca el procedimiento con varias estrategias y descarga todos sus documentos, y n8n los envía por correo como adjuntos.

## Integraciones

- Apify
- Formularios n8n
- Gmail
- HTTP / APIs REST
- JavaScript (Code)
- SEACE
- Webhooks

## Nodos principales

<details><summary>Ver lista</summary>

1. Formulario SEACE PRO
1. Ejecutar Actor Apify SEACE PRO
1. Webhook - Documentos SEACE PRO
1. Decodificar Documentos Base64
1. ¿Hay documentos?
1. Enviar Gmail con Documentos
1. Notificar Sin Documentos
1. No Operation, do nothing

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `gmailOAuth2`
   - `httpHeaderAuth`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
