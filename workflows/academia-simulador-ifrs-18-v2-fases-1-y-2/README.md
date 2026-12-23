# Academia - Simulador IFRS 18 v2 (Fases 1 y 2)

**Categoría:** Dashboards y paneles  
**Nodos:** 8  
**Disparador:** Webhook, respondToWebhook

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#academia-simulador-ifrs-18-v2-fases-1-y-2)

## Qué hace

Simulador NIIF 18: página HTML que calcula en el navegador y una API que lee el mapeo del plan contable a NIIF 18.

## Integraciones

- Google Sheets
- JavaScript (Code)
- Webhooks

## Nodos principales

<details><summary>Ver lista</summary>

1. GET Página simulador v2
1. Responder HTML del simulador
1. GET API mapeo
1. Leer planilla IFRS 18
1. Responder error de mapeo
1. Armar JSON de mapeo
1. Responder JSON de mapeo

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `googleSheetsOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
