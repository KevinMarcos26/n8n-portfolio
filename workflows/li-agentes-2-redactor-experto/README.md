# LI Agentes 2 · Redactor experto

**Categoría:** Agentes de contenido (YouTube y LinkedIn)  
**Nodos:** 16  
**Disparador:** Formulario

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#li-agentes-2-redactor-experto)

## Qué hace

Formulario: un equipo de agentes expertos (NIIF, NIA, SUNAT, IA) redacta el post, un revisor técnico lo audita con fuentes oficiales y se envía a aprobación.

## Integraciones

- Data Tables de n8n
- Formularios n8n
- JavaScript (Code)
- Modelos de lenguaje
- OpenAI
- SUNAT
- Subflujos

## Nodos principales

<details><summary>Ver lista</summary>

1. Formulario: pedir post
1. Voces de las cuentas
1. Leer tendencias no usadas
1. Leer aprendizajes de rendimiento
1. Preparar un pedido por cuenta
1. Redactar post con gancho
1. OpenAI (redactor)
1. Formato del post
1. Revisor técnico (NIIF, NIA, SUNAT, IA)
1. OpenAI (revisor)
1. Formato del post revisado
1. Armar registro del post
1. Guardar en li_posts
1. Enviar a Aprobar y publicar
1. Marcar tendencia como usada

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `openAiApi`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
