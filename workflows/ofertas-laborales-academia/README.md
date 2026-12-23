# Ofertas_laborales Academia

**Categoría:** Prospección y generación de leads  
**Nodos:** 83  
**Disparador:** Programado (cron)

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#ofertas-laborales-academia)

## Qué hace

Monitor programado de **ofertas laborales por perfil** (contabilidad, finanzas, analista, controller, compliance, costos, ERP/SAP, etc.). Para cada perfil consulta portales de empleo y Firecrawl, normaliza las ofertas con código y las sincroniza (upsert) en **Airtable**, con pausas entre llamadas para respetar límites.

## Integraciones

- Airtable
- Esperas y aprobaciones
- Firecrawl
- HTTP / APIs REST
- JavaScript (Code)
- Programación (cron)

## Nodos principales

<details><summary>Ver lista</summary>

1. Upsert en Airtable
1. No Operation, do nothing
1. Schedule Trigger
1. HTTP Contabilidad
1. Split Out Contabilidad
1. Code Contabilidad
1. HTTP Finanzas
1. Split Out Finanzas
1. Code Finanzas
1. HTTP Analista
1. Split Out Analista
1. Code Analista
1. HTTP Controller
1. Split Out Controller
1. Code Controller
1. HTTP Compliance
1. Split Out Compliance
1. Code Compliance
1. HTTP Costos
1. Split Out Costos
1. Code Costos
1. HTTP ERP SAP
1. Split Out Erp
1. Code Erp
1. HTTP Contador
1. Split Out Contador
1. Code Contador
1. HTTP Tributario
1. Split Out Tributario
1. Code Tributario
1. HTTP Scrape EY Peru
1. Code Parse EY Peru
1. Merge
1. Deduplicar en Lote
1. Code Parse Deloitte Peru
1. HTTP Scrape Deloitte Peru
1. Get crawl status
1. Get crawl status1
1. Code Parse KPMG Peru
1. HTTP Scrape KPMG
1. Wait
1. Wait1
1. Get crawl status2
1. Wait2
1. Get crawl status3
1. Wait3
1. Get crawl status4
1. Wait4
1. Get crawl status5
1. Code Parse KPMG Peru4
1. Wait5
1. Get crawl status6
1. Code Parse KPMG Peru5
1. Wait6
1. HTTP Scrape Nestle
1. Code Parse Nestle
1. HTTP Scrape BDO
1. Code Parse BDO
1. HTTP Scrape Alicorp
1. Code Parse Alicorp
1. HTTP Scrape Alicorp 2
1. HTTP Scrape Alicorp 3
1. Upsert en Airtable1
1. No Operation, do nothing1
1. Merge1
1. Deduplicar en Lote1
1. Wait7
1. Wait8
1. Wait9
1. Wait10
1. Wait11
1. Wait12
1. Wait13
1. Wait14
1. Wait15
1. Wait16
1. Wait17
1. Wait18
1. Wait19
1. Wait20
1. Wait21
1. Wait22
1. Wait23

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `airtableOAuth2Api`
   - `firecrawlApi`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
