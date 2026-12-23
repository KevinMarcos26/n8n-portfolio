# 🗂️ Panel Firma Contable - Clientes, Propuestas, Servicios y Proyectos

**Categoría:** Dashboards y paneles  
**Nodos:** 20  
**Disparador:** Webhook, respondToWebhook

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#panel-firma-contable-clientes-propuestas-servicios-y-proyect)

## Qué hace

Panel web de clientes y propuestas sobre Google Sheets: edita solo columnas manuales, con clave de acceso y control de conflictos.

## Integraciones

- HTTP / APIs REST
- JavaScript (Code)
- Webhooks

## Nodos principales

<details><summary>Ver lista</summary>

1. Abrir panel
1. Página del panel
1. Enviar página
1. API del panel
1. Validar solicitud
1. ¿Solicitud válida?
1. Leer hoja
1. Modelo
1. ¿Es guardar?
1. Preparar guardado
1. ¿Escribir?
1. Guardar en hoja
1. Resultado guardado
1. Responder API
1. Leer listas
1. Responder datos
1. Entrar con sesión del portal
1. Ajustes de la página
1. Pestaña Detalle por categoría
1. Pestaña Carga de trabajo

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `googleSheetsOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
