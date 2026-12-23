# 🎙️ Transcribir audio (OpenAI)

**Categoría:** Inteligencia artificial  
**Nodos:** 6  
**Disparador:** Formulario

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#transcribir-audio-openai)

## Qué hace

Formulario para subir un audio (WhatsApp, reunión, entrevista) y obtener la transcripción con Whisper de OpenAI.

## Integraciones

- Formularios n8n
- JavaScript (Code)
- OpenAI

## Nodos principales

<details><summary>Ver lista</summary>

1. Formulario de audio
1. Revisar archivo
1. ¿Archivo válido?
1. Transcribir con OpenAI
1. Armar respuesta
1. Mostrar transcripción

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `openAiApi`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
