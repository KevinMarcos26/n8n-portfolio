# LI Agentes 4 · Rendimiento que avisa al Redactor

**Categoría:** Agentes de contenido (YouTube y LinkedIn)  
**Nodos:** 11  
**Disparador:** Programado (cron)

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#li-agentes-4-rendimiento-que-avisa-al-redactor)

## Qué hace

Cada día mide el rendimiento de los posts publicados (métricas públicas vía Apify), lo compara con la media y guarda el aprendizaje para el redactor.

## Integraciones

- Apify
- Data Tables de n8n
- Gmail
- JavaScript (Code)
- Programación (cron)

## Nodos principales

<details><summary>Ver lista</summary>

1. Cada día 9:00
1. Leer posts publicados sin revisar
1. Publicados hace 48 h o más
1. URLs de las cuentas
1. Comparar con la media de la cuenta
1. Guardar aprendizaje para el Redactor
1. Marcar rendimiento revisado
1. Solo los muy bajos o muy altos
1. Avisar al redactor
1. Leer métricas públicas de las cuentas

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `apifyApi`
   - `gmailOAuth2`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
