## Adaptación flexible del concepto MCP

En el proyecto, que consistió en un backend en NestJS encargado de exponer tools a través de endpoints HTTP y un frontend en NextJS que consumía dichas herramientas para responder preguntas de los usuarios con soporte de LLM y RAG, se aplicó el concepto de MCP (Model Context Protocol) sin utilizar directamente sus librerías oficiales.

Aunque MCP provee su propio protocolo y librerías para levantar el servidor, registrar tools y gestionar la comunicación entre MCP Server y MCP Client, en este caso se diseñó una arquitectura basada en endpoints: uno que expone el listado de tools en formato JSON y otro que permite su ejecución. De esta manera, el MCP Client puede consultar dinámicamente las herramientas disponibles, decidir cuál ejecutar y hacerlo mediante comunicación HTTP.

La lección aprendida es que, aun sin implementar las librerías nativas, se respetó el concepto central de MCP: la definición estandarizada de herramientas accesibles para un cliente que las selecciona y ejecuta. Esta aproximación demostró que el protocolo es suficientemente flexible para adaptarse a arquitecturas propias, lo que otorga independencia tecnológica, mayor control sobre la implementación y la posibilidad de integrarse fácilmente en entornos ya establecidos.

Este resultado constituye un logro del equipo, al haber logrado mantener la esencia de MCP y al mismo tiempo obtener una solución práctica, escalable y alineada con los objetivos del proyecto

## Manejo de contexto conversacional mediante prompt unificado

Durante la implementación del chat en NextJS, se presentó la dificultad de que el backend, al no mantener estado, solo procesaba la última pregunta del usuario. Esto limitaba la experiencia conversacional, reduciéndola a interacciones de una sola pregunta–respuesta.

La solución implementada consistió en un ajuste en el frontend: guardar la última pregunta del usuario y la última respuesta del sistema, y a partir de ellas construir un prompt unificado. Este prompt es procesado por el LLM, quien utiliza ambos elementos para generar un nuevo contexto antes de responder.

Aunque no se maneja el historial completo de la conversación, esta técnica permite mantener un contexto suficiente y coherente, logrando que las respuestas del sistema sean más relevantes y alineadas con la interacción previa.

La lección aprendida es que, con estrategias como el prompt unificado, es posible superar las limitaciones de un backend sin estado y mantener una experiencia conversacional fluida, lo que representa un avance significativo en la calidad del chat y la satisfacción del usuario.

## Uso de librerías especializadas para embeddings con solapamiento en sistema RAG

En las primeras etapas del proyecto se implementaron funciones propias desde cero para la creación, inserción y consulta de embeddings en la base de datos. Aunque esta aproximación cumplía su propósito, el código resultaba más extenso, difícil de mantener y no contemplaba técnicas avanzadas como el solapamiento de fragmentos de texto, lo que limitaba la calidad de las búsquedas semánticas.

Posteriormente, se integraron las librerías de LangChain, utilizando componentes como RecursiveCharacterTextSplitter, OpenAIEmbeddings y PineconeStore, lo que permitió incorporar solapamiento en la generación de embeddings y optimizar tanto la inserción como la consulta de datos.

La lección aprendida es que el uso de librerías especializadas no solo reduce la complejidad y el volumen de código propio, sino que también mejora la precisión de las búsquedas y la eficiencia en el procesamiento de información. Esta transición representó un avance importante al aprovechar buenas prácticas ya consolidadas en la comunidad.

## Mejora en la precisión de búsqueda mediante agrupamiento por documento
**Antes:**
El sistema realizaba búsquedas vectoriales en Pinecone y recuperaba los top K chunks más similares a la consulta, sin distinguir de qué documento provenían. Esto causaba que los resultados mezclaran información de múltiples documentos, lo que afectaba la coherencia y el contexto de las respuestas, especialmente cuando se necesitaba mantener la narrativa o estructura de un solo archivo.

**Problema:**
Aunque aumentar el número de chunks recuperados mejoraba el contexto, también aumentaba el riesgo de incluir fragmentos irrelevantes de otros documentos. Por otro lado, limitar el número de chunks mejoraba la precisión pero sacrificaba el contexto necesario para respuestas completas.

**Implementación:**
Se incorporó una lógica de agrupamiento por fileId (identificador de documento) en los resultados de búsqueda. Cada chunk ahora incluye metadatos con su fileId, y los resultados se agrupan por este campo. Luego, se selecciona el grupo de chunks más relevante en conjunto, usando la suma de los score de similitud como criterio.

Ventajas de Cosine Similarity
Ideal para texto y NLP: Los embeddings generados por modelos como OpenAI, Cohere, etc., están diseñados para capturar significado, no magnitud. Cosine ignora la magnitud y se enfoca en la dirección semántica.
Robusto ante variaciones de escala: Si dos textos tienen diferente longitud o densidad de información, Cosine sigue funcionando bien.
Muy usado en semántica: Es la métrica más común en sistemas de búsqueda semántica, recomendadores y clasificación de texto.

<img width="850" height="450" alt="image" src="https://github.com/user-attachments/assets/357cb20e-1515-4c28-9a34-6ab97208532a" />


**Resultado:**
La búsqueda ahora recupera múltiples chunks del mismo documento, manteniendo el contexto completo y evitando la mezcla de información entre archivos. Esto mejora significativamente la calidad de las respuestas generadas, especialmente en casos donde la consulta depende de la estructura o narrativa de un solo documento.

## Mejora en la generación de documentos Word desde NestJS

Anteriormente, el sistema requería un objeto DocumentContent con múltiples campos estructurados (como generalDescription, tasks, activities, etc.) para generar un archivo Word. Aunque funcional, este enfoque limitaba la flexibilidad y fidelidad del contenido, ya que el documento debía construirse a partir de datos fragmentados y no reflejaba con precisión el formato original que los usuarios proporcionaban.

Ahora, el campo content acepta directamente un string en formato Markdown, lo que permite:

Mantener el formato original del contenido (encabezados, listas, negritas, etc.).
Evitar la necesidad de descomponer el contenido en múltiples campos.
Mejorar la fidelidad del documento generado respecto al texto fuente.

Se integraron las siguientes herramientas:

marked: para convertir Markdown a HTML.
html-to-docx: para convertir HTML a un archivo Word (.docx).
Este flujo permite transformar el contenido Markdown en un documento Word que se sube automáticamente a Google Drive, manteniendo el formato original del texto.

**Beneficios**
Mayor flexibilidad: se puede usar cualquier estructura Markdown sin modificar el backend.
Menor acoplamiento: el frontend puede enviar contenido libre sin preocuparse por la estructura del JSON.
Mejor experiencia de usuario: el documento generado es más fiel al texto que el usuario proporciona.


