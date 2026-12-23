# Base Normativa · Mensual · Casaciones El Peruano

**Categoría:** Base normativa y agentes de IA (RAG + MCP)  
**Nodos:** 42  
**Disparador:** Llamado por otro flujo (subflujo), Manual

🔎 [Ver el diagrama interactivo](https://kevinmarcos26.github.io/n8n-portfolio/#base-normativa-mensual-casaciones-el-peruano)

## Qué hace

Mensual: busca cuadernillos de casaciones nuevos en El Peruano y los indexa de a uno, con pausas y control de memoria.

## Integraciones

- Data Tables de n8n
- El Peruano
- Esperas y aprobaciones
- Extracción de archivos
- Google Drive
- HTTP / APIs REST
- JavaScript (Code)
- Procesamiento por lotes
- Subflujos

## Nodos principales

<details><summary>Ver lista</summary>

1. Desde la actualización mensual
1. ¿Un solo cuadernillo?
1. Preparar
1. Anotar intento
1. Cuadernillos hechos
1. ¿Hay que procesarlo?
1. Descargar cuadernillo
1. Extraer texto
1. Indexar
1. ¿Guardar?
1. Esperar 5 s
1. Crear Doc
1. Agregar filas
1. Registrar cuadernillo
1. Resultado
1. Anotar fin
1. Devolver resultado
1. Sin guardar
1. Ya estaba
1. Buscar cuadernillos
1. Listar hojas del índice
1. Ubicar hojas por año
1. ¿Falta la hoja del año?
1. Años por crear
1. Crear hoja del año
1. Dar formato
1. Encabezados
1. Hojas a leer
1. Leer cuadernillos hechos
1. Leer intentos
1. Elegir cuadernillos
1. ¿Hay cuadernillos por indexar?
1. Resumen
1. ¿Escribir informe?
1. Texto del informe
1. Esperar 5 s antes del informe
1. Crear Doc del informe
1. Procesar cuadernillo
1. Esperar 60 s
1. De a un cuadernillo
1. Probar a mano (solo revisar)
1. Datos de prueba

</details>

## Para usarlo

1. En n8n: **Workflows → Import from File** y elige `workflow.json`.
2. Crea o asigna las credenciales:
   - `googleDriveOAuth2Api`
3. Reemplaza los valores marcados como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path` por los tuyos (tokens, IDs de hojas, rutas de webhook, etc.).
4. Prueba con una ejecución manual antes de activarlo.
