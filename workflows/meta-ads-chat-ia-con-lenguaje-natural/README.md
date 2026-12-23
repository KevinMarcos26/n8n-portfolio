# 🤖 Meta Ads - Chat IA con Lenguaje Natural

**Categoría:** Inteligencia artificial  
**Nodos:** 15  
**Disparador:** Chat

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#meta-ads-chat-ia-con-lenguaje-natural)

## Qué hace

**Agente conversacional para consultar Meta Ads en lenguaje natural**. Un AI Agent con memoria de conversación y seis herramientas HTTP (insights de campañas, conjuntos y anuncios, lista de campañas, resumen de cuenta y rangos de fechas personalizados) responde preguntas como *“¿qué campaña tuvo mejor CPL esta semana?”*.

## Integraciones

- AI Agent
- Chat de n8n
- Google Analytics
- HTTP / APIs REST
- Herramientas del agente
- Memoria de conversación
- Meta Graph API
- Modelos de lenguaje
- OpenAI

## Nodos principales

<details><summary>Ver lista</summary>

1. Cuando se recibe un mensaje
1. Agente IA - Meta Ads
1. OpenAI Chat Model
1. Memoria de Conversación
1. GA4 Reporte
1. GA4 Tiempo real
1. 📋 Campaigns List
1. 📊 Campaign Insights
1. 🎯 AdSet Insights
1. 💰 Account Summary
1. 📢 Ad Insights
1. 📅 Custom Date Insights
1. WhatsApp Salud del Numero
1. WhatsApp Plantillas
1. WhatsApp Mensajes y Gasto

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `facebookGraphApi`
   - `googleAnalyticsOAuth2`
   - `openAiApi`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
