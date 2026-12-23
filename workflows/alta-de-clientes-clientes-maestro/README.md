# 🧾 Alta de clientes - Clientes maestro

**Categoría:** Gestión interna (tareas, horas, propuestas y finanzas)  
**Nodos:** 15  
**Disparador:** Formulario

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#alta-de-clientes-clientes-maestro)

## Qué hace

Formulario de alta de clientes con código automático, validación de RUC, bloqueo de duplicados y control de altas simultáneas.

## Integraciones

- Esperas y aprobaciones
- Formularios n8n
- HTTP / APIs REST
- JavaScript (Code)

## Nodos principales

<details><summary>Ver lista</summary>

1. Formulario de alta
1. Validar datos
1. ¿Datos válidos?
1. Leer clientes
1. Preparar alta
1. ¿Ya existe el RUC?
1. Cliente ya existe
1. Guardar cliente
1. Esperar altas simultáneas
1. Releer clientes
1. Verificar alta
1. Resultado
1. Cliente registrado
1. No se pudo registrar
1. Datos por corregir

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `googleSheetsOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
