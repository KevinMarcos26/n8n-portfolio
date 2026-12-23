# Portafolio de automatizaciones con n8n

**104 flujos** y **1.744 nodos** en producción para **una escuela de formación ejecutiva y una firma contable de Perú**, construidos por Kevin Agüi Manera (consultor en automatización e IA, Córdoba, Argentina).

Cubren una **base normativa con agentes de IA** (RAG sobre miles de documentos oficiales, servidor MCP y actualización mensual automática), **agentes de contenido** para YouTube y LinkedIn, captura de leads y sincronización con el CRM, cobranza por WhatsApp, paneles y portales con login, formularios de gestión interna y dashboards.

> 🔒 Todos los flujos están **anonimizados**: se quitaron nombres de clientes y personas, tokens, claves, correos, teléfonos, RUC, IDs de documentos y cuentas, rutas de webhooks y datos fijados. Los valores a reemplazar aparecen como `YOUR_…`, `YOUR_ID`, `YOUR_TOKEN`, `CHANGE_ME`, `user@example.com`, `51999999999` y `your-webhook-path`.

🖥️ **[Explorá los flujos nodo por nodo en la página interactiva](https://kevinmarcos26.github.io/n8n-portfolio/)** · 🌐 [Mi web](https://kevinmarcos26.github.io/?de=github)

## Flujos

### Base normativa y agentes de IA (RAG + MCP) (26)

| Flujo | Nodos | Integraciones clave |
|---|---|---|
| [Academia - El peruano scraper](workflows/academia-el-peruano-scraper/) | 23 | Data Tables de n8n, El Peruano, GitHub Actions, Gmail, Google Sheets, HTTP / APIs REST, OpenAI, Programación ( |
| [Base Normativa · Carga adicional de documentos (2)](workflows/base-normativa-carga-adicional-de-documentos-2/) | 13 | Google Drive, HTTP / APIs REST, SUNAT, Webhooks |
| [Base Normativa · Carga de informes SUNAT](workflows/base-normativa-carga-de-informes-sunat/) | 13 | Google Drive, HTTP / APIs REST, Procesamiento por lotes, SUNAT, Webhooks |
| [Base Normativa · Carga de jurisprudencia](workflows/base-normativa-carga-de-jurisprudencia/) | 5 | Google Drive, HTTP / APIs REST, Webhooks |
| [Base Normativa · Carga de pendientes](workflows/base-normativa-carga-de-pendientes/) | 16 | El Peruano, Extracción de archivos, Google Drive, HTTP / APIs REST, Webhooks |
| [Base Normativa · Carga de RTF desde boletines](workflows/base-normativa-carga-de-rtf-desde-boletines/) | 19 | Extracción de archivos, HTTP / APIs REST, Subflujos |
| [Base Normativa · Carga inicial de documentos oficiales](workflows/base-normativa-carga-inicial-de-documentos-oficiales/) | 10 | El Peruano, Google Drive, HTTP / APIs REST, SUNAT, Webhooks |
| [Base Normativa · Carga Laboral](workflows/base-normativa-carga-laboral/) | 12 | El Peruano, Extracción de archivos, Google Drive, HTTP / APIs REST, Webhooks |
| [Base Normativa · Cargar normas desde lista](workflows/base-normativa-cargar-normas-desde-lista/) | 38 | Esperas y aprobaciones, Extracción de archivos, Google Drive, HTTP / APIs REST, Procesamiento por lotes, SUNAT |
| [Base Normativa · Cargar PDF grandes por partes](workflows/base-normativa-cargar-pdf-grandes-por-partes/) | 60 | Esperas y aprobaciones, Extracción de archivos, HTTP / APIs REST, Procesamiento por lotes, Webhooks |
| [Base Normativa · Contar RTF guardadas](workflows/base-normativa-contar-rtf-guardadas/) | 5 | HTTP / APIs REST |
| [Base Normativa · Extraer enlaces de páginas (gob.pe / El Peruano)](workflows/base-normativa-extraer-enlaces-de-paginas-gob-pe-el-peruano/) | 7 | El Peruano, Esperas y aprobaciones, HTTP / APIs REST, Procesamiento por lotes, Webhooks |
| [Base Normativa · Mensual · Actualización (maestro)](workflows/base-normativa-mensual-actualizacion-maestro/) | 21 | Esperas y aprobaciones, Google Drive, HTTP / APIs REST, Programación (cron), Subflujos |
| [Base Normativa · Mensual · Casaciones El Peruano](workflows/base-normativa-mensual-casaciones-el-peruano/) | 42 | Data Tables de n8n, El Peruano, Esperas y aprobaciones, Extracción de archivos, Google Drive, HTTP / APIs REST |
| [Base Normativa · Mensual · Guardar documentos](workflows/base-normativa-mensual-guardar-documentos/) | 16 | El Peruano, Esperas y aprobaciones, HTTP / APIs REST, Procesamiento por lotes, SUNAT, Subflujos |
| [Base Normativa · Mensual · Normas El Peruano](workflows/base-normativa-mensual-normas-el-peruano/) | 16 | El Peruano, Esperas y aprobaciones, HTTP / APIs REST, Procesamiento por lotes, Subflujos |
| [Base Normativa · Mensual · RTF del Tribunal Fiscal](workflows/base-normativa-mensual-rtf-del-tribunal-fiscal/) | 15 | Esperas y aprobaciones, Extracción de archivos, HTTP / APIs REST, Procesamiento por lotes, Subflujos |
| [Base Normativa · Mensual · SUNAT](workflows/base-normativa-mensual-sunat/) | 13 | Esperas y aprobaciones, HTTP / APIs REST, Procesamiento por lotes, SUNAT, Subflujos |
| [Base Normativa · Operaciones Drive (subflujo)](workflows/base-normativa-operaciones-drive-subflujo/) | 26 | Extracción de archivos, HTTP / APIs REST, Subflujos |
| [Base Normativa · Precedentes desde El Peruano](workflows/base-normativa-precedentes-desde-el-peruano/) | 12 | El Peruano, Esperas y aprobaciones, Extracción de archivos, Google Drive, HTTP / APIs REST, Procesamiento por  |
| [Base Normativa · Registro de documentos](workflows/base-normativa-registro-de-documentos/) | 28 | Esperas y aprobaciones, Google Drive, HTTP / APIs REST, SUNAT, Subflujos |
| [Base Normativa · RTF por número (subflujo)](workflows/base-normativa-rtf-por-numero-subflujo/) | 15 | HTTP / APIs REST, Subflujos |
| [Base Normativa · Servidor MCP para agentes](workflows/base-normativa-servidor-mcp-para-agentes/) | 6 | Herramientas del agente, Servidor MCP |
| [Base Normativa · Verificar informes SUNAT](workflows/base-normativa-verificar-informes-sunat/) | 7 | HTTP / APIs REST, SUNAT |
| [Base Normativa · Verificar índice de casaciones](workflows/base-normativa-verificar-indice-de-casaciones/) | 6 | HTTP / APIs REST, Webhooks |
| [Base Normativa · Índice de casaciones El Peruano](workflows/base-normativa-indice-de-casaciones-el-peruano/) | 29 | El Peruano, Esperas y aprobaciones, Extracción de archivos, Google Drive, HTTP / APIs REST, Procesamiento por  |

### Inteligencia artificial (4)

| Flujo | Nodos | Integraciones clave |
|---|---|---|
| [Academia - Competitive Intelligence Report](workflows/academia-competitive-intelligence-report/) | 16 | AI Agent, Apify, Esperas y aprobaciones, GitHub Actions, Gmail, HTTP / APIs REST, Modelos de lenguaje, OpenAI, |
| [🤖 Meta Ads - Chat IA con Lenguaje Natural](workflows/meta-ads-chat-ia-con-lenguaje-natural/) | 15 | AI Agent, Chat de n8n, Google Analytics, HTTP / APIs REST, Herramientas del agente, Memoria de conversación, M |
| [🎙️ Transcribir audio (OpenAI)](workflows/transcribir-audio-openai/) | 6 | Formularios n8n, OpenAI |
| [🔧 WhatsApp - Gasto y mensajes (herramienta del chat)](workflows/whatsapp-gasto-y-mensajes-herramienta-del-chat/) | 5 | HTTP / APIs REST, Meta Graph API, Subflujos |

### Agentes de contenido (YouTube y LinkedIn) (11)

| Flujo | Nodos | Integraciones clave |
|---|---|---|
| [LI Agentes 1 · Tendencias LinkedIn + Alarma 10x](workflows/li-agentes-1-tendencias-linkedin-alarma-10x/) | 9 | Apify, Data Tables de n8n, Gmail, Programación (cron) |
| [LI Agentes 2 · Redactor experto](workflows/li-agentes-2-redactor-experto/) | 16 | Data Tables de n8n, Formularios n8n, Modelos de lenguaje, OpenAI, SUNAT, Subflujos |
| [LI Agentes 3 · Aprobar y publicar](workflows/li-agentes-3-aprobar-y-publicar/) | 22 | Data Tables de n8n, Esperas y aprobaciones, Gmail, Google Drive, LinkedIn, OpenAI, Subflujos, YouTube |
| [LI Agentes 4 · Rendimiento que avisa al Redactor](workflows/li-agentes-4-rendimiento-que-avisa-al-redactor/) | 11 | Apify, Data Tables de n8n, Gmail, Programación (cron) |
| [LI Agentes 5 · Entregar carrusel al PC (disco D)](workflows/li-agentes-5-entregar-carrusel-al-pc-disco-d/) | 4 | Data Tables de n8n, Webhooks, YouTube |
| [YT Agentes 1 · Tendencias + Alarma 10x](workflows/yt-agentes-1-tendencias-alarma-10x/) | 9 | Apify, Data Tables de n8n, Gmail, Programación (cron), YouTube |
| [YT Agentes 2 · Guionista con gancho](workflows/yt-agentes-2-guionista-con-gancho/) | 16 | Data Tables de n8n, Formularios n8n, Gmail, Modelos de lenguaje, OpenAI, SUNAT, YouTube, Zoom |
| [YT Agentes 3 · Miniaturas y escenas](workflows/yt-agentes-3-miniaturas-y-escenas/) | 16 | Data Tables de n8n, Formularios n8n, Gmail, Google Drive, OpenAI, YouTube |
| [YT Agentes 4 · Subida a la hora ideal](workflows/yt-agentes-4-subida-a-la-hora-ideal/) | 13 | Data Tables de n8n, Formularios n8n, Gmail, YouTube |
| [YT Agentes 5 · Retención que avisa al guionista](workflows/yt-agentes-5-retencion-que-avisa-al-guionista/) | 11 | Data Tables de n8n, Gmail, HTTP / APIs REST, Programación (cron), YouTube |
| [YT Agentes 6 · Entregar carpeta al PC (disco D)](workflows/yt-agentes-6-entregar-carpeta-al-pc-disco-d/) | 8 | Compresión (ZIP), Data Tables de n8n, Google Drive, Webhooks, YouTube |

### Prospección y generación de leads (10)

| Flujo | Nodos | Integraciones clave |
|---|---|---|
| [Aviso de Solicitudes de Cotización y de Descarga de Brochure y Asesora - Academia](workflows/aviso-de-solicitudes-de-cotizacion-y-de-descarga-de-brochure-4/) | 70 | ChatLevel (CRM + WhatsApp), Esperas y aprobaciones, Gmail, Google Sheets, HTTP / APIs REST |
| [Aviso de Solicitudes de Cotización y de Descarga de Brochure y Asesora - Academia Asesora](workflows/aviso-de-solicitudes-de-cotizacion-y-de-descarga-de-brochure/) | 70 | ChatLevel (CRM + WhatsApp), Esperas y aprobaciones, Gmail, Google Sheets, HTTP / APIs REST |
| [Aviso de Solicitudes de Cotización y de Descarga de Brochure y Asesora - Academia Director](workflows/aviso-de-solicitudes-de-cotizacion-y-de-descarga-de-brochure-3/) | 70 | ChatLevel (CRM + WhatsApp), Esperas y aprobaciones, Gmail, Google Sheets, HTTP / APIs REST |
| [Aviso de Solicitudes de Cotización y de Descarga de Brochure y Asesora - Academia email capacitacion](workflows/aviso-de-solicitudes-de-cotizacion-y-de-descarga-de-brochure-2/) | 52 | ChatLevel (CRM + WhatsApp), Esperas y aprobaciones, Gmail, Google Sheets, HTTP / APIs REST |
| [Avisos Linkedin API IO](workflows/avisos-linkedin-api-io/) | 4 | Gmail, Google Sheets, Webhooks |
| [Ofertas_laborales Academia](workflows/ofertas-laborales-academia/) | 83 | Airtable, Esperas y aprobaciones, Firecrawl, HTTP / APIs REST, Programación (cron) |
| [Prospección Leads Linkedin](workflows/prospeccion-leads-linkedin/) | 19 | Apify, Esperas y aprobaciones, Gmail, Google Sheets, Procesamiento por lotes, Waalaxy, Webhooks |
| [SEACE Cotizar - Descargar Archivos](workflows/seace-cotizar-descargar-archivos/) | 10 | Apify, Formularios n8n, Gmail, HTTP / APIs REST, SEACE, Webhooks |
| [SEACE Multi-Keyword Monitor 2.0](workflows/seace-multi-keyword-monitor-2-0/) | 7 | Gmail, SEACE, Webhooks |
| [SEACE PRO - Descargar Documentos](workflows/seace-pro-descargar-documentos/) | 8 | Apify, Formularios n8n, Gmail, HTTP / APIs REST, SEACE, Webhooks |

### CRM, ventas y cobranza (9)

| Flujo | Nodos | Integraciones clave |
|---|---|---|
| [Cobranza ChatLevel WhatsApp - Loop Seguro 3.0](workflows/cobranza-chatlevel-whatsapp-loop-seguro-3-0/) | 38 | ChatLevel (CRM + WhatsApp), Esperas y aprobaciones, Google Sheets, HTTP / APIs REST, Procesamiento por lotes,  |
| [eventos_mercado_pago](workflows/eventos-mercado-pago/) | 2 | HTTP / APIs REST, Mercado Pago, Webhooks |
| [Recepción datos Inscritos Evento Presencial](workflows/recepcion-datos-inscritos-evento-presencial/) | 11 | ChatLevel (CRM + WhatsApp), Esperas y aprobaciones, Google Sheets, HTTP / APIs REST |
| [Recepción datos inscritos web](workflows/recepcion-datos-inscritos-web/) | 43 | ChatLevel (CRM + WhatsApp), Esperas y aprobaciones, Google Sheets, HTTP / APIs REST, Webhooks |
| [Recepción de Datos de Ventas - Portal Academia 2.0](workflows/recepcion-de-datos-de-ventas-portal-academia-2-0/) | 22 | ChatLevel (CRM + WhatsApp), Esperas y aprobaciones, Google Sheets, HTTP / APIs REST, Webhooks |
| [Recepción de Leads de Chat Level](workflows/recepcion-de-leads-de-chat-level/) | 4 | Google Contacts, Webhooks |
| [SUS · Encuesta comunidad → ChatLevel](workflows/sus-encuesta-comunidad-chatlevel/) | 17 | ChatLevel (CRM + WhatsApp), Data Tables de n8n, Esperas y aprobaciones, HTTP / APIs REST, Webhooks |
| [SUS · Formulario Meta → ChatLevel](workflows/sus-formulario-meta-chatlevel/) | 23 | ChatLevel (CRM + WhatsApp), Data Tables de n8n, Esperas y aprobaciones, Google Sheets, HTTP / APIs REST, Webho |
| [Webhook Zoom Academia Webinar 3.0](workflows/webhook-zoom-academia-webinar-3-0/) | 101 | ChatLevel (CRM + WhatsApp), Esperas y aprobaciones, Google Sheets, HTTP / APIs REST, Webhooks, Zoom |

### Dashboards y paneles (11)

| Flujo | Nodos | Integraciones clave |
|---|---|---|
| [Academia - Dashboard de Métricas](workflows/academia-dashboard-de-metricas/) | 11 | Esperas y aprobaciones, Google Sheets, Webhooks |
| [📈 Academia - Gasto de Meta Ads por curso](workflows/academia-gasto-de-meta-ads-por-curso/) | 6 | HTTP / APIs REST, Meta Graph API, Programación (cron) |
| [📅 Academia - Panel de finanzas (costos, cursos y resultados)](workflows/academia-panel-de-finanzas-costos-cursos-y-resultados/) | 25 | HTTP / APIs REST, Subflujos, Webhooks |
| [Academia - Portal & Auth 2.0](workflows/academia-portal-auth-2-0/) | 11 | Webhooks |
| [Academia - Simulador IFRS 18](workflows/academia-simulador-ifrs-18/) | 3 | Webhooks |
| [Academia - Simulador IFRS 18 v2 (Fases 1 y 2)](workflows/academia-simulador-ifrs-18-v2-fases-1-y-2/) | 8 | Google Sheets, Webhooks |
| [🎓 Dashboard Educativo - Academia](workflows/dashboard-educativo-academia/) | 6 | HTTP / APIs REST, Webhooks, Zoom |
| [Dashboard Ventas Academia 3.0](workflows/dashboard-ventas-academia-3-0/) | 6 | Esperas y aprobaciones, Google Sheets, Webhooks |
| [🔐 Firma Contable - Portal & Auth](workflows/firma-contable-portal-auth/) | 10 | Webhooks |
| [📊 Meta Ads Dashboard - Academia](workflows/meta-ads-dashboard-academia/) | 18 | Esperas y aprobaciones, Google Analytics, HTTP / APIs REST, Meta Graph API, Webhooks |
| [🗂️ Panel Firma Contable - Clientes, Propuestas, Servicios y Proyectos](workflows/panel-firma-contable-clientes-propuestas-servicios-y-proyect/) | 20 | HTTP / APIs REST, Webhooks |

### Gestión interna (tareas, horas, propuestas y finanzas) (12)

| Flujo | Nodos | Integraciones clave |
|---|---|---|
| [📧 Academia - Aviso de pagos de la semana](workflows/academia-aviso-de-pagos-de-la-semana/) | 5 | Gmail, Programación (cron), Subflujos |
| [🧾 Alta de clientes - Clientes maestro](workflows/alta-de-clientes-clientes-maestro/) | 15 | Esperas y aprobaciones, Formularios n8n, HTTP / APIs REST |
| [🔄 Cambio de estado de propuesta - Propuestas](workflows/cambio-de-estado-de-propuesta-propuestas/) | 18 | Esperas y aprobaciones, Formularios n8n, HTTP / APIs REST |
| [Costos Academia: leer costos y gastos](workflows/costos-academia-leer-costos-y-gastos/) | 6 | HTTP / APIs REST, Subflujos |
| [Facturas No Domiciliados → Drive (capacitacion)](workflows/facturas-no-domiciliados-drive-capacitacion/) | 31 | Apify, ChatLevel (CRM + WhatsApp), Gmail, Google Drive, HTTP / APIs REST, IMAP, Procesamiento por lotes, Progr |
| [📝 Nueva propuesta - Propuestas](workflows/nueva-propuesta-propuestas/) | 16 | Esperas y aprobaciones, Formularios n8n, HTTP / APIs REST |
| [📅 Programar trabajo - Programación](workflows/programar-trabajo-programacion/) | 15 | Esperas y aprobaciones, Formularios n8n, HTTP / APIs REST |
| [⏱️ Registro semanal de horas - Form1](workflows/registro-semanal-de-horas-form1/) | 15 | Esperas y aprobaciones, Formularios n8n, HTTP / APIs REST |
| [📝 Tareas: asignar tarea](workflows/tareas-asignar-tarea/) | 13 | Formularios n8n, Gmail, HTTP / APIs REST |
| [✅ Tareas: completar tarea](workflows/tareas-completar-tarea/) | 15 | Formularios n8n, Gmail, HTTP / APIs REST |
| [📧 Tareas: resumen diario](workflows/tareas-resumen-diario/) | 4 | Gmail, HTTP / APIs REST, Programación (cron) |
| [🔎 Tareas: revisar tarea](workflows/tareas-revisar-tarea/) | 13 | Formularios n8n, Gmail, HTTP / APIs REST |

### Encuestas y datos académicos (12)

| Flujo | Nodos | Integraciones clave |
|---|---|---|
| [Reconciliación nocturna de encuestas (Airtable→Sheets)](workflows/reconciliacion-nocturna-de-encuestas-airtablesheets/) | 13 | Airtable, Esperas y aprobaciones, Gmail, Google Sheets, HTTP / APIs REST, Procesamiento por lotes, Programació |
| [Sync Airtable-Sheets - Encuesta al Docente - Especializaciones (11c)](workflows/sync-airtable-sheets-encuesta-al-docente-especializaciones-1-2/) | 4 | Airtable, Google Sheets |
| [Sync Airtable-Sheets - Encuesta al Docente - Especializaciones (13c)](workflows/sync-airtable-sheets-encuesta-al-docente-especializaciones-1/) | 4 | Airtable, Google Sheets |
| [Sync Airtable-Sheets - Encuesta al Docente - Especializaciones (24c)](workflows/sync-airtable-sheets-encuesta-al-docente-especializaciones-2/) | 4 | Airtable, Google Sheets |
| [Sync Airtable-Sheets - Encuesta al Docente - Talleres (10c)](workflows/sync-airtable-sheets-encuesta-al-docente-talleres-10c/) | 4 | Airtable, Google Sheets |
| [Sync Airtable-Sheets - Encuesta al Docente - Talleres (13c)](workflows/sync-airtable-sheets-encuesta-al-docente-talleres-13c/) | 4 | Airtable, Google Sheets |
| [Sync Airtable-Sheets - Encuesta al Docente - Talleres (9c)](workflows/sync-airtable-sheets-encuesta-al-docente-talleres-9c/) | 5 | Airtable, Esperas y aprobaciones, Google Sheets |
| [Sync Airtable-Sheets - Encuesta Final (genérica)](workflows/sync-airtable-sheets-encuesta-final-generica/) | 4 | Airtable, Google Sheets |
| [Sync Airtable-Sheets - Encuesta Final - IA Contable](workflows/sync-airtable-sheets-encuesta-final-ia-contable/) | 4 | Airtable, Google Sheets |
| [Sync Airtable-Sheets - Encuesta Inicial (genérica)](workflows/sync-airtable-sheets-encuesta-inicial-generica/) | 4 | Airtable, Google Sheets |
| [Sync Airtable-Sheets - Encuesta Inicial - IA Contable](workflows/sync-airtable-sheets-encuesta-inicial-ia-contable/) | 4 | Airtable, Google Sheets |
| [Sync Airtable-Sheets - Encuesta Inicial - NIIF](workflows/sync-airtable-sheets-encuesta-inicial-niif/) | 4 | Airtable, Google Sheets |

### Contenido y medios (3)

| Flujo | Nodos | Integraciones clave |
|---|---|---|
| [Meet Drive a Vimeo](workflows/meet-drive-a-vimeo/) | 26 | Data Tables de n8n, Esperas y aprobaciones, Google Drive, HTTP / APIs REST, Procesamiento por lotes, Programac |
| [Publicación en Redes Sociales](workflows/publicacion-en-redes-sociales/) | 25 | Airtable, Esperas y aprobaciones, HTTP / APIs REST, LinkedIn, Meta Graph API, Programación (cron) |
| [Zoom Recording to Vimeo (Pull) informes](workflows/zoom-recording-to-vimeo-pull-informes/) | 10 | HTTP / APIs REST, Vimeo, Webhooks, Zoom |

### Operaciones y utilidades (6)

| Flujo | Nodos | Integraciones clave |
|---|---|---|
| [Automatización de Calendario](workflows/automatizacion-de-calendario/) | 3 | Google Calendar |
| [Error WF](workflows/error-wf/) | 3 | Error Trigger, Gmail |
| [Inventario de Formularios Google (SLS + Academia)](workflows/inventario-de-formularios-google-sls-academia/) | 8 | Google Drive, Google Sheets |
| [Listar Sheets (detección de respuestas vinculadas)](workflows/listar-sheets-deteccion-de-respuestas-vinculadas/) | 6 | Google Drive |
| [Utilidad · Cargar lista en contactos especiales](workflows/utilidad-cargar-lista-en-contactos-especiales/) | 5 | Data Tables de n8n, Webhooks |
| [Utilidad · Sacar número de contactos especiales](workflows/utilidad-sacar-numero-de-contactos-especiales/) | 6 | Data Tables de n8n, Webhooks |

## Tecnologías

**JavaScript (Code)**, **HTTP / APIs REST**, **Webhooks**, **Esperas y aprobaciones**, **Google Sheets**, **Gmail**, **Google Drive**, **Data Tables de n8n**, **Subflujos**, **Programación (cron)**, **Procesamiento por lotes**, **Formularios n8n**, **Airtable**, **ChatLevel (CRM + WhatsApp)**, **El Peruano**, **SUNAT**, **Extracción de archivos**, **OpenAI**, **Apify**, **YouTube**, **Zoom**, **Meta Graph API**, **Modelos de lenguaje**, **SEACE**, **Vimeo**, **GitHub Actions**, **Herramientas del agente**, **AI Agent**, **Google Analytics**, **LinkedIn**, **Servidor MCP**, **Chat de n8n**, **Memoria de conversación**, **Compresión (ZIP)**, **Firecrawl**, **Waalaxy**, **Mercado Pago**, **Google Contacts**, **IMAP**, **Google Calendar**, **Error Trigger**

## Prácticas que aplico

- **Agentes de IA con herramientas propias**: servidor MCP en n8n y subflujos como herramientas, con la base de conocimiento en Google Drive.
- **Mantenimiento automático de la base**: un flujo maestro mensual busca normas nuevas, evita duplicados y deja un informe.
- **Webhooks y APIs REST** como columna vertebral de las integraciones (CRM, pagos, Zoom, scrapers).
- **Deduplicación** por clave única y *upsert* de contactos (buscar → actualizar o crear).
- **Subflujos reutilizables** con entradas tipadas y **lotes con pausas** para respetar los límites de las APIs.
- **Portales y formularios con login** (token con vencimiento) y aprobaciones humanas por correo antes de publicar.
- **Manejo de errores centralizado** con un *Error Workflow* que alerta por email.

## Cómo importar un flujo

1. Descargá el `workflow.json` de la carpeta del flujo.
2. En n8n: **Workflows → Import from File**.
3. Configurá las credenciales y reemplazá los valores marcados.

## Contacto

¿Querés algo así para tu empresa? Escribime por [LinkedIn](https://www.linkedin.com/in/kevin-marcos-ag%C3%BCi-manera-392aa9170/) o desde [mi web](https://kevinmarcos26.github.io/?de=github).
