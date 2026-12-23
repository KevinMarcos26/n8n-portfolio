# Meet Drive a Vimeo

**Categoría:** Contenido y medios  
**Nodos:** 26  
**Disparador:** Webhook, respondToWebhook, Programado (cron)

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#meet-drive-a-vimeo)

## Qué hace

Publica automáticamente las **grabaciones de clases** en Vimeo: busca videos nuevos en Google Drive, los registra en una Data Table de n8n, los comparte y crea el video en Vimeo por *pull* (Vimeo descarga desde la URL), marcando cada clase como subida o con error. Incluye la validación del webhook de Zoom para grabaciones.

## Integraciones

- Data Tables de n8n
- Esperas y aprobaciones
- Google Drive
- HTTP / APIs REST
- JavaScript (Code)
- Procesamiento por lotes
- Programación (cron)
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
1. Schedule Trigger
1. Search files and folders
1. Buscar video en carpeta
1. Filtrar clases nuevas
1. Registrar clase
1. Compartir video
1. Preparar datos Vimeo
1. Marcar subido
1. Marcar error
1. Loop Over Items
1. No Operation, do nothing
1. Wait
1. Crear Video en Vimeo (Pull)2
1. Delete folder
1. Acortar título
1. Acortar título Zoom

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `googleDriveOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
