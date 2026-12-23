# LI Agentes 3 · Aprobar y publicar

**Categoría:** Agentes de contenido (YouTube y LinkedIn)  
**Nodos:** 22  
**Disparador:** Llamado por otro flujo (subflujo)

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#li-agentes-3-aprobar-y-publicar)

## Qué hace

Subflujo por post: genera la imagen, pide aprobación por correo, espera la hora ideal y publica en LinkedIn.

## Integraciones

- Data Tables de n8n
- Esperas y aprobaciones
- Gmail
- Google Drive
- JavaScript (Code)
- LinkedIn
- OpenAI
- Subflujos
- YouTube

## Nodos principales

<details><summary>Ver lista</summary>

1. Recibe post del Redactor
1. Leer post
1. ¿Lleva imagen?
1. Generar imagen del post
1. Guardar imagen en Drive
1. Pedir aprobación del post
1. ¿Aprobado?
1. Calcular hora ideal de la cuenta
1. Marcar como programado
1. Esperar la hora ideal
1. Preparar publicación
1. ¿Es carrusel?
1. Avisar: publica el carrusel
1. Marcar carrusel para publicar a mano
1. ¿Cuenta de Director?
1. Publicar en perfil de Director
1. Publicar en página Academia
1. Marcar como no publicado
1. Marcar como publicado
1. Confirmar y recordar primer comentario
1. Avisar: publicar a mano

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `gmailOAuth2`
   - `googleDriveOAuth2Api`
   - `linkedInOAuth2Api`
   - `openAiApi`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
