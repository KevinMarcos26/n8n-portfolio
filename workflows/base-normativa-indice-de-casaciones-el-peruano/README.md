# Base Normativa · Índice de casaciones El Peruano

**Categoría:** Base normativa y agentes de IA (RAG + MCP)  
**Nodos:** 29  
**Disparador:** Webhook, Llamado por otro flujo (subflujo)

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#base-normativa-indice-de-casaciones-el-peruano)

## Qué hace

Arma el índice de casaciones de El Peruano 2015-2026: hojas por año y documentos con los fallos de fondo para los agentes.

## Integraciones

- El Peruano
- Esperas y aprobaciones
- Extracción de archivos
- Google Drive
- HTTP / APIs REST
- JavaScript (Code)
- Procesamiento por lotes
- Subflujos
- Webhooks

## Nodos principales

<details><summary>Ver lista</summary>

1. Iniciar
1. ¿Preparar hojas y carpetas?
1. Ubicar base
1. Crear carpeta del índice
1. Crear carpeta de los agentes
1. Años
1. Crear hoja
1. Dar formato
1. Encabezados
1. Resultado de la preparación
1. Lista de cuadernillos
1. Resumen
1. Procesar cuadernillo (subflujo)
1. Uno por uno
1. Un cuadernillo
1. Preparar
1. Cuadernillos hechos
1. ¿Hay que procesarlo?
1. Descargar cuadernillo
1. Extraer texto
1. Indexar
1. ¿Guardar?
1. Crear Doc
1. Agregar filas
1. Registrar cuadernillo
1. Resultado
1. Sin guardar
1. Ya estaba
1. Esperar 5 s

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `googleDriveOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
