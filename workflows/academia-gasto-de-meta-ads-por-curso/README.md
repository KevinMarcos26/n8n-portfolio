# 📈 Academia - Gasto de Meta Ads por curso

**Categoría:** Dashboards y paneles  
**Nodos:** 6  
**Disparador:** Programado (cron)

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#academia-gasto-de-meta-ads-por-curso)

## Qué hace

Cada día trae de la Graph API el gasto mensual por conjunto de anuncios y actualiza el presupuesto con el curso sugerido por palabras clave.

## Integraciones

- HTTP / APIs REST
- JavaScript (Code)
- Meta Graph API
- Programación (cron)

## Nodos principales

<details><summary>Ver lista</summary>

1. Todos los días 6:30
1. Traer gasto de Meta
1. Leer hoja Meta Ads y Cursos
1. Armar filas de Meta Ads
1. Guardar en la hoja Meta Ads

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `facebookGraphApi`
   - `googleSheetsOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
