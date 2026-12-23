# Aviso de Solicitudes de Cotización y de Descarga de Brochure y Asesora - Academia

**Categoría:** Prospección y generación de leads  
**Nodos:** 70  
**Disparador:** Correo nuevo

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#aviso-de-solicitudes-de-cotizacion-y-de-descarga-de-brochure-4)

## Qué hace

Convierte correos entrantes en **leads accionables**. Vigila un buzón de Gmail y clasifica cada correo: **solicitudes de cotización** de entidades (extrae entidad, plazo y remitente con reglas y regex), **descargas de brochure** desde la web (nombre, curso, correo, teléfono) y reenvíos internos. Registra cada lead en Google Sheets, actualiza campos personalizados del contacto en el **CRM conversacional ChatLevel** vía API y dispara un flujo de **WhatsApp** al vendedor asignado.

## Integraciones

- ChatLevel (CRM + WhatsApp)
- Esperas y aprobaciones
- Gmail
- Google Sheets
- HTTP / APIs REST
- JavaScript (Code)

## Nodos principales

<details><summary>Ver lista</summary>

1. Gmail Trigger
1. Code in JavaScript
1. Append row in sheet
1. Wait
1. HTTP Request: POST
1. HTTP Request: POST2
1. HTTP Request: POST3
1. HTTP Request: POST4
1. Wait1
1. Wait2
1. Wait3
1. HTTP Request: POST enviar flow1
1. Wait4
1. Wait5
1. HTTP Request: POST1
1. HTTP Request: POST5
1. HTTP Request: POST6
1. HTTP Request: POST7
1. Wait6
1. Wait7
1. Wait8
1. HTTP Request: POST enviar flow
1. No Operation, do nothing
1. If
1. If1
1. Code in JavaScript1
1. Append row in sheet1
1. Wait9
1. HTTP Request: POST enviar flow2
1. Wait10
1. HTTP Request: POST8
1. HTTP Request: POST9
1. HTTP Request: POST10
1. HTTP Request: POST11
1. Wait11
1. Wait12
1. Wait13
1. HTTP Request: POST12
1. If2
1. If3
1. No Operation, do nothing2
1. HTTP Request: POST18
1. Wait19
1. HTTP Request: POST19
1. Wait20
1. HTTP Request: POST20
1. Wait21
1. HTTP Request: POST enviar flow4
1. No Operation, do nothing3
1. HTTP Request: POST21
1. Wait22
1. HTTP Request: POST22
1. Wait23
1. HTTP Request: POST23
1. Wait24
1. HTTP Request: POST enviar flow5
1. No Operation, do nothing4
1. Wait14
1. HTTP Request: POST enviar flow3
1. Wait15
1. HTTP Request: POST13
1. HTTP Request: POST14
1. HTTP Request: POST15
1. HTTP Request: POST16
1. Wait16
1. Wait17
1. Wait18
1. HTTP Request: POST17
1. Wait25
1. No Operation, do nothing1

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `gmailOAuth2`
   - `googleSheetsOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
