## Descripción general

**[MCP](https://modelcontextprotocol.io/docs/getting-started/intro) es un protocolo estandarizado basado en [JSON-RPC](https://www.jsonrpc.org/specification) que permite a los modelos de lenguaje (LLMs) conectarse de forma segura con fuentes de datos externas y herramientas.**

Utiliza JSON-RPC [(Docs)](https://modelcontextprotocol.io/specification/2025-06-18/basic/index) como capa de comunicación para establecer un formato uniforme de mensajes entre clientes (típicamente plataformas de IA) y servidores que exponen capacidades específicas. A través de métodos predefinidos como `tools/list` y `tools/call`, MCP permite que los LLMs descubran y utilicen dinámicamente herramientas disponibles sin necesidad de configuración previa, mientras que la plataforma de IA se encarga de traducir las intenciones del modelo al formato JSON-RPC correspondiente.

### Elementos Clave

- **JSON-RPC**: Protocolo base de comunicación request/response
- **Descubrimiento dinámico**: Los LLMs pueden explorar qué herramientas están disponibles
- **Abstracción**: El LLM no ve la complejidad del protocolo, solo las herramientas
- **Estandarización**: Cualquier sistema puede implementar un servidor MCP compatible

### Resumen

En esencia, MCP es la "capa de integración estándar" entre los LLMs y el mundo exterior, usando JSON-RPC como su lenguaje común de comunicación.

## MCP Server

**Un MCP Server es el programa que expone herramientas y datos para que los modelos de IA puedan usarlos a través del protocolo MCP.**

Funciona como un "proveedor de servicios" que:
- Ofrece herramientas específicas (consultar bases de datos, leer archivos, enviar emails, etc.)
- Espera solicitudes en formato JSON-RPC del MCP Client
- Ejecuta las acciones solicitadas en el sistema real
- Devuelve los resultados al cliente

### Ejemplo Simple

Si tienes una base de datos de productos, el MCP Server sería quien:
1. Anuncia que tiene una herramienta llamada "buscar_productos"
2. Recibe la solicitud cuando el LLM quiere buscar algo
3. Ejecuta la búsqueda real en tu base de datos
4. Envía los productos encontrados de vuelta al LLM

### En Resumen

El MCP Server es el "ejecutor" que hace el trabajo real - conecta con tus sistemas, ejecuta las acciones y devuelve los resultados. Es como un asistente especializado que sabe hacer tareas específicas y las pone a disposición de los modelos de IA.

## MCP Client

**Un MCP Client es el componente que permite a los modelos de IA conectarse y usar herramientas externas a través del protocolo MCP.**

Funciona como un "traductor" que:
- Toma las solicitudes del modelo de IA ("necesito consultar la base de datos")
- Las convierte al formato JSON-RPC que entiende el servidor
- Envía la solicitud al servidor MCP correspondiente
- Recibe la respuesta y se la entrega al modelo en un formato que pueda usar

### Ejemplo Simple

Cuando el LLM dice "voy a buscar en tu base de datos", el MCP Client es quien realmente:
1. El LLM indica que tool debe ser utilizada 
2. Hace la solicitud al MCP Server con los datos generados por el LLM
3. Recibe los resultados del MCP Server
4. Se los pasa al LLM para que te los muestre

### En Resumen

El MCP Client es el "puente" que conecta a los modelos de IA con el mundo exterior, permitiéndoles usar herramientas y acceder a datos sin que el modelo tenga que preocuparse por los detalles técnicos de la comunicación.
