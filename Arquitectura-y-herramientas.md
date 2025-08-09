## Arquitectura

### Diagrama de Arquitectura
![AplycaIA-DiagramaNexor (1)](https://github.com/user-attachments/assets/10b00da9-c64c-4a76-a083-f65a0aec5988)

## Tecnologías utilizadas en el proyecto

### 🧠OpenAI

OpenAI se emplea en tres áreas fundamentales del proyecto:

- **Generación de embeddings:**  
  Se utiliza el modelo `text-embedding-3-small` para convertir el contenido textual de documentos en vectores numéricos de alta calidad. Estos vectores se usan para realizar búsquedas semánticas precisas y rápidas en la base de datos vectorial.

- **Chat con LLM:**  
  OpenAI permite interactuar con un modelo de lenguaje (LLM) para generar respuestas naturales, útiles y contextualizadas a partir del contenido extraído de los documentos. Esto se aplica directamente en las tools `consult_document`, `generate_report`, entre otras.

- **Selección de tools (via MCP Client):**  
  Se usa el modelo de lenguaje para analizar la intención del usuario y seleccionar automáticamente cuál herramienta (tool) debe ejecutarse dentro del flujo del MCP (Multi-Command Protocol), mejorando la usabilidad y automatizando decisiones del sistema.

---

### 🧩 Base de datos vectorial Pinecone

Pinecone actúa como el motor de recuperación semántica:

- Se utiliza para **almacenar embeddings**, **chunks** (fragmentos de texto de documentos) y su correspondiente **metadata**.
- Permite realizar búsquedas vectoriales altamente eficientes, devolviendo fragmentos de documentos más relevantes según el contexto de la consulta del usuario.
- La metadata almacenada (como `filterType`, URLs y tipo de documento) permite realizar filtros y segmentar resultados según la intención o tipo de consulta.

---

### ☁️ Google Cloud Platform (GCP) y Google Drive

- **Google Drive**:
  - Es el repositorio principal de documentos Word y PDF que alimentan el sistema RAG (Retrieval-Augmented Generation).
  - Actúa también como lugar de destino para guardar documentos generados automáticamente por la tool `generate_document` (por ejemplo, cotizaciones).
  
- **GCP (Google Cloud Platform)**:
  - Proporciona la autenticación mediante cuentas de servicio.
  - Permite gestionar el acceso seguro y controlado a la API de Google Drive.

---

### 🧱 Frameworks utilizados

#### NestJS

- Se eligió **NestJS** como framework para el desarrollo del backend debido a su arquitectura modular, su soporte para TypeScript y su orientación a buenas prácticas.
- Permite generar APIs REST robustas, limpias y fáciles de mantener, facilitando además la integración con herramientas como Google Drive, Pinecone y OpenAI.

#### Next.js

- **Next.js** se utiliza como base para la aplicación web que interactúa con el usuario.
- Su lado **backend (API Routes)** permite incorporar la lógica del **MCP Client**, que se comunica con el MCP Server para seleccionar y ejecutar tools automáticamente.

## RAG

[Ver detalle RAG](https://github.com/walterAplyca/Nexor/wiki/RAG)

## MCP
[Ver detalle MCP](https://github.com/walterAplyca/Nexor/wiki/Model-Context-Protocol-(MCP))
### MCP SERVER
[Ver detalle MCP Server](https://github.com/walterAplyca/Nexor/wiki/MCP-Server)
### MCP Client
JORGE AQUI VA SU TEXTO PARA DETALLAR MCP Cliente

