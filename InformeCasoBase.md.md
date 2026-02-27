# 📄 Informe Técnico del Caso Cliente

## 🔖 Nombre del Taller

Taller 2 - Modelado de Arquitectura Empresarial para la Gestión de Información en la Clínica Salud Viva

## 👥 Integrantes del equipo

* Daniel Santiago Ramírez Chinchilla (danielsramirez@unisabana.edu.co | Santii08)
* Juan Pablo Aponte Veloza (juanapve@unisabana.edu.co)
* Julian Andres Pedraza Padilla (julianpepa@unisabana.edu.co)

---

# Taller — Modelado de Información: Sistema de Gestión de Encuestas Académicas
*Curso AREM — Arquitectura Empresarial · Universidad de La Sabana*

---

## Descripción general del trabajo

El objetivo de este taller fue modelar la estructura de información del proceso de gestión de encuestas académicas desde el enfoque de Arquitectura Empresarial, identificando las entidades principales que intervienen en la distribución de reportes, el seguimiento del estado de respuesta y la comunicación entre la Directiva y los Directores de Programa.

El proceso de encuestas académicas maneja múltiples flujos de información relacionados con la generación de reportes consolidados, la personalización de la información por carrera y el envío a profesores de planta y cátedra. Debido a esto, es fundamental contar con un modelo de información bien estructurado que permita organizar los datos y facilitar la interoperabilidad entre el sistema proveedor de encuestas, la Directiva y los actores receptores del proceso.

Durante el desarrollo del taller, se identificaron las entidades principales del dominio académico-administrativo y sus relaciones, permitiendo representar cómo fluye la información dentro del sistema. Este tipo de modelado es fundamental en procesos institucionales, ya que permite garantizar la integridad, disponibilidad y trazabilidad de la información sobre el estado de participación en las encuestas.

---

## Proceso de desarrollo

Para el desarrollo del modelo, el equipo utilizó principios de Arquitectura Empresarial enfocados en el modelado de información, identificando primero las entidades principales del sistema basadas en el contexto del proceso de encuestas.

Inicialmente, se analizaron los procesos principales del flujo: la generación del reporte general por parte del Proveedor, el procesamiento y personalización del reporte por parte de la Directiva, y la recepción del reporte por parte de los profesores. A partir de este análisis, se identificaron las entidades clave: **Directiva, Reporte, Carrera, Encuesta y Profesor**.

Posteriormente, se utilizó la herramienta **Draw.io** para construir el diagrama de entidades en notación Chen y el diagrama de contexto de negocio en notación de tablas relacionales, representando las relaciones entre entidades. Se estableció, por ejemplo, que la Directiva genera múltiples reportes, que cada reporte corresponde a una carrera específica, que un reporte contiene el estado de múltiples encuestas y que un único reporte es enviado tanto a profesores de planta como de cátedra de la misma carrera.

Finalmente, el modelo fue revisado y ajustado para asegurar que representara correctamente el flujo de información dentro del proceso. Este proceso es similar al utilizado en el diseño de sistemas de gestión académica, donde el modelo de información es la base para garantizar que cada actor reciba únicamente la información que le corresponde, protegiendo la confidencialidad entre programas.

---

## Análisis del modelo propuesto

El modelo propuesto está estructurado como un modelo de entidades de información, el cual representa los datos principales que utiliza el sistema de gestión de encuestas académicas.

Las entidades identificadas fueron:

- Directiva
- Reporte
- Carrera
- Encuesta
- Profesor

Estas entidades permiten representar la información fundamental del sistema y las relaciones entre ellas. Por ejemplo, la Directiva genera múltiples reportes personalizados por carrera, lo que refleja el funcionamiento real del proceso, donde un único reporte consolidado recibido del Proveedor debe ser segmentado manualmente para ser distribuido a cada programa de forma confidencial.

Este modelo representa adecuadamente las necesidades del proceso, ya que permite organizar la información académica y administrativa, y facilita la comprensión de por qué la Directiva es el actor con mayor carga operativa dentro del flujo. Además, evidencia las oportunidades de automatización que podrían aliviar ese cuello de botella.

Se tomaron los siguientes supuestos:

- Cada Directiva tiene un identificador único y es responsable de la distribución de los reportes.
- Cada Reporte está asociado a una única Carrera, garantizando confidencialidad entre programas.
- Un mismo Reporte es compartido con todos los profesores (planta y cátedra) de esa Carrera, diferenciados por el atributo **Tipo** en la entidad Profesor.
- Cada Encuesta está asociada a un Reporte específico y registra el estado de respuesta individual.
- La información se gestiona de forma centralizada por la Directiva antes de ser distribuida.

Desde el punto de vista teórico, este modelo sigue los principios del modelado entidad-relación propuestos por Peter Chen (1976), ampliamente utilizados en el diseño de sistemas de información. Este enfoque permite garantizar la integridad de los datos y facilita el desarrollo de sistemas escalables y mantenibles.

