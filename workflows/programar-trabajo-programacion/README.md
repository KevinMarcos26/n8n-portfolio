# 📅 Programar trabajo - Programación

**Categoría:** Gestión interna (tareas, horas, propuestas y finanzas)  
**Nodos:** 15  
**Disparador:** Formulario

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#programar-trabajo-programacion)

## Qué hace

Formulario para programar horas por colaborador, proyecto y día: reparte rangos, salta feriados y avisa sobrecargas.

## Integraciones

- Esperas y aprobaciones
- Formularios n8n
- HTTP / APIs REST
- JavaScript (Code)

## Nodos principales

<details><summary>Ver lista</summary>

1. Formulario programación
1. Leer listas
1. Armar página 2
1. Detalle de la programación
1. Leer programación actual
1. Preparar programación
1. ¿Datos válidos?
1. Guardar en Programación
1. Esperar
1. Releer Programación
1. Verificar programación
1. ¿Quedó guardado?
1. Programación guardada
1. No se pudo guardar todo
1. Datos por corregir

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `googleSheetsOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
