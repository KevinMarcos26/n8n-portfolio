# Recepción datos inscritos web

**Categoría:** CRM, ventas y cobranza  
**Nodos:** 43  
**Disparador:** Webhook

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#recepcion-datos-inscritos-web)

## Qué hace

Sincronización de **matrículas** desde el sistema de ventas. Recibe cada negociación por webhook, la transforma (una fila por curso, valor de venta e IGV, cuotas y vencimientos dinámicos, teléfono normalizado con código de país) y la registra en Google Sheets. Después hace un **upsert del contacto en ChatLevel** (busca por teléfono; actualiza o crea) y dispara un flujo de bienvenida por WhatsApp. Las actualizaciones de datos personales se tratan en una rama aparte (append-or-update por documento).

## Integraciones

- ChatLevel (CRM + WhatsApp)
- Esperas y aprobaciones
- Google Sheets
- HTTP / APIs REST
- JavaScript (Code)
- Webhooks

## Nodos principales

<details><summary>Ver lista</summary>

1. Webhook
1. Transform negociacion webhook
1. Append row in sheet
1. No Operation, do nothing
1. IF: ¿existe el contacto?1
1. HTTP Request: POST enviar flow2
1. HTTP Request: POST crear contacto1
1. HTTP Request: POST enviar flow3
1. Wait4
1. Wait5
1. No Operation, do nothing3
1. Wait6
1. Wait7
1. HTTP Request: GET contacto1
1. HTTP Request: POST23
1. Wait
1. If
1. Transform negociacion webhook1
1. Append or update row in sheet
1. No Operation, do nothing1
1. Wait20
1. HTTP Request: POST9
1. Wait21
1. HTTP Request: POST10
1. Wait22
1. HTTP Request: POST11
1. Wait23
1. HTTP Request: POST12
1. Wait24
1. HTTP Request: POST13
1. Wait25
1. HTTP Request: POST24
1. Wait2
1. HTTP Request: POST15
1. Wait27
1. HTTP Request: POST16
1. Wait28
1. HTTP Request: POST17
1. Wait29
1. HTTP Request: POST18
1. Wait30
1. HTTP Request: POST19
1. Wait31

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `googleSheetsOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
