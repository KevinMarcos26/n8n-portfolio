# Base Normativa · Operaciones Drive (subflujo)

**Categoría:** Base normativa y agentes de IA (RAG + MCP)  
**Nodos:** 26  
**Disparador:** Llamado por otro flujo (subflujo)

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#base-normativa-operaciones-drive-subflujo)

## Qué hace

Subflujo del servidor MCP: lista, busca y lee documentos solo dentro de la carpeta de Drive de la base normativa.

## Integraciones

- Extracción de archivos
- HTTP / APIs REST
- JavaScript (Code)
- Subflujos

## Nodos principales

<details><summary>Ver lista</summary>

1. Entrada desde MCP
1. Listar carpetas nivel 1
1. Listar carpetas nivel 2
1. Preparar consultas
1. Según acción
1. Listar documentos
1. Respuesta listar
1. Buscar documentos
1. Respuesta buscar
1. Obtener metadatos
1. ¿Está dentro de la base?
1. Según tipo de archivo
1. Exportar Google Doc como texto
1. Descargar PDF
1. Extraer texto del PDF
1. Descargar archivo de texto
1. Respuesta formato no soportado
1. Respuesta acceso denegado
1. Respuesta acción inválida
1. Respuesta error
1. Respuesta leer
1. Buscar informes SUNAT
1. Buscar RTF del Tribunal Fiscal
1. Buscar casaciones El Peruano
1. Buscar R.S. de SUNAT

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `googleDriveOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
