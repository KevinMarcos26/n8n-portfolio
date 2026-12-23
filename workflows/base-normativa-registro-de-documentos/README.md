# Base Normativa · Registro de documentos

**Categoría:** Base normativa y agentes de IA (RAG + MCP)  
**Nodos:** 28  
**Disparador:** Manual, Llamado por otro flujo (subflujo)

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#base-normativa-registro-de-documentos)

## Qué hace

Inventaría los documentos tributarios y laborales de la base, los clasifica con las listas de fuentes oficiales y llena una hoja de registro.

## Integraciones

- Esperas y aprobaciones
- Google Drive
- HTTP / APIs REST
- JavaScript (Code)
- SUNAT
- Subflujos

## Nodos principales

<details><summary>Ver lista</summary>

1. Generar registro
1. Clasificar documentos
1. ¿Escribir en la hoja?
1. Agregar filas si faltan
1. Limpiar filas del registro
1. Escribir registro
1. Resumen para revisar
1. Listar Tributario
1. Listar Informes SUNAT
1. Listar RTF
1. Listar Laboral
1. Buscar carpetas y accesos por tema
1. Comparar accesos
1. ¿Crear o quitar?
1. Crear acceso directo
1. Esperar y reintentar acceso
1. Reintentar acceso directo
1. Registrar error de acceso
1. Quitar acceso obsoleto
1. Resumen de accesos
1. Descripciones RTF
1. Listar R.S. SUNAT
1. Desde la actualización mensual
1. Resultado para el informe
1. Direcciones de índices SUNAT
1. Bajar índices SUNAT
1. Pausa de 5 s (índices)
1. Leer índices SUNAT

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `googleDriveOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
