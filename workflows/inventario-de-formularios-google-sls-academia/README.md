# Inventario de Formularios Google (SLS + Academia)

**Categoría:** Operaciones y utilidades  
**Nodos:** 8  
**Disparador:** Manual

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#inventario-de-formularios-google-sls-academia)

## Qué hace

Inventario de **Google Forms** de dos cuentas: lista los formularios de cada cuenta en Google Drive, los etiqueta, los une y los escribe en una hoja de cálculo nueva.

## Integraciones

- Google Drive
- Google Sheets

## Nodos principales

<details><summary>Ver lista</summary>

1. Ejecutar inventario
1. Crear hoja de inventario
1. Listar formularios SLS
1. Etiquetar cuenta SLS
1. Unir formularios
1. Listar formularios Academia
1. Etiquetar cuenta Academia
1. Escribir formularios

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `googleDriveOAuth2Api`
   - `googleSheetsOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
