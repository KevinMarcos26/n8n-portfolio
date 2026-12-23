# Academia - Competitive Intelligence Report

**Categoría:** Inteligencia artificial  
**Nodos:** 16  
**Disparador:** Webhook, Programado (cron)

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#academia-competitive-intelligence-report)

## Qué hace

**Inteligencia competitiva con IA**. Cada dos semanas dispara scrapers (GitHub Actions + tareas de Apify de LinkedIn y Facebook) sobre la oferta de los competidores. n8n prepara el contexto (fechas de inicio, rangos de precio, temas en tendencia, cambios vs. el período anterior, engagement en redes) y un **AI Agent (OpenAI)** con rol de analista de growth genera un reporte ejecutivo: tabla comparativa de precios y fechas, patrones, oportunidades, recomendaciones accionables y una biblioteca de *hooks*. El resultado se convierte a HTML y se envía por email.

## Integraciones

- AI Agent
- Apify
- Esperas y aprobaciones
- GitHub Actions
- Gmail
- HTTP / APIs REST
- JavaScript (Code)
- Modelos de lenguaje
- OpenAI
- Programación (cron)
- Webhooks

## Nodos principales

<details><summary>Ver lista</summary>

1. Webhook - CI Data
1. Preparar datos para IA
1. Enviar Gmail con Link
1. OpenAI Chat Model
1. AI Agent - Generar Reporteent
1. Formatear Email HTML
1. Run task and get dataset
1. Wait
1. Wait1
1. Run task and get dataset1
1. Wait2
1. Merge
1. No Operation, do nothing
1. Disparar GitHub Actions
1. No Operation, do nothing1
1. Schedule Trigger

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `apifyApi`
   - `gmailOAuth2`
   - `httpHeaderAuth`
   - `openAiApi`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
