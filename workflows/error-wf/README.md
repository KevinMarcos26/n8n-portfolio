# Error WF

**Categoría:** Operaciones y utilidades  
**Nodos:** 3  
**Disparador:** Error de otro flujo

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#error-wf)

## Qué hace

**Flujo central de manejo de errores**: lo usan los demás flujos como *Error Workflow* y envía un email con el detalle cada vez que una ejecución en producción falla.

## Integraciones

- Error Trigger
- Gmail

## Nodos principales

<details><summary>Ver lista</summary>

1. Error Trigger
1. Send a message
1. No Operation, do nothing

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `gmailOAuth2`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
