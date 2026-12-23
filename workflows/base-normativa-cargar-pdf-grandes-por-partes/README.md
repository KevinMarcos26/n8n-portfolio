# Base Normativa · Cargar PDF grandes por partes

**Categoría:** Base normativa y agentes de IA (RAG + MCP)  
**Nodos:** 60  
**Disparador:** Webhook

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#base-normativa-cargar-pdf-grandes-por-partes)

## Qué hace

Descarga PDF oficiales grandes por partes (Range) y los sube con OCR como Google Docs; incluye utilidades de renombre y limpieza.

## Integraciones

- Esperas y aprobaciones
- Extracción de archivos
- HTTP / APIs REST
- JavaScript (Code)
- Procesamiento por lotes
- Webhooks

## Nodos principales

<details><summary>Ver lista</summary>

1. Iniciar
1. Boletines
1. Descargar boletín
1. Extraer texto del boletín
1. Listar RTF guardadas
1. Leer RTF de los boletines
1. Comprobar PDF
1. Publicadas
1. Resumen
1. Iniciar subida con OCR
1. Partes
1. Descargar parte
1. Unir partes
1. Subir PDF y convertir con OCR
1. Anotar
1. De a 1
1. Leer texto convertido
1. Renombrar
1. Lista a renombrar
1. Buscar archivo
1. Preparar nombre
1. Cambiar nombre
1. Resumen del renombre
1. Corregir descripción
1. Buscar por nombre
1. Cambiar descripción
1. Mandar a la papelera
1. Ver archivos de la RTF
1. Mover a la papelera
1. Reintentar OCR
1. Texto actual del documento
1. Tamaño del PDF
1. Partes del PDF
1. Bajar parte del PDF
1. Unir el PDF
1. Texto propio del PDF
1. Diagnóstico
1. Buscar en carpeta
1. Lista de búsquedas
1. Buscar archivos
1. Resultados
1. Revisar texto
1. Ids a revisar
1. ¿Es PDF?
1. Bajar PDF de Drive
1. Texto del PDF
1. Exportar Doc a texto
1. Revisar contenido
1. Reemplazar texto
1. Tamaño del PDF oficial
1. Tramos del PDF oficial
1. Bajar tramo del PDF oficial
1. Unir el PDF oficial
1. Texto del PDF oficial
1. Preparar texto nuevo
1. Reemplazar contenido del Doc
1. Leer Doc reemplazado
1. Resultado del reemplazo
1. Actualizar nombre y descripción
1. Esperar 8 s (OCR)

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `googleDriveOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
