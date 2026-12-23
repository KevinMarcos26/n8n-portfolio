# 🔄 Cambio de estado de propuesta - Propuestas

**Categoría:** Gestión interna (tareas, horas, propuestas y finanzas)  
**Nodos:** 18  
**Disparador:** Formulario

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#cambio-de-estado-de-propuesta-propuestas)

## Qué hace

Formulario para cambiar el estado de una propuesta; si se gana crea el servicio vinculado y si se pierde exige el motivo.

## Integraciones

- Esperas y aprobaciones
- Formularios n8n
- HTTP / APIs REST
- JavaScript (Code)

## Nodos principales

<details><summary>Ver lista</summary>

1. Formulario cambio de estado
1. Leer propuestas abiertas
1. Armar página 2
1. Elegir propuesta
1. Validar cambio
1. ¿Datos válidos?
1. Leer hoja actual
1. Preparar cambio
1. ¿Se puede guardar?
1. Guardar cambio
1. Esperar
1. Releer hoja
1. Verificar cambio
1. Resultado
1. Estado actualizado
1. No se pudo guardar
1. No se puede cambiar
1. Datos por corregir

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `googleSheetsOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
