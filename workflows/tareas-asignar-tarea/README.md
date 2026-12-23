# 📝 Tareas: asignar tarea

**Categoría:** Gestión interna (tareas, horas, propuestas y finanzas)  
**Nodos:** 13  
**Disparador:** Formulario

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#tareas-asignar-tarea)

## Qué hace

Formulario del portal para asignar tareas: valida la sesión, guarda la tarea en una hoja y envía un correo con botón para completarla.

## Integraciones

- Formularios n8n
- Gmail
- HTTP / APIs REST
- JavaScript (Code)

## Nodos principales

<details><summary>Ver lista</summary>

1. Formulario asignar tarea
1. Leer listas
1. Validar sesión
1. ¿Sesión válida?
1. Detalle de la asignación
1. Leer tareas
1. Preparar tarea
1. ¿Datos válidos?
1. Guardar tarea
1. ¿Tiene correo?
1. Avisar a la persona
1. Tarea asignada
1. No se pudo asignar

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `gmailOAuth2`
   - `googleSheetsOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
