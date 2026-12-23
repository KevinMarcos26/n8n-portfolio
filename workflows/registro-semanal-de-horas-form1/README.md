# ⏱️ Registro semanal de horas - Form1

**Categoría:** Gestión interna (tareas, horas, propuestas y finanzas)  
**Nodos:** 15  
**Disparador:** Formulario

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#registro-semanal-de-horas-form1)

## Qué hace

Formulario público de dos páginas que registra horas semanales por proyecto y bloquea semanas duplicadas.

## Integraciones

- Esperas y aprobaciones
- Formularios n8n
- HTTP / APIs REST
- JavaScript (Code)

## Nodos principales

<details><summary>Ver lista</summary>

1. Formulario horas
1. Leer colaboradores y proyectos
1. Armar página 2
1. Registrar horas
1. Leer registros actuales
1. Preparar registro
1. ¿Datos válidos?
1. Guardar en Form1
1. Horas guardadas
1. Datos por corregir
1. Esperar
1. Releer Form1
1. Verificar registro
1. Resultado
1. No se pudo guardar

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `googleSheetsOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
