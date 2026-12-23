# Facturas No Domiciliados → Drive (capacitacion)

**Categoría:** Gestión interna (tareas, horas, propuestas y finanzas)  
**Nodos:** 31  
**Disparador:** Programado (cron)

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#facturas-no-domiciliados-drive-capacitacion)

## Qué hace

Lee el correo una vez por día y sube a Drive, por año y mes, las facturas de proveedores del exterior (pasa a PDF los enlaces de pago).

## Integraciones

- Apify
- ChatLevel (CRM + WhatsApp)
- Gmail
- Google Drive
- HTTP / APIs REST
- IMAP
- JavaScript (Code)
- Procesamiento por lotes
- Programación (cron)
- Vimeo
- Zoom

## Nodos principales

<details><summary>Ver lista</summary>

1. Cada hora
1. Buscar correos con factura PDF
1. Preparar facturas
1. Meses a revisar
1. Asignar carpeta a cada PDF
1. Subir PDF a No Domiciliados
1. Etiquetar correo Facturas en Drive
1. Buscar carpeta del mes
1. ¿Ya existe el mes?
1. Buscar No Domiciliados del mes
1. ¿Existe No Domiciliados?
1. Guardar carpeta destino
1. Recorrer meses
1. Crear No Domiciliados faltante
1. Crear carpeta del mes
1. Crear subcarpeta RH
1. Crear subcarpeta Facturas
1. Crear subcarpeta No Domiciliados
1. Listar PDFs ya subidos
1. Resumir carpeta del mes
1. ¿Ya está en Drive?
1. ¿Recibo sin PDF?
1. Crear Doc temporal del recibo
1. Convertir recibo a PDF
1. Borrar Doc temporal
1. Factura de Google en el webmail
1. ¿Correo de Gmail?
1. ¿Factura de Paddle?
1. Descargar factura de Paddle
1. Armar factura de Paddle

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `gmailOAuth2`
   - `googleDriveOAuth2Api`
   - `imap`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
