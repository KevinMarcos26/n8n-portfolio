# Utilidad · Sacar número de contactos especiales

**Categoría:** Operaciones y utilidades  
**Nodos:** 6  
**Disparador:** Webhook

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#utilidad-sacar-numero-de-contactos-especiales)

## Qué hace

Utilidad para borrar un número de la tabla de contactos especiales (limpiar pruebas o aplicar "no contactar").

## Integraciones

- Data Tables de n8n
- Webhooks

## Nodos principales

<details><summary>Ver lista</summary>

1. Pedido para sacar un número
1. Limpiar número
1. ¿Número válido?
1. Borrar sus filas de la tabla
1. Número inválido: no se borra nada

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
3. Prueba con una ejecución manual antes de activarlo.
