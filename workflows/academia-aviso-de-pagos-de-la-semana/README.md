# 📧 Academia - Aviso de pagos de la semana

**Categoría:** Gestión interna (tareas, horas, propuestas y finanzas)  
**Nodos:** 5  
**Disparador:** Programado (cron)

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#academia-aviso-de-pagos-de-la-semana)

## Qué hace

Cada lunes lee la hoja de costos con un subflujo y envía por correo los pagos de la semana al equipo.

## Integraciones

- Gmail
- JavaScript (Code)
- Programación (cron)
- Subflujos

## Nodos principales

<details><summary>Ver lista</summary>

1. Cada lunes 8:00 (Lima)
1. Leer costos y gastos
1. Armar correo semanal
1. Enviar aviso a Director, Analista y Gerente

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `gmailOAuth2`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
