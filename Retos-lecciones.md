## Adaptación flexible del concepto MCP

En el proyecto, que consistió en un backend en NestJS encargado de exponer tools a través de endpoints HTTP y un frontend en NextJS que consumía dichas herramientas para responder preguntas de los usuarios con soporte de LLM y RAG, se aplicó el concepto de MCP (Model Context Protocol) sin utilizar directamente sus librerías oficiales.

Aunque MCP provee su propio protocolo y librerías para levantar el servidor, registrar tools y gestionar la comunicación entre MCP Server y MCP Client, en este caso se diseñó una arquitectura basada en endpoints: uno que expone el listado de tools en formato JSON y otro que permite su ejecución. De esta manera, el MCP Client puede consultar dinámicamente las herramientas disponibles, decidir cuál ejecutar y hacerlo mediante comunicación HTTP.

La lección aprendida es que, aun sin implementar las librerías nativas, se respetó el concepto central de MCP: la definición estandarizada de herramientas accesibles para un cliente que las selecciona y ejecuta. Esta aproximación demostró que el protocolo es suficientemente flexible para adaptarse a arquitecturas propias, lo que otorga independencia tecnológica, mayor control sobre la implementación y la posibilidad de integrarse fácilmente en entornos ya establecidos.

Este resultado constituye un logro del equipo, al haber logrado mantener la esencia de MCP y al mismo tiempo obtener una solución práctica, escalable y alineada con los objetivos del proyecto

## Prompt unificado para el manejo del chat

## Implementación de LangChain en el RAG

## Mejora del contexto para las respuestas de las tools

## 

