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
## Implementación de LangChain en el RAG

## Mejora del contexto para las respuestas de las tools

## 

