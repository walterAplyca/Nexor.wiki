## Descripción

El presente proyecto consiste en el desarrollo de un sistema inteligente que permite crear informes automáticos a partir de documentos Word y PDF almacenados en Google Drive, utilizando capacidades avanzadas de inteligencia artificial.

La solución implementa un enfoque basado en RAG (Retrieval-Augmented Generation), lo que permite que el modelo acceda al contenido real de los documentos como fuente de conocimiento contextual. De esta manera, el sistema actúa como un asistente que “lee todos los documentos por el usuario”, proporcionando respuestas precisas y generando informes en lenguaje natural basados en múltiples fuentes.

Para lograr una integración dinámica y modular, el sistema hace uso de una arquitectura con MCP (Multi-Component Prompting), tanto en su variante MCP Server, que centraliza el acceso a servicios externos como Google Drive y bases de conocimiento, como en el MCP Client, que permite gestionar flujos conversacionales e interacción con usuarios desde distintas interfaces.

### La solución permite 

* Consultar documentos mediante lenguaje natural (chat)

* Acceder a múltiples archivos como contexto simultáneo

* Generar nuevos informes y almacenarlos automáticamente en Google Drive

Escalar modularmente la inteligencia mediante herramientas ("tools") configurables

## Casos de uso
[Ver detalle Casos de uso](https://github.com/walterAplyca/Nexor/wiki/Casos-de-uso)

## Arquitectura y herramientas usadas

[Ver detalle Arquitectura y herramientas](https://github.com/walterAplyca/Nexor/wiki/Arquitectura-y-herramientas)

## Backend

[Ver detalle backend NestJS](https://github.com/walterAplyca/Nexor/wiki/Backend-NestJS)

## Frontend
To do

## Retos y lecciones aprendidas
[Ver detalle retos y lecciones](https://github.com/walterAplyca/Nexor/wiki/Retos-lecciones)

## Buenas prácticas
[Ver detalle buenas prácticas](https://github.com/walterAplyca/Nexor/wiki/Buenas-practicas)