En sistemas reales como plataformas LMS (Learning Management Systems) o sistemas de gestión académica universitaria, este tipo de modelado es esencial para asegurar la correcta distribución de información entre actores con distintos niveles de acceso.

---

## Diagrama final entregado

El modelo incluye dos representaciones complementarias:

**Figura 1 — Modelo Entidad–Relación (Notación Chen):** representa las entidades, sus atributos y las relaciones entre ellas mediante la notación clásica de rombos y óvalos.

**Figura 2 — Diagrama de Contexto de Negocio (Notación Tablas Relacionales):** representa el modelo físico con tablas, claves primarias (PK) y claves foráneas (FK), incluyendo la tabla intermedia **Reporte_Profesor** que modela la relación muchos a muchos entre reportes y profesores.

Los diagramas muestran las siguientes relaciones:

- La Directiva **genera** uno o muchos Reportes (1:N).
- Un Reporte **corresponde a** una única Carrera (N:1).
- Un Reporte **contiene** una o muchas Encuestas (1:N).
- Una Carrera **tiene** muchos Profesores (1:N).
- Un Profesor **responde** una Encuesta (N:1).
- Un Reporte es **recibido por** muchos Profesores de la misma Carrera (N:M, resuelta mediante la tabla intermedia Reporte_Profesor).

---

## Tabla de entidades

| Nombre de la entidad | Tipo | Descripción | Responsable |
|---|---|---|---|
| Directiva | Entidad | Representa al actor que recibe el reporte general y lo distribuye personalizado por carrera | Coordinación académica |
| Reporte | Entidad | Representa el archivo Excel generado por carrera con el estado de las encuestas | Sistema / Directiva |
| Carrera | Entidad | Representa el programa académico al que pertenecen los profesores y al que corresponde el reporte | Institución |
| Encuesta | Entidad | Representa el instrumento de evaluación cuyo estado de respuesta se informa en el reporte | Sistema Proveedor |
| Profesor | Entidad | Representa al docente (planta o cátedra) que recibe el reporte y debe responder la encuesta | Carrera |
| Reporte_Profesor | Entidad intermedia | Resuelve la relación N:M entre Reporte y Profesor, registrando el envío a cada docente | Sistema |

---

## Investigación complementaria

### Tema investigado

Modelado de datos y Arquitectura Empresarial en sistemas de gestión académica e institucional.

### Resumen

El modelado de datos es una parte fundamental de la Arquitectura Empresarial, ya que permite representar la estructura de la información dentro de una organización. Uno de los modelos más utilizados es el modelo entidad-relación, propuesto por Peter Chen en 1976, el cual permite identificar las entidades principales y sus relaciones de forma visual y estructurada (Chen, 1976).

En el sector educativo e institucional, este tipo de modelado es especialmente relevante debido a la gran cantidad de información que se maneja sobre docentes, programas académicos, evaluaciones y reportes de seguimiento. Sistemas como los *Learning Management Systems* (LMS) o las plataformas de gestión académica universitaria utilizan modelos de entidades para organizar la información y garantizar que cada actor acceda únicamente a los datos que le corresponden, en cumplimiento de principios de confidencialidad y seguridad de la información (IBM, 2025).

Frameworks como **TOGAF** establecen que la arquitectura de datos es uno de los cuatro pilares fundamentales de la arquitectura empresarial, junto con la arquitectura de negocio, de aplicación y de tecnología (The Open Group, 2022). En este contexto, el modelo ERD desarrollado en el taller representa la capa de arquitectura de datos del proceso de encuestas, permitiendo identificar con claridad las entidades, sus atributos y las reglas de negocio que gobiernan sus relaciones.

En el contexto de este taller, el modelado de entidades permitió evidenciar por qué el proceso actual concentra demasiada carga operativa en la Directiva: la ausencia de automatización en la segmentación de reportes por carrera es precisamente una consecuencia de no contar con un modelo de datos que soporte esa funcionalidad de forma nativa en el sistema Proveedor.

---

## Referencias

Chen, P. P.-S. (1976). The entity-relationship model — Toward a unified view of data. *ACM Transactions on Database Systems, 1*(1), 9–36. https://doi.org/10.1145/320434.320440

IBM. (2025). *What is an entity relationship diagram?* https://www.ibm.com/think/topics/entity-relationship-diagram

Lucidchart. (2025). *What is an entity relationship diagram (ERD)?* https://www.lucidchart.com/pages/er-diagrams

The Open Group. (2022). *TOGAF Standard, Version 10*. https://www.opengroup.org/togaf

Anthropic. (2025). *Claude* (claude-sonnet-4-6) [Large language model]. https://claude.ai

---

*Este documento hace parte de la entrega del taller del curso AREM (Arquitectura Empresarial) — Universidad de La Sabana.*