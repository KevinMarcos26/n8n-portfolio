# Base Normativa · Servidor MCP para agentes

**Categoría:** Base normativa y agentes de IA (RAG + MCP)  
**Nodos:** 6  
**Disparador:** Servidor MCP

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#base-normativa-servidor-mcp-para-agentes)

## Qué hace

Servidor MCP protegido con token que conecta agentes de OpenAI con la carpeta de Drive de la base normativa (listar, buscar y leer).

## Integraciones

- Herramientas del agente
- Servidor MCP

## Nodos principales

<details><summary>Ver lista</summary>

1. Servidor MCP Base Normativa
1. listar_documentos
1. buscar_en_base
1. leer_documento
1. obtener_rtf

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `httpBearerAuth`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
