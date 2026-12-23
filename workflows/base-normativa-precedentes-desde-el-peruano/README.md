# Base Normativa · Precedentes desde El Peruano

**Categoría:** Base normativa y agentes de IA (RAG + MCP)  
**Nodos:** 12  
**Disparador:** Webhook

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#base-normativa-precedentes-desde-el-peruano)

## Qué hace

Indexa separatas de El Peruano (precedentes, plenos y casaciones), las divide por código y guarda recortes como Google Docs.

## Integraciones

- El Peruano
- Esperas y aprobaciones
- Extracción de archivos
- Google Drive
- HTTP / APIs REST
- JavaScript (Code)
- Procesamiento por lotes
- Webhooks

## Nodos principales

<details><summary>Ver lista</summary>

1. Iniciar
1. Ediciones
1. Resumen
1. Descargar separata
1. Extraer texto
1. Indexar
1. De a 3
1. Documentos a guardar
1. Crear documento
1. Segmentar
1. Recortes por número
1. Esperar 5 s

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `googleDriveOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
