# Academia - El peruano scraper

**Categoría:** Base normativa y agentes de IA (RAG + MCP)  
**Nodos:** 23  
**Disparador:** Webhook, Programado (cron)

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#academia-el-peruano-scraper)

## Qué hace

Scraper de El Peruano que detecta normas nuevas relevantes y envía alertas normativas.

## Integraciones

- Data Tables de n8n
- El Peruano
- GitHub Actions
- Gmail
- Google Sheets
- HTTP / APIs REST
- JavaScript (Code)
- OpenAI
- Programación (cron)
- Webhooks

## Nodos principales

<details><summary>Ver lista</summary>

1. Trigger GitHub Actions (Dispatch)
1. Webhook Receptor Normas Legales
1. No Operation, do nothing
1. Filtro: ¿Hay Norma Válida?
1. Leer Suscriptores (Google Sheets)
1. Send a message
1. No Operation, do nothing1
1. Schedule Trigger
1. Preparar envíos
1. No Operation, do nothing2
1. Validar y Preparar Boletín
1. ¿Hay normas nuevas?
1. Preparar registro
1. Leer blog
1. Preparar pedido a la IA
1. Redactar con IA
1. Armar correo
1. Leer normas enviadas
1. Registrar normas enviadas
1. Preparar revisión de materia
1. Revisar materia con IA
1. Filtrar por materia

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `gmailOAuth2`
   - `googleSheetsOAuth2Api`
   - `httpHeaderAuth`
   - `openAiApi`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
