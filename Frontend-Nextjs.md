## Descripción del Proyecto

Este proyecto implementa un sistema de chat conversacional que integra un modelo de lenguaje (OpenAI) con capacidades extendidas mediante el Model Context Protocol (MCP). La arquitectura está diseñada con un enfoque en la seguridad y la optimización de las interacciones.

## Características Principales

- **Arquitectura Segura**: Utiliza Next.js como capa intermedia (API) entre el cliente y el LLM, protegiendo las claves de API y credenciales sensibles del lado del servidor.

- **Integración MCP**: Implementa el Model Context Protocol para extender las capacidades del LLM con herramientas personalizadas como `consultar_documento` y `crear_cotizacion`.

- **Gestión Inteligente de Contexto**: Cuando el modelo requiere ejecutar una herramienta específica, el sistema genera automáticamente un prompt unificado que consolida todo el historial de la conversación, optimizando la consulta para obtener resultados más precisos.

- **Flujo de Trabajo Dinámico**: 
  1. Registro automático de herramientas disponibles en el LLM
  2. Detección de intención para ejecutar herramientas específicas
  3. Generación de prompts contextualizados
  4. Ejecución segura de herramientas a través de la API

## Stack Tecnológico

### Frontend y Diseño
- [**Tailwind CSS**:](https://tailwindcss.com/) Framework de utilidades CSS que permite crear interfaces modernas y responsivas con un diseño consistente y altamente personalizable
- [**Motion**:](https://motion.dev/) Biblioteca de animaciones para JavaScript que enriquece la experiencia del usuario con transiciones suaves, animaciones de entrada/salida y efectos visuales interactivos en el chat

### Backend y Conexión
- [**Next.js**:](https://nextjs.org/docs) Framework fullstack que maneja tanto el frontend como las rutas API
- [**OpenAI SDK**:](https://github.com/openai/openai-node) Librería oficial para la integración con los modelos de OpenAI, facilitando la comunicación segura y eficiente con el LLM

### Protocolos
- [**Model Context Protocol (MCP)**:](https://github.com/walterAplyca/Nexor/wiki/Model-Context-Protocol-(MCP)) Para la extensión de capacidades del modelo

## Conclusión

Esta combinación tecnológica permite crear una experiencia de chat fluida, visualmente atractiva y funcionalmente robusta, donde las animaciones mejoran la percepción de respuesta del sistema mientras se mantiene la seguridad y eficiencia en las operaciones.
