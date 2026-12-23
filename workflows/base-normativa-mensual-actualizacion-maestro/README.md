# Base Normativa · Mensual · Actualización (maestro)

**Categoría:** Base normativa y agentes de IA (RAG + MCP)  
**Nodos:** 21  
**Disparador:** Programado (cron), Manual

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#base-normativa-mensual-actualizacion-maestro)

## Qué hace

Orquestador mensual: corre los flujos de normas, SUNAT y Tribunal Fiscal, actualiza el registro y deja un informe en un Google Doc.

## Integraciones

- Esperas y aprobaciones
- Google Drive
- HTTP / APIs REST
- JavaScript (Code)
- Programación (cron)
- Subflujos

## Nodos principales

<details><summary>Ver lista</summary>

1. Cada mes: día 2, 2 a. m.
1. Parámetros
1. Buscar carpeta de informes
1. ¿Ya existe la carpeta?
1. Carpeta de informes
1. Paso 1 · Normas El Peruano
1. Pausa de 2 min (1)
1. Paso 2 · SUNAT
1. Pausa de 2 min (2)
1. Paso 3 · RTF
1. Pausa de 2 min (3)
1. ¿Corrida normal (no prueba)?
1. Paso 4 · Registro y Por tema
1. Escribir informe
1. Pausa de 5 s
1. Crear Doc del informe
1. Pausa de 2 min (4)
1. Paso 5 · Casaciones (aparte, sin esperar)
1. Crear carpeta de informes
1. Probar a mano (modo prueba)
1. Datos de prueba

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `googleDriveOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
