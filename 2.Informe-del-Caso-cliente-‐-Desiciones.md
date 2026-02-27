# Informe de Decisiones de Modelado y Diseño
## Sistema de Gestión de Encuestas Académicas

**Curso:** AREM — Arquitectura Empresarial  
**Universidad:** Universidad de La Sabana  
**Año:** 2025

---

## 1. Introducción

El presente informe documenta y justifica las decisiones tomadas durante el proceso de modelado y diseño del sistema de gestión de encuestas académicas. Estas decisiones abarcan tres dimensiones: el **modelado del Diagrama Entidad-Relación (ERD)**, el **diseño del diagrama de flujo con swimlanes** y las **decisiones sobre el proceso mejorado**. Cada decisión es presentada con su contexto, las alternativas consideradas y la justificación de la elección final.

El proceso analizado parte de una problemática real: la Directiva (Johana) recibe un reporte consolidado del Proveedor del sistema de encuestas y debe distribuirlo manualmente, de forma personalizada, a cada Director de Programa. Este proceso concentra una carga operativa excesiva en un solo actor y es altamente susceptible a errores humanos.

---

## 2. Decisiones de Modelado del ERD

### 2.1 Selección de entidades

**Decisión:** se definieron cinco entidades principales — Directiva, Reporte, Carrera, Encuesta y Profesor — más una entidad intermedia: Reporte_Profesor.

**Alternativas consideradas:**
- Incluir al Proveedor como entidad dentro del ERD.
- Separar Profesor en dos entidades: ProfesorPlanta y ProfesorCátedra.
- Incluir al Director de Programa como entidad independiente.

**Justificación:** el Proveedor fue excluido como entidad del ERD porque su rol en el proceso es el de origen externo del dato, no un actor que almacene o gestione información dentro del sistema modelado. Su participación está representada en el diagrama de flujo, donde sí tiene un carril propio.

La decisión de no separar Profesor en dos entidades responde a un principio de economía de modelado: ambos tipos de profesor comparten los mismos atributos (ID, Nombre, Cédula, Carrera) y la única diferencia es el valor del atributo **Tipo**. Crear dos entidades separadas habría generado redundancia estructural sin aportar valor semántico adicional al modelo. El atributo discriminador Tipo (planta / cátedra) resuelve esta distinción de forma más limpia y escalable.

El Director de Programa fue excluido como entidad dado que, en el contexto de este proceso, su rol es el de receptor final del reporte. Su información no es gestionada directamente dentro del flujo modelado, y su inclusión habría complejizado el modelo sin reflejar relaciones que el sistema gestione activamente.

### 2.2 Definición de la relación N:M entre Reporte y Profesor

**Decisión:** se creó la entidad intermedia **Reporte_Profesor** para resolver la relación muchos a muchos entre Reporte y Profesor.

**Alternativas consideradas:**
- Modelar la relación como atributo multivaluado dentro de Reporte.
- Ignorar la cardinalidad N:M y simplificarla como 1:N.

**Justificación:** un mismo reporte es recibido por múltiples profesores (todos los de la carrera correspondiente), y un profesor puede recibir múltiples reportes a lo largo del tiempo. Ignorar esta cardinalidad habría producido un modelo incorrecto que no reflejaría la realidad del proceso. La tabla intermedia Reporte_Profesor permite además registrar la fecha de envío a cada profesor, dato relevante para auditar el proceso.

### 2.3 Atributos seleccionados por entidad

**Decisión:** se incluyeron únicamente los atributos mínimos necesarios para identificar cada entidad y soportar las relaciones del modelo.

**Justificación:** en un modelo conceptual, la sobrespecificación de atributos genera ruido visual y desvía el foco del análisis hacia detalles de implementación. Se priorizaron los identificadores únicos (IDs), los atributos descriptivos esenciales (Nombre, Fecha, Estado) y el atributo discriminador (Tipo en Profesor). Atributos operativos como correo electrónico, contraseña o campos de auditoría se dejaron para el modelo físico.

---

## 3. Decisiones del Diagrama de Flujo

### 3.1 Selección de actores y swimlanes

**Decisión:** se definieron tres carriles: **Proveedor**, **Directiva** y **Director de Programa**.

**Alternativas consideradas:**
- Usar dos carriles: Sistema y Usuario.
- Incluir un cuarto carril para Profesores.
- Usar los carriles Johana y Sistema (como en el primer borrador del diagrama).

