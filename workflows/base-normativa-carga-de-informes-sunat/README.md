# Base Normativa · Carga de informes SUNAT

**Categoría:** Base normativa y agentes de IA (RAG + MCP)  
**Nodos:** 13  
**Disparador:** Webhook

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#base-normativa-carga-de-informes-sunat)

## Qué hace

Carga los informes y oficios jurídicos de SUNAT (2015-2026) leyendo los índices anuales oficiales.

## Integraciones

- Google Drive
- HTTP / APIs REST
- JavaScript (Code)
- Procesamiento por lotes
- SUNAT
- Webhooks

## Nodos principales

<details><summary>Ver lista</summary>

1. Iniciar carga (webhook de prueba)
1. Años a cargar
1. Descargar índice anual
1. Leer índice
1. Subir informe a la carpeta
1. Armar índice del año
1. Crear índice anual
1. Registrar error
1. Listar informes guardados
1. Solo los que faltan
1. De a 3
1. Descargar por partes
1. Resumen de la carga

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `googleDriveOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
