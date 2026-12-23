# Base Normativa · Verificar informes SUNAT

**Categoría:** Base normativa y agentes de IA (RAG + MCP)  
**Nodos:** 7  
**Disparador:** Manual

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#base-normativa-verificar-informes-sunat)

## Qué hace

Compara los informes guardados con los índices oficiales de SUNAT y devuelve los que faltan o sobran.

## Integraciones

- HTTP / APIs REST
- JavaScript (Code)
- SUNAT

## Nodos principales

<details><summary>Ver lista</summary>

1. Iniciar verificación
1. Listar carpeta Informes SUNAT
1. Comparar con índices SUNAT
1. Nombres página 1
1. Página 2
1. Nombres página 2
1. Página 3

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `googleDriveOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
