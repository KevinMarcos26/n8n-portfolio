# Automatización de Calendario

**Categoría:** Operaciones y utilidades  
**Nodos:** 3  
**Disparador:** Manual

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#automatizacion-de-calendario)

## Qué hace

Prueba de concepto para crear eventos en **Google Calendar** desde n8n.

## Integraciones

- Google Calendar

## Nodos principales

<details><summary>Ver lista</summary>

1. When clicking ‘Execute workflow’
1. Create an event
1. No Operation, do nothing

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `googleCalendarOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
