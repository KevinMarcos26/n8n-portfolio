# YT Agentes 3 · Miniaturas y escenas

**Categoría:** Agentes de contenido (YouTube y LinkedIn)  
**Nodos:** 16  
**Disparador:** Formulario

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#yt-agentes-3-miniaturas-y-escenas)

## Qué hace

Con el ID de un guion genera 10 miniaturas (la IA puntúa y elige las 3 mejores) y una imagen por escena en Drive.

## Integraciones

- Data Tables de n8n
- Formularios n8n
- Gmail
- Google Drive
- JavaScript (Code)
- OpenAI
- YouTube

## Nodos principales

<details><summary>Ver lista</summary>

1. Formulario: generar imágenes
1. Leer guion
1. Crear carpeta en Drive
1. Preparar 10 miniaturas
1. Generar miniatura
1. Puntuar clic esperado
1. Unir imagen y puntaje
1. Subir miniaturas a Drive
1. Elegir top 3 miniaturas
1. Preparar imagen por escena
1. Generar imagen de escena
1. Subir escenas a Drive
1. Guardar guion.json en Drive
1. Actualizar estado del guion
1. Avisar que las imágenes están listas

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `gmailOAuth2`
   - `googleDriveOAuth2Api`
   - `openAiApi`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
