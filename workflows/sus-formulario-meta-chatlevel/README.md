# SUS · Formulario Meta → ChatLevel

**Categoría:** CRM, ventas y cobranza  
**Nodos:** 23  
**Disparador:** Webhook, Cambio en Google Sheets

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#sus-formulario-meta-chatlevel)

## Qué hace

Recibe los leads de formularios de Meta Ads y los carga en ChatLevel (busca o crea el contacto y dispara el flujo de entrada).

## Integraciones

- ChatLevel (CRM + WhatsApp)
- Data Tables de n8n
- Esperas y aprobaciones
- Google Sheets
- HTTP / APIs REST
- JavaScript (Code)
- Webhooks

## Nodos principales

<details><summary>Ver lista</summary>

1. Configuración ChatLevel
1. Normalizar lead de Meta
1. ¿Celular válido?
1. Sin celular válido: revisar el lead en Meta
1. Buscar en contactos especiales
1. Decidir destino
1. ¿Se puede contactar?
1. No contactar: no se envía nada
1. Buscar contacto en ChatLevel
1. ¿Ya existe en ChatLevel?
1. Usar contacto existente
1. Crear contacto en ChatLevel
1. Usar contacto nuevo
1. Armar campos personalizados
1. Guardar campo en ChatLevel
1. Esperar 3 segundos
1. ¿Hay flow configurado?
1. Enviar flow en ChatLevel
1. Falta el ID del flow en Configuración
1. Lead de prueba
1. Nueva fila en SUS27 Landing
1. Nueva fila en SUS27 WhatsApp

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `YOUR_ID`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
