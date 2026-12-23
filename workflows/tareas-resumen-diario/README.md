# 📧 Tareas: resumen diario

**Categoría:** Gestión interna (tareas, horas, propuestas y finanzas)  
**Nodos:** 4  
**Disparador:** Programado (cron)

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#tareas-resumen-diario)

## Qué hace

De lunes a viernes envía a cada colaborador un correo con sus tareas vencidas, de hoy y por vencer, con botón para completarlas.

## Integraciones

- Gmail
- HTTP / APIs REST
- JavaScript (Code)
- Programación (cron)

## Nodos principales

<details><summary>Ver lista</summary>

1. Días hábiles 8:00 a. m.
1. Leer tareas y ajustes
1. Armar correos
1. Enviar resumen

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `gmailOAuth2`
   - `googleSheetsOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
