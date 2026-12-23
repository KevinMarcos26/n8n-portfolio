# YT Agentes 4 · Subida a la hora ideal

**Categoría:** Agentes de contenido (YouTube y LinkedIn)  
**Nodos:** 13  
**Disparador:** Formulario

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#yt-agentes-4-subida-a-la-hora-ideal)

## Qué hace

Recibe el video final, lo sube a YouTube como privado, pide aprobación por correo y lo programa a la hora de mayor audiencia.

## Integraciones

- Data Tables de n8n
- Formularios n8n
- Gmail
- JavaScript (Code)
- YouTube

## Nodos principales

<details><summary>Ver lista</summary>

1. Formulario: subir video
1. Leer guion
1. Calcular hora ideal y preparar video
1. Subir a YouTube como privado
1. Guardar ID de YouTube
1. Pedir aprobación a jdirector
1. ¿Aprobado?
1. Confirmar hora (si ya pasó, la siguiente)
1. Programar publicación
1. Marcar como programado
1. Confirmar programación
1. Marcar como no publicado

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `gmailOAuth2`
   - `youTubeOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
