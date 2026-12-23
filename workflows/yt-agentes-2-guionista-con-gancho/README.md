# YT Agentes 2 · Guionista con gancho

**Categoría:** Agentes de contenido (YouTube y LinkedIn)  
**Nodos:** 16  
**Disparador:** Formulario

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#yt-agentes-2-guionista-con-gancho)

## Qué hace

Formulario que genera un guion por escenas con gancho en el primer segundo, usando tendencias del nicho y aprendizajes de retención.

## Integraciones

- Data Tables de n8n
- Formularios n8n
- Gmail
- JavaScript (Code)
- Modelos de lenguaje
- OpenAI
- SUNAT
- YouTube
- Zoom

## Nodos principales

<details><summary>Ver lista</summary>

1. Formulario: pedir guion
1. Configuración del canal
1. Leer tendencias no usadas
1. Leer aprendizajes de retención
1. Preparar contexto del guion
1. Escribir guion con gancho
1. OpenAI (guionista)
1. Formato del guion
1. Armar registro del guion
1. Guardar en yt_guiones
1. Enviar guion a jdirector
1. Marcar tendencia como usada
1. Revisor técnico (NIIF, NIA, SUNAT, IA)
1. OpenAI (revisor)
1. Formato del guion revisado

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `gmailOAuth2`
   - `openAiApi`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
