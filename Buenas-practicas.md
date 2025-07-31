## Flujo de trabajo

### GitHub Flow

<img width="600" height="126" alt="descarga" src="https://github.com/user-attachments/assets/6d445290-4813-4a6b-a0ec-0a9c12e40952" />

GitHub Flow es un flujo de trabajo de Git sencillo y popular, ideal para equipos que hacen desarrollo continuo o despliegues frecuentes. Se basa en las siguientes etapas:

- Crear una nueva rama desde main (feature/..., fix/..., etc.).
- Trabajar y hacer commits en esa rama.
- Abrir un Pull Request (PR) contra main una vez lista la funcionalidad o corrección.
- Revisión de código por otro miembro del equipo.
- Merge a main cuando se aprueba.

## 💪 Pruebas Unitarias y Análisis de Calidad

En este proyecto se han adoptado buenas prácticas de desarrollo enfocadas en la calidad y mantenibilidad del código. A continuación, se describe cómo se implementan estas prácticas mediante pruebas unitarias, análisis de cobertura y escaneo de calidad con SonarQube, todo integrado en el pipeline de **GitHub Actions**.

---

### ✅ Pruebas Unitarias

Las pruebas unitarias son la primera línea de defensa para asegurar el correcto funcionamiento de las funcionalidades del sistema. Estas pruebas verifican que cada unidad de código (como servicios, controladores o utilidades) se comporte de forma esperada de manera aislada.

**Beneficios:**

- Detectan errores de forma temprana.
- Facilitan el refactor del código sin miedo a romper funcionalidad.
- Documentan el comportamiento esperado del sistema.

En el proyecto, se utiliza **Jest** para la ejecución de pruebas unitarias, y se ha estandarizado su uso con scripts definidos en `package.json`.

---

### 📈 Cobertura de Código

Como parte del pipeline, se ejecuta el comando `yarn run test:cov` que genera un reporte de **cobertura de código**. Esta métrica nos permite saber qué porcentaje del código está siendo ejecutado durante las pruebas.

**Cobertura no es garantía de calidad**, pero una cobertura alta aumenta la confianza en la robustez del sistema.

Se han configurado exclusiones específicas para archivos que no aportan valor directo a la lógica del negocio, como archivos `main.ts`, `*.dto.ts` o entidades.

---

### 🔍 Análisis Estático con SonarQube

Después de ejecutar las pruebas, el pipeline realiza un análisis de código con **SonarQube**. Esta herramienta escanea el proyecto para detectar:

- Vulnerabilidades de seguridad.
- Bugs y code smells.
- Duplicación de código.
- Cumplimiento de estándares de codificación.

**Integrar SonarQube al pipeline garantiza:**

- Control de calidad automatizado en cada cambio.
- Mejora continua del código.
- Prevención de deuda técnica.

---

### ♻️ Integración Continua con GitHub Actions

Todo el proceso anterior está automatizado con **GitHub Actions**, de modo que se ejecuta de forma consistente ante cada Pull Request o push a ramas principales.

El flujo incluye:

1. Instalación de dependencias.
2. Ejecución de pruebas unitarias y cobertura.
3. Escaneo con SonarQube.

Esto garantiza que **todo cambio sea validado antes de integrarse al código principal**, promoviendo un entorno de desarrollo más confiable y profesional.




