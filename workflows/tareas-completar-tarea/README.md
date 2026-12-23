# ✅ Tareas: completar tarea

**Categoría:** Gestión interna (tareas, horas, propuestas y finanzas)  
**Nodos:** 15  
**Disparador:** Formulario

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#tareas-completar-tarea)

## Qué hace

Formulario al que se entra desde el correo de la tarea: pide horas y comentario, la marca como completada y avisa a quien la asignó.

## Integraciones

- Formularios n8n
- Gmail
- HTTP / APIs REST
- JavaScript (Code)

## Nodos principales

<details><summary>Ver lista</summary>

1. Formulario completar tarea
1. Leer tarea
1. Buscar tarea
1. ¿Tarea encontrada?
1. Horas de la tarea
1. Releer IDs
1. Preparar cierre
1. ¿Datos válidos?
1. Guardar cierre
1. ¿Avisar a quien la asignó?
1. Avisar a quien la asignó
1. Tarea completada
1. No se pudo completar
1. ¿Avisar a revisores?
1. Avisar a revisores

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `gmailOAuth2`
   - `googleSheetsOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
