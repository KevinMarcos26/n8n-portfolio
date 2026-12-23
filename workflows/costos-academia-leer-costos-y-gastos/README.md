# Costos Academia: leer costos y gastos

**Categoría:** Gestión interna (tareas, horas, propuestas y finanzas)  
**Nodos:** 6  
**Disparador:** Llamado por otro flujo (subflujo)

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#costos-academia-leer-costos-y-gastos)

## Qué hace

Subflujo que lee la hoja de costos y gastos fijos y devuelve categorías, ítems y fechas de pago estructurados.

## Integraciones

- HTTP / APIs REST
- JavaScript (Code)
- Subflujos

## Nodos principales

<details><summary>Ver lista</summary>

1. Al ser llamado por otro flujo
1. Normalizar entrada
1. Leer hoja de costos
1. Interpretar hoja
1. Return costos y gastos

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `googleSheetsOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
