# Prospección Leads Linkedin

**Categoría:** Prospección y generación de leads  
**Nodos:** 19  
**Disparador:** Manual, Webhook

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#prospeccion-leads-linkedin)

## Qué hace

Pipeline de **identificación de decisores B2B en LinkedIn**. Una tarea de Apify busca perfiles por cargo objetivo (p. ej. *Gerente de Administración y Finanzas*), se filtran solo perfiles reales, se separa nombre y cargo, y cada lead se guarda sin duplicados en Google Sheets con un estado de pipeline. Luego un loop por lotes (con pausas para respetar límites de API) los importa a una lista de **Waalaxy** para el outreach. Cuando un prospecto responde, Waalaxy dispara un webhook: n8n avisa al equipo comercial por email y registra el lead en *Leads Calificados*.

## Integraciones

- Apify
- Esperas y aprobaciones
- Gmail
- Google Sheets
- JavaScript (Code)
- Procesamiento por lotes
- Waalaxy
- Webhooks

## Nodos principales

<details><summary>Ver lista</summary>

1. When clicking ‘Execute workflow’
1. 2. Filtrar solo LinkedIn
1. 3. Limpiar Nombre y Cargo
1. Run task and get dataset
1. Append or update row in sheet
1. Wait
1. Get row(s) in sheet
1. Filter
1. Import
1. Loop Over Items
1. Wait1
1. Update row in sheet
1. Wait2
1. No Operation, do nothing
1. Webhook
1. Send a message
1. No Operation, do nothing1
1. Append row in sheet

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `apifyOAuth2Api`
   - `gmailOAuth2`
   - `googleSheetsOAuth2Api`
   - `waalaxyApi`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
