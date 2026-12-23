# Base Normativa · RTF por número (subflujo)

**Categoría:** Base normativa y agentes de IA (RAG + MCP)  
**Nodos:** 15  
**Disparador:** Llamado por otro flujo (subflujo)

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#base-normativa-rtf-por-numero-subflujo)

## Qué hace

Subflujo de un agente: busca una resolución del Tribunal Fiscal por número; si falta, descarga el PDF oficial, le aplica OCR y devuelve los párrafos pertinentes.

## Integraciones

- HTTP / APIs REST
- JavaScript (Code)
- Subflujos

## Nodos principales

<details><summary>Ver lista</summary>

1. Entrada desde MCP
1. Preparar RTF
1. ¿Número válido?
1. Respuesta número inválido
1. Buscar RTF guardada
1. ¿Ya está guardada?
1. Leer RTF
1. Descargar PDF del MEF
1. ¿Es un PDF?
1. Respuesta RTF no encontrada
1. Unir PDF y sesión de subida
1. Iniciar subida con OCR
1. Subir PDF y convertir con OCR
1. Respuesta RTF
1. Respuesta error de conversión

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `googleDriveOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
