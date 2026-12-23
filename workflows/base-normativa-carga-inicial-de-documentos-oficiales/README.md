# Base Normativa · Carga inicial de documentos oficiales

**Categoría:** Base normativa y agentes de IA (RAG + MCP)  
**Nodos:** 10  
**Disparador:** Webhook

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#base-normativa-carga-inicial-de-documentos-oficiales)

## Qué hace

Descarga normas oficiales (SUNAT, MEF, El Peruano) y las sube a las subcarpetas de la base en Google Drive.

## Integraciones

- El Peruano
- Google Drive
- HTTP / APIs REST
- JavaScript (Code)
- SUNAT
- Webhooks

## Nodos principales

<details><summary>Ver lista</summary>

1. Lista de documentos
1. Según tipo
1. Descargar PDF oficial
1. Subir PDF a la carpeta
1. Descargar página oficial
1. Convertir página a texto
1. Crear documento de texto
1. Registrar error
1. Iniciar carga (webhook de prueba)
1. Filtrar selección (opcional)

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `googleDriveOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
