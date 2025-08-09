## Indexación automática de documentos desde Google Drive

El sistema se conecta a Google Drive y procesa documentos en formatos como PDF y Word.

### Durante el proceso de indexación:

* Se extrae el contenido del documento.

* El texto se divide en fragmentos (chunks) con solapamiento para preservar el contexto.

* Cada fragmento se convierte en un embedding y se almacena en una base vectorial (Pinecone) junto con metadatos como:

  * Nombre del archivo
  * URL de acceso en Google Drive
  * Tipo de documento (ej. “cotización”, “reporte”, “incidencia”)
  * Fecha de indexación

## Búsqueda semántica avanzada (RAG)
Los usuarios pueden realizar búsquedas usando lenguaje natural para encontrar fragmentos relevantes de información sin necesidad de conocer el nombre exacto del archivo.
Características clave:

 * Las consultas no requieren palabras exactas, ya que se utiliza similitud vectorial.
 * Los resultados se devuelven con:
   * Texto contextual de los fragmentos encontrados.
   * Lista de archivos relacionados en formato JSON { fileName, url }.
   * Es posible aplicar filtros, por ejemplo, buscar solo dentro de “cotizaciones” o “reportes”.

## Generación de respuestas enriquecidas
A partir de los fragmentos recuperados, el sistema puede generar:
 * Resúmenes ejecutivos de documentos o conjuntos de documentos.
 * Respuestas a preguntas específicas basadas únicamente en el contenido disponible en la base vectorial.
 * Documentos nuevos (ej. un informe o propuesta) usando la información indexada como contexto.

## Integración con arquitectura MCP (Model Context Protocol)
El sistema expone y consume herramientas mediante MCP, permitiendo:

 * Que un MCP Server gestione herramientas como consult_document, generate_document o generate_quotation_file.
 * Que un MCP Client invoque estas herramientas vía HTTP o chat, manteniendo la lógica desacoplada.
 * Flexibilidad para integrar la IA con otras aplicaciones, flujos de trabajo y chatbots.

## Generación automatizada de cotizaciones
A partir de un historial de cotizaciones almacenadas en Google Drive, el sistema puede:
 * Buscar cotizaciones anteriores similares.
 * Extraer productos, precios y marcas.
 * Generar un nuevo documento de cotización en formato Word o PDF siguiendo un patrón predefinido.
 * Entregarlo listo para enviar al cliente

## Reportes y análisis desde chat o API
El usuario puede solicitar, por ejemplo:
 * “Muéstrame todas las incidencias reportadas este mes”.
 * “Genera un resumen comparando los últimos 3 reportes financieros”.
 * “Crea un informe de seguimiento de proyectos”.
 * El sistema extrae los datos necesarios desde Google Drive, aplica búsqueda semántica y genera el documento solicitado.



