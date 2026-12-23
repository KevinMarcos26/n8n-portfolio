# Sync Airtable-Sheets - Encuesta al Docente - Especializaciones (11c)

**Categoría:** Encuestas y datos académicos  
**Nodos:** 4  
**Disparador:** airtableTrigger

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#sync-airtable-sheets-encuesta-al-docente-especializaciones-1-2)

## Qué hace

Sincroniza las respuestas de la encuesta al docente (especializaciones, 11 criterios) de Airtable a Google Sheets.

## Integraciones

- Airtable
- Google Sheets
- JavaScript (Code)

## Nodos principales

<details><summary>Ver lista</summary>

1. Nuevo registro Airtable
1. Traer registro completo
1. Mapear a Sheet
1. Escribir en pestaña

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `airtableOAuth2Api`
   - `googleSheetsOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
