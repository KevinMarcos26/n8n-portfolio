# Base Normativa · Mensual · RTF del Tribunal Fiscal

**Categoría:** Base normativa y agentes de IA (RAG + MCP)  
**Nodos:** 15  
**Disparador:** Llamado por otro flujo (subflujo), Manual

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#base-normativa-mensual-rtf-del-tribunal-fiscal)

## Qué hace

Busca los boletines recientes del Tribunal Fiscal, extrae las resoluciones citadas y envía a guardar las que faltan en la base.

## Integraciones

- Esperas y aprobaciones
- Extracción de archivos
- HTTP / APIs REST
- JavaScript (Code)
- Procesamiento por lotes
- Subflujos

## Nodos principales

<details><summary>Ver lista</summary>

1. Desde la actualización mensual
1. Buscar boletines
1. Juntar boletines
1. Listar RTF guardadas
1. Elegir RTF nuevas
1. ¿Solo listar?
1. Resumen
1. Guardar documentos
1. Descargar boletín
1. Leer texto del boletín
1. Sacar RTF del boletín
1. Esperar 10 s
1. De a un boletín
1. Probar a mano (solo lista)
1. Datos de prueba

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `googleDriveOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
