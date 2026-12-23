# 🔎 Tareas: revisar tarea

**Categoría:** Gestión interna (tareas, horas, propuestas y finanzas)  
**Nodos:** 13  
**Disparador:** Formulario

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#tareas-revisar-tarea)

## Qué hace

Formulario para revisar tareas completadas: marcarlas como revisadas o devolverlas con comentario y aviso por correo.

## Integraciones

- Formularios n8n
- Gmail
- HTTP / APIs REST
- JavaScript (Code)

## Nodos principales

<details><summary>Ver lista</summary>

1. Formulario revisar tareas
1. Leer tareas y listas
1. Validar sesión
1. ¿Hay tareas por revisar?
1. Detalle de la revisión
1. Releer tareas
1. Preparar revisión
1. ¿Datos válidos?
1. Guardar revisión
1. ¿Tiene correo?
1. Avisar a la persona
1. Revisión guardada
1. No se pudo revisar

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `gmailOAuth2`
   - `googleSheetsOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
