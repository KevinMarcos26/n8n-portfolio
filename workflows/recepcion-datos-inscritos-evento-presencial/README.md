# Recepción datos Inscritos Evento Presencial

**Categoría:** CRM, ventas y cobranza  
**Nodos:** 11  
**Disparador:** Cambio en Google Sheets

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#recepcion-datos-inscritos-evento-presencial)

## Qué hace

Recibe los inscritos de un evento presencial y los registra en Google Sheets y en el CRM.

## Integraciones

- ChatLevel (CRM + WhatsApp)
- Esperas y aprobaciones
- Google Sheets
- HTTP / APIs REST
- JavaScript (Code)

## Nodos principales

<details><summary>Ver lista</summary>

1. Google Sheets Trigger
1. Leer envíos anteriores
1. Preparar inscritos
1. ¿Enviar recordatorio?
1. Buscar contacto en ChatLevel
1. ¿Ya existe en ChatLevel?
1. Crear contacto en ChatLevel
1. Esperar contacto nuevo
1. Enviar flujo de ChatLevel
1. Armar registro
1. Guardar en Envíos WhatsApp

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `YOUR_ID`
   - `googleSheetsOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