**Justificación:** los tres actores seleccionados representan los roles funcionales reales del proceso: quien origina el dato (Proveedor), quien lo procesa y distribuye (Directiva) y quien lo recibe (Director de Programa). La inclusión de Profesores como carril adicional habría desviado el foco del proceso principal hacia un subproceso secundario (el llenado de la encuesta), que aunque relacionado, no es el objeto central del flujo modelado. Los carriles genéricos "Sistema / Usuario" fueron descartados porque difuminan las responsabilidades reales de cada actor, ocultando precisamente el problema central: la sobrecarga de la Directiva.

### 3.2 Incorporación de la compuerta de decisión ¿más programas?

**Decisión:** se incluyó una compuerta de decisión tipo XOR al final del ciclo de creación de archivos, que evalúa si quedan más programas por procesar.

**Alternativas consideradas:**
- Modelar el ciclo como un subproceso colapsado.
- No representar el ciclo y simplificar el flujo.

**Justificación:** la compuerta de decisión es la representación más fiel de lo que ocurre en la realidad: la Directiva repite el proceso de filtrado y creación de archivos una vez por cada programa, de forma secuencial. Ocultar este ciclo habría generado un modelo que subestima la carga operativa real del proceso, uno de los hallazgos más importantes del análisis. Representarlo explícitamente hace visible el problema y justifica las propuestas de mejora.

### 3.3 Uso de mensajes (sobres) para representar comunicaciones

**Decisión:** se utilizaron símbolos de mensaje (sobre) para representar el envío del reporte general del Proveedor a la Directiva y el envío del reporte personalizado al Director de Programa.

**Justificación:** los mensajes representan transferencias de información entre actores que no comparten el mismo espacio operativo. Al ser el proceso de distribución de reportes fundamentalmente un proceso de comunicación entre actores, el uso de mensajes es semánticamente más preciso que usar flechas simples de flujo, y es coherente con la notación utilizada en el caso base (sistema de citas médicas).

### 3.4 Posición del estado final en el carril del Director de Programa

**Decisión:** el estado "proceso finalizado" se ubicó en el carril del Director de Programa, después de la recepción del reporte personalizado.

**Alternativas consideradas:**
- Ubicar el estado final en el carril de la Directiva, tras el último envío.
- Duplicar el estado final en ambos carriles.

**Justificación:** el proceso se considera finalizado cuando el destinatario final ha recibido su información, no cuando el emisor terminó de enviar. Esta decisión refleja una perspectiva orientada al valor entregado al usuario final, alineada con los principios de arquitectura empresarial centrada en el cliente del proceso.

---


## 4. Síntesis de decisiones

| Decisión | Área | Alternativa descartada | Criterio de elección |
|---|---|---|---|
| Excluir Proveedor del ERD | ERD | Incluirlo como entidad | Es origen externo, no actor interno del sistema |
| Atributo Tipo en Profesor | ERD | Dos entidades separadas | Economía de modelado, sin pérdida semántica |
| Tabla intermedia Reporte_Profesor | ERD | Simplificar relación N:M | Fidelidad al modelo real y trazabilidad |
| Notación Chen para modelo conceptual | ERD | Crow's Foot directo | Claridad para actores no técnicos |
| Tres carriles: Proveedor, Directiva, Director | Flujo | Dos carriles genéricos | Visibilidad real de responsabilidades |
| Compuerta ¿más programas? explícita | Flujo | Subproceso colapsado | Hacer visible la carga operativa real |
| Estado final en carril del Director | Flujo | En carril de Directiva | Orientación al valor entregado |
| Automatización en el Proveedor | Mejora | Macro para la Directiva | Eliminar el problema desde la raíz |
| Un único reporte por carrera con Tipo | Mejora | Reportes separados por tipo | Mantener unidad del documento para el Director |
| Cierre verificable automático | Mejora | Sin estado de cierre formal | Trazabilidad y control de gestión |

---

## Referencias

Chen, P. P.-S. (1976). The entity-relationship model — Toward a unified view of data. *ACM Transactions on Database Systems, 1*(1), 9–36. https://doi.org/10.1145/320434.320440

IBM. (2025). *What is an entity relationship diagram?* https://www.ibm.com/think/topics/entity-relationship-diagram

The Open Group. (2022). *TOGAF Standard, Version 10*. https://www.opengroup.org/togaf

Anthropic. (2025). *Claude* (claude-sonnet-4-6) [Large language model]. https://claude.ai

---

*Este documento hace parte de la entrega del curso AREM (Arquitectura Empresarial) — Universidad de La Sabana.*