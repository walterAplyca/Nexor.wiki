## MCP SERVER Diagrama de componentes
![AplycaIA-Tools](https://github.com/user-attachments/assets/bc252ebe-5c37-4db1-893a-981965fd38e3)

El MCP Server expone un conjunto de tools que el MCP Client puede descubrir (mediante list_tools) e invocar. A continuación se describen las tools reales del proyecto y cómo se comportan.

## Tools
### consult_document_existing
Descripción (breve): Busca y genera una respuesta basada en contenidos indexados (RAG) de documentos en Google Drive, usando como entrada el historial de chat.

Qué hace (flujo):

Recibe el chat (historial de mensajes).

* Extrae la última intención / mensaje y/o genera un resumen del contexto.

* Consulta la base vectorial (Pinecone) para recuperar los chunks relevantes filtrando por typeFile si aplica.

* Concatena los chunks (contexto) y los pasa a un LLM para redactar la respuesta final.

* Devuelve la respuesta de la IA y un listado de fuentes (nombre de archivo + url).

Entrada (parámetros):

chat: [{ role: 'system'|'user'|'assistant', content: string }, ...]

Salida esperada: Un texto generado por la IA y files: [{fileName, url}] (además de metadatos opcionales).

### draft_quotation
Descripción (breve): Genera una “pre-vista de cotización” o reporte formateado (para revisión) a partir del historial de chat y contexto recuperado.

Qué hace (flujo):

* Usa el historial chat para entender la petición.

* Recupera contexto relevante desde Pinecone (RAG).

* Pide al LLM redactar una cotización / reporte con una estructura concreta (Título, descripción de actividades, tabla de Producto/Precio/Marca, tiempo de entrega).

* Devuelve la pre-vista en formato estructurado para que otro proceso la convierta en documento final.

Entrada (parámetros):

chat: [{ role: 'system'|'user'|'assistant', content: string }, ...]

Salida esperada: Texto formateado (preview) y referencias (archivos) si las hay.

### generate_quotation_file
Descripción (breve): Crea un documento real (Word / Google Doc) y lo guarda en Google Drive usando la información que viene en argumentos (estructura DocumentContent).

Qué hace (flujo):

* Recibe argumentos con la estructura DocumentContent.

* Llama al servicio de generación de documentos que construye el Word/Google Doc (título, descripción, lista de tareas, tabla de actividades y tiempo de entrega).

* Sube el archivo a la carpeta configurada en Drive (usa parents: [GOOGLE_DRIVE_FOLDER_ID] y supportsAllDrives: true cuando aplique).

* Devuelve fileId y link (webViewLink).

Entrada (parámetros):

document: objeto DocumentContent:

`{`
  `title: string;`
  `generalDescription: string;`
  `tasks: string[];`
  `activities: { title: string; hours: number }[];`
  `deliveryTime: string;`
  `notes: string;`
`}`
Salida esperada: { fileId: string, link: string }

## Función list_tools
El MCP Server expone una función list_tools (o endpoint equivalente) que devuelve el catálogo de herramientas registradas. Esa respuesta permite al MCP Client construir prompts o tomar decisiones automáticas sobre qué tool invocar.

Ejemplo de respuesta JSON para list_tools
Este JSON es el formato que recomiendo devolver para que el MCP Client lo use directamente (incluye nombre, descripción corta y esquema de parámetros):