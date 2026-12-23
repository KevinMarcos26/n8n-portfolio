# YT Agentes 5 · Retención que avisa al guionista

**Categoría:** Agentes de contenido (YouTube y LinkedIn)  
**Nodos:** 11  
**Disparador:** Programado (cron)

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#yt-agentes-5-retencion-que-avisa-al-guionista)

## Qué hace

Cada día mide la retención de los videos (YouTube Analytics), guarda el aprendizaje para el guionista y avisa si la gente se va al inicio.

## Integraciones

- Data Tables de n8n
- Gmail
- HTTP / APIs REST
- JavaScript (Code)
- Programación (cron)
- YouTube

## Nodos principales

<details><summary>Ver lista</summary>

1. Cada día 8:00
1. Leer videos publicados sin revisar
1. Publicados hace 3 días o más
1. Pedir curva de retención a YouTube Analytics
1. Analizar segundo 3 y segundo 30
1. Solo videos con datos suficientes
1. Guardar aprendizaje para el guionista
1. Marcar retención revisada
1. Solo si hay problema de retención
1. Avisar al guionista

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `gmailOAuth2`
   - `googleOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
