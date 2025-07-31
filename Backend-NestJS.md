

## Colección Postman
[Ir a colección](https://github.com/walterAplyca/Nexor/tree/main/Postman)
## Arquitectura del Backend en NestJS

El backend del proyecto está desarrollado con el framework **NestJS**, el cual permite estructurar de forma modular, escalable y mantenible aplicaciones del lado del servidor. NestJS combina la potencia de TypeScript con una arquitectura basada en decoradores, similar a Angular, lo que permite una organización clara de controladores, servicios y módulos.

### Objetivo del Backend

El objetivo principal del backend es orquestar la lógica del servidor para la ejecución de herramientas (Tools) mediante un patrón de comunicación **MCP (Model-Client-Protocol)**. Este protocolo permite que el cliente (MCP Client) pueda consultar una lista de herramientas disponibles, enviar solicitudes con argumentos específicos y recibir una respuesta generada por un LLM (modelo de lenguaje) usando la API de OpenAI.

### Estructura General

La aplicación está dividida en los siguientes componentes clave:

#### 1. **Módulo MCP Server**

- Exposición de endpoints REST para recibir solicitudes del cliente.
- Validación de datos de entrada (usando `Zod` o DTOs).
- Ejecución dinámica de las Tools registradas.

#### 2. **Servicio de Tools**

- Registro de cada Tool con su lógica específica: `consult_document`, `generate_report`, `generate_document`.
- Uso del patrón de estrategia para manejar distintas herramientas con un mismo controlador.
- Invocación de servicios externos (OpenAI, Pinecone, Google Drive) según corresponda.

#### 3. **Servicio de Embeddings**

- Generación de vectores a partir del contenido textual con el modelo `text-embedding-3-small` de OpenAI.
- Almacenamiento y consulta de embeddings en Pinecone.
- En el caso de consultas tipo RAG, se realiza una búsqueda semántica para traer los documentos más relevantes.

#### 4. **Servicio de Google Drive**

- Acceso a los documentos de Drive a través de una cuenta de servicio autenticada mediante variables de entorno.
- Extracción de texto desde archivos `.pdf`, `.docx` y `.doc` para generar los embeddings.
- Creación de nuevos documentos desde el backend y subida directa a carpetas específicas de Google Drive.

#### 5. **Soporte para RAG (Retrieval-Augmented Generation)**

- La tool `consult_document` utiliza embeddings previamente guardados en Pinecone.
- Se realiza una búsqueda semántica en Pinecone a partir de un mensaje del usuario.
- Los chunks más relevantes son inyectados en el prompt del LLM como contexto para generar una respuesta personalizada y precisa.
- Se filtran los resultados por tipo de documento (e.g., `cotización`, `reporte_horas`, `informe_incidencia`).

#### 6. **Tool Selector desde el MCP Client**

- El backend expone un endpoint `/tools` que permite consultar el listado de herramientas disponibles con su descripción, estructura de argumentos y nombre.
- Esto permite al MCP Client enviar toda la información al modelo LLM y que este decida cuál Tool usar según el mensaje del usuario.

### Seguridad y Escalabilidad

- Se usan Service Accounts con OAuth2 para integrarse de forma segura con Google Drive.
- El sistema está diseñado para permitir fácilmente la incorporación de nuevas Tools.
- Toda la lógica es desacoplada entre cliente y servidor, permitiendo la escalabilidad del proyecto en producción.
