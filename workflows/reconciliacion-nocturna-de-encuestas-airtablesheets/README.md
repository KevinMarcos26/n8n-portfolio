# Reconciliación nocturna de encuestas (Airtable→Sheets)

**Categoría:** Encuestas y datos académicos  
**Nodos:** 13  
**Disparador:** Programado (cron)

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#reconciliacion-nocturna-de-encuestas-airtablesheets)

## Qué hace

Cada noche compara Airtable con Google Sheets y completa las respuestas de encuestas que no se sincronizaron.

## Integraciones

- Airtable
- Esperas y aprobaciones
- Gmail
- Google Sheets
- HTTP / APIs REST
- JavaScript (Code)
- Procesamiento por lotes
- Programación (cron)

## Nodos principales

<details><summary>Ver lista</summary>

1. Disparador nocturno
1. Tablas a revisar
1. Armar reporte
1. Enviar correo
1. Sheets pestaña
1. Comparar
1. Por tabla
1. Airtable registros
1. Wait
1. Leer encabezados
1. Recolectar filas
1. Por fila
1. Cargar fila

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `airtableOAuth2Api`
   - `gmailOAuth2`
   - `googleSheetsOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
