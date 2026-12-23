# SEACE Cotizar - Descargar Archivos

**Categoría:** Prospección y generación de leads  
**Nodos:** 10  
**Disparador:** Formulario, Webhook

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#seace-cotizar-descargar-archivos)

## Qué hace

Formulario que dispara un actor de Apify para **descargar automáticamente los documentos de una contratación menor** en SEACE (requerimiento y archivos de la sección Cotizar). El actor devuelve los archivos en base64 a un webhook; n8n los convierte en adjuntos y los envía por Gmail (o avisa si no hubo archivos).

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

1. Formulario Búsqueda
1. Webhook - Archivos Descargados
1. Decodificar Archivos Base64
1. ¿Hay archivos?
1. Enviar Gmail con Archivos
1. Notificar Sin Archivos
1. No Operation, do nothing
1. No Operation, do nothing1
1. No Operation, do nothing3
1. Ejecutar Actor Apify SEACE Cotizar

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `gmailOAuth2`
   - `httpHeaderAuth`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
