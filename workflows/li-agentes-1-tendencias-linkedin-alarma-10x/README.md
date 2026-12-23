# LI Agentes 1 · Tendencias LinkedIn + Alarma 10x

**Categoría:** Agentes de contenido (YouTube y LinkedIn)  
**Nodos:** 9  
**Disparador:** Programado (cron)

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#li-agentes-1-tendencias-linkedin-alarma-10x)

## Qué hace

Cada día lee posts públicos del nicho contable en LinkedIn (Apify), calcula la media de interacción y alerta si un post la supera 10 veces.

## Integraciones

- Apify
- Data Tables de n8n
- Gmail
- JavaScript (Code)
- Programación (cron)

## Nodos principales

<details><summary>Ver lista</summary>

1. Cada día 7:30
1. Calcular media de interacción
1. Solo posts no registrados
1. Guardar en li_tendencias
1. Solo los que hacen 10x la media
1. Armar correo de alarma
1. Enviar alarma a jdirector
1. Buscar posts públicos del nicho

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `apifyApi`
   - `gmailOAuth2`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
