# Listar Sheets (detección de respuestas vinculadas)

**Categoría:** Operaciones y utilidades  
**Nodos:** 6  
**Disparador:** Manual

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#listar-sheets-deteccion-de-respuestas-vinculadas)

## Qué hace

Lista las hojas de cálculo de dos cuentas de Google Drive y las etiqueta para detectar cuáles están vinculadas como respuestas de formularios.

## Integraciones

- Google Drive

## Nodos principales

<details><summary>Ver lista</summary>

1. Ejecutar
1. Listar hojas SLS
1. Tag SLS
1. Unir hojas
1. Listar hojas Academia
1. Tag Academia

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `googleDriveOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
