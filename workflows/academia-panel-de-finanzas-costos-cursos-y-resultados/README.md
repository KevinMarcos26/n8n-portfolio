# 📅 Academia - Panel de finanzas (costos, cursos y resultados)

**Categoría:** Dashboards y paneles  
**Nodos:** 25  
**Disparador:** Webhook, respondToWebhook

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#academia-panel-de-finanzas-costos-cursos-y-resultados)

## Qué hace

Panel de finanzas con pestañas de costos, cursos y estado de resultados, más una API para editar; al crear un curso agenda sus clases en Google Calendar.

## Integraciones

- HTTP / APIs REST
- JavaScript (Code)
- Subflujos
- Webhooks

## Nodos principales

<details><summary>Ver lista</summary>

1. GET Panel de costos
1. Enviar página del panel
1. POST API de costos
1. Validar solicitud
1. ¿Sesión y datos válidos?
1. Leer costos y gastos
1. Preparar cambio
1. ¿Hay que escribir en la hoja?
1. Guardar en la hoja
1. Responder guardado
1. Responder
1. Responder error técnico
1. ¿Costos o cursos?
1. Leer cursos
1. Preparar cursos
1. ¿Guardar el curso?
1. Guardar curso en la hoja
1. Responder curso guardado
1. ¿Crear evento en Calendar?
1. Crear evento en Calendar
1. Anotar evento en la hoja
1. Responder curso y evento
1. Responder evento sin anotar
1. Responder curso sin evento

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `googleCalendarOAuth2Api`
   - `googleSheetsOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
