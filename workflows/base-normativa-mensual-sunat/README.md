# Base Normativa · Mensual · SUNAT

**Categoría:** Base normativa y agentes de IA (RAG + MCP)  
**Nodos:** 13  
**Disparador:** Llamado por otro flujo (subflujo), Manual

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#base-normativa-mensual-sunat)

## Qué hace

Revisa los índices de SUNAT del año, elige lo nuevo que falta en la base y lo manda a guardar.

## Integraciones

- Esperas y aprobaciones
- HTTP / APIs REST
- JavaScript (Code)
- Procesamiento por lotes
- SUNAT
- Subflujos

## Nodos principales

<details><summary>Ver lista</summary>

1. Desde la actualización mensual
1. Parámetros
1. Juntar índices
1. Listar lo que ya está
1. Elegir novedades
1. ¿Solo listar?
1. Resumen
1. Guardar documentos
1. Leer índice
1. Esperar 5 s
1. De a un índice
1. Probar a mano (solo lista)
1. Datos de prueba

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `googleDriveOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
