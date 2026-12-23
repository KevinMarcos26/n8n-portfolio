# Base Normativa · Cargar normas desde lista

**Categoría:** Base normativa y agentes de IA (RAG + MCP)  
**Nodos:** 38  
**Disparador:** Webhook

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#base-normativa-cargar-normas-desde-lista)

## Qué hace

Carga normas oficiales desde una lista (PDF tal cual, HTML convertido a Google Doc), con vista previa y control de duplicados.

## Integraciones

- Esperas y aprobaciones
- Extracción de archivos
- Google Drive
- HTTP / APIs REST
- JavaScript (Code)
- Procesamiento por lotes
- SUNAT
- Webhooks

## Nodos principales

<details><summary>Ver lista</summary>

1. Iniciar
1. Lista
1. Buscar en carpeta
1. Marcar existentes
1. Descargar
1. Preparar
1. ¿Es PDF?
1. Leer PDF
1. Resumen PDF
1. ¿Guardar PDF?
1. Subir PDF
1. Resultado PDF
1. ¿Guardar texto?
1. Crear Doc
1. Resultado texto
1. Crear carpeta
1. Buscar carpeta
1. ¿Falta la carpeta?
1. Crear carpeta en Drive
1. Subir de a uno
1. Esperar 5 s (PDF)
1. Crear de a uno
1. Esperar 5 s (Doc)
1. ¿Escaneado?
1. Armar OCR
1. OCR de a uno
1. Subir con OCR
1. Esperar 5 s (OCR)
1. Resultado OCR
1. Leer textos
1. Ids a leer
1. Exportar texto
1. Resumen textos
1. Bajar de a uno
1. Unir datos
1. Esperar 5 s (descarga)
1. Crear Doc vacío
1. Crear Doc en Drive

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `googleDriveOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
