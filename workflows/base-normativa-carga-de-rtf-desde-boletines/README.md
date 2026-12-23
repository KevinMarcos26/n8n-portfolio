# Base Normativa · Carga de RTF desde boletines

**Categoría:** Base normativa y agentes de IA (RAG + MCP)  
**Nodos:** 19  
**Disparador:** Manual, Llamado por otro flujo (subflujo)

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#base-normativa-carga-de-rtf-desde-boletines)

## Qué hace

Lee los boletines del Tribunal Fiscal, extrae las resoluciones citadas (número, tema y sumilla) y carga con OCR las que faltan.

## Integraciones

- Extracción de archivos
- HTTP / APIs REST
- JavaScript (Code)
- Subflujos

## Nodos principales

<details><summary>Ver lista</summary>

1. Boletines
1. Descargar boletín
1. Extraer texto del boletín
1. Listar RTF ya guardadas
1. Leer RTF de los boletines
1. ¿Cargar?
1. Descargar PDF de la RTF
1. Unir PDF y sesión de subida
1. Iniciar subida con OCR
1. Subir PDF y convertir con OCR
1. Registrar error
1. Iniciar carga completa
1. Repartir en cadenas
1. Lanzar cadenas
1. Continuar (llamada interna)
1. Parámetros
1. Siguiente ronda
1. Llamar siguiente ronda
1. ¿Es un PDF?

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `googleDriveOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
