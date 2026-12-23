# Base Normativa · Mensual · Guardar documentos

**Categoría:** Base normativa y agentes de IA (RAG + MCP)  
**Nodos:** 16  
**Disparador:** Llamado por otro flujo (subflujo), Manual

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#base-normativa-mensual-guardar-documentos)

## Qué hace

Subflujo del mantenimiento mensual: revisa duplicados, descarga con reintentos y sube a Drive como PDF o Google Doc (con OCR).

## Integraciones

- El Peruano
- Esperas y aprobaciones
- HTTP / APIs REST
- JavaScript (Code)
- Procesamiento por lotes
- SUNAT
- Subflujos

## Nodos principales

<details><summary>Ver lista</summary>

1. Recibir documentos
1. Preparar lista
1. Resumen
1. ¿Ya está en Drive?
1. Descargar
1. ¿Subir?
1. Iniciar subida
1. Unir sesión
1. Subir archivo
1. Resultado de la subida
1. Esperar 5 s
1. De a uno
1. Resultado sin subir
1. Esperar 2 s
1. Probar a mano
1. Datos de prueba

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `googleDriveOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
