## RAG - Diagrama de componentes

![AplycaIA-Página-5 (2)](https://github.com/user-attachments/assets/aeca6f2f-b6b2-437c-bbfa-d9981d595548)

El sistema implementa una arquitectura **RAG (Retrieval-Augmented Generation)** diseñada para extraer, indexar y recuperar información de manera eficiente a partir de documentos almacenados en Google Drive.  
Utiliza **LangChain** en dos fases clave:  

## 1. Indexación de contenidos
- Los documentos son procesados mediante `TextSplitter` de LangChain, que divide el texto en *chunks* optimizados para búsqueda, aplicando un tamaño y solapamiento configurables para preservar el contexto.  
- Cada chunk se convierte en un embedding utilizando modelos de OpenAI y se almacena en un vector store (Pinecone) junto con metadatos como el nombre del archivo, la URL de acceso y el texto original.  

## 2. Búsqueda y recuperación de chunks
- Cuando el usuario realiza una consulta en lenguaje natural, LangChain ejecuta una búsqueda semántica sobre el vector store para localizar los chunks más relevantes.  
- El sistema construye un contexto consolidado a partir de esos chunks, manteniendo la coherencia y asegurando que la respuesta final esté sustentada por la información original de los documentos.  

Este enfoque permite:  
- Responder preguntas con información precisa y actualizada.  
- Mantener un enlace directo entre la respuesta y la fuente original (nombre de archivo y URL).  
- Facilitar la actualización del índice cuando se agregan o modifican documentos.  

La combinación de LangChain para la segmentación (*chunking*) e indexación, junto con la búsqueda semántica sobre embeddings, garantiza una experiencia de consulta robusta, escalable y adaptable a diferentes tipos de contenido.
