# Publicación en Redes Sociales

**Categoría:** Contenido y medios  
**Nodos:** 25  
**Disparador:** Programado (cron)

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#publicacion-en-redes-sociales)

## Qué hace

Publicación programada en **redes sociales** desde un calendario editorial en Airtable: busca las publicaciones pendientes, las enruta por red (LinkedIn, Facebook, Instagram) y actualiza el estado de cada registro.

## Integraciones

- Airtable
- Esperas y aprobaciones
- HTTP / APIs REST
- LinkedIn
- Meta Graph API
- Programación (cron)

## Nodos principales

<details><summary>Ver lista</summary>

1. Create a post
1. Schedule Trigger
1. Search records
1. Filter
1. Switch
1. HTTP Request Facebook
1. Wait
1. HTTP Request Facebook1
1. Wait1
1. HTTP Request Facebook2
1. Wait2
1. Wait3
1. Wait4
1. HTTP Request Instagram 1
1. HTTP Request Instagram 2
1. Wait5
1. Wait6
1. HTTP Request Instagram 
1. HTTP Request Instagram 3
1. Wait7
1. Update record
1. Update record1
1. Update record2
1. Update record3
1. Update record4

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `airtableOAuth2Api`
   - `linkedInOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
