# Base Normativa · Carga adicional de documentos (2)

**Categoría:** Base normativa y agentes de IA (RAG + MCP)  
**Nodos:** 13  
**Disparador:** Webhook

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#base-normativa-carga-adicional-de-documentos-2)

## Qué hace

Segunda carga de la base: NIIF y NIC vigentes, convenios de doble imposición, índices y boletines de jurisprudencia.

## Integraciones

- Google Drive
- HTTP / APIs REST
- JavaScript (Code)
- SUNAT
- Webhooks

## Nodos principales

<details><summary>Ver lista</summary>

1. Iniciar carga adicional (webhook de prueba)
1. Lista de documentos
1. Según tipo
1. Descargar PDF oficial
1. Subir PDF a la carpeta
1. Descargar página oficial
1. Convertir página a texto
1. Crear documento de texto
1. Descargar PDF escaneado
1. Subir PDF escaneado
1. Convertir a Google Doc con OCR
1. Enviar PDF escaneado a la papelera
1. Registrar error

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `googleDriveOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
