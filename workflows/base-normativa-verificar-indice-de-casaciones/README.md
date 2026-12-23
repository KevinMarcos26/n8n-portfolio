# Base Normativa · Verificar índice de casaciones

**Categoría:** Base normativa y agentes de IA (RAG + MCP)  
**Nodos:** 6  
**Disparador:** Webhook

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#base-normativa-verificar-indice-de-casaciones)

## Qué hace

Solo lectura: cuenta cuadernillos y fallos por año y lista faltantes, filas descuadradas y documentos repetidos.

## Integraciones

- HTTP / APIs REST
- JavaScript (Code)
- Webhooks

## Nodos principales

<details><summary>Ver lista</summary>

1. Iniciar
1. Hojas
1. Leer Cuadernillos
1. Leer columna Cuadernillo de Fallos
1. Listar Docs
1. Resumen

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `googleDriveOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
