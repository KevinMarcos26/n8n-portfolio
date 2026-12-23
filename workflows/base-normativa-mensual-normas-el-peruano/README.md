# Base Normativa · Mensual · Normas El Peruano

**Categoría:** Base normativa y agentes de IA (RAG + MCP)  
**Nodos:** 16  
**Disparador:** Llamado por otro flujo (subflujo), Manual

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#base-normativa-mensual-normas-el-peruano)

## Qué hace

Busca en El Peruano las normas del último mes, elige las tributarias, laborales y contables que faltan y las manda a guardar.

## Integraciones

- El Peruano
- Esperas y aprobaciones
- HTTP / APIs REST
- JavaScript (Code)
- Procesamiento por lotes
- Subflujos

## Nodos principales

<details><summary>Ver lista</summary>

1. Desde la actualización mensual
1. Parámetros
1. Secciones de El Peruano
1. Juntar resultados
1. Carpetas de la base
1. Carpetas de destino
1. Listar lo que ya está
1. Elegir normas
1. ¿Solo listar?
1. Resumen
1. Guardar documentos
1. Buscar en El Peruano
1. Esperar 3 s
1. De a una sección
1. Probar a mano (solo lista)
1. Datos de prueba

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `googleDriveOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
