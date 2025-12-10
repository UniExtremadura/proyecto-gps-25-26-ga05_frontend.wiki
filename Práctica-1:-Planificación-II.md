> Proceso de desarrollo y esfuerzo del equipo

> [Acta 1](https://github.com/UniExtremadura/proyecto-gps-25-26-ga05_frontend/wiki/Actas-de-las-Pr%C3%A1cticas#acta-1%C2%AA-sesi%C3%B3n)
> [Acta 2](https://github.com/UniExtremadura/proyecto-gps-25-26-ga05_frontend/wiki/Actas-de-las-Pr%C3%A1cticas#acta-2%C2%AA-sesi%C3%B3n)
> [Acta 3](https://github.com/UniExtremadura/proyecto-gps-25-26-ga05_frontend/wiki/Actas-de-las-Pr%C3%A1cticas#acta-3%C2%AA-sesi%C3%B3n)

## Identificación del modelo de proceso de desarrollo a seguir

Para desarrollar nuestro trabajo emplearemos la metodología Scrum, adaptada a nuestro contexto y a los acuerdos iniciales del equipo.

**Sprints**

* La duración de cada sprint será de 1 semana, comenzando los miércoles en la sesión de laboratorio de GPS.
* Se planifican teniendo en cuenta que cada miembro tiene una cantidad de tiempo consistente cada semana para trabajar y comunicarse con el equipo.

**Ceremonias**

* _Daily Standups:_ Reuniones cortas de 15 minutos (acordamos los lunes y los viernes), para contar qué se ha hecho, qué problemas han surgido y qué toca hacer a continuación.
* _Sprint Planning:_ Al inicio de cada sprint, se planificarán las tareas a realizar, asignando responsabilidades a cada rol. Las decisiones se tomarán en conjunto, aunque se le dará mayor peso a la visión del integrante cuyo rol corresponda con la tarea pertinente.
* _Sprint Review y Sprint Retrospective:_ Al final de cada sprint, se presentarán los avances al Product Owner y al resto del equipo, incluyendo comentarios y observaciones que puedan surgir durante las sesiones de laboratorio. Esto permitirá medir el progreso y validar que se cumplen los objetivos de cada sprint. También contaremos con feedback por parte de los profesores, lo que nos dará una visión más realista de nuestro avance.
* _Sprint Grooming:_ durante el desarrollo de esta actividad, cuya aproximación será de 30 minutos de duración, se realizará un análisis a largo plazo de las tareas que se escogerán del Product Backlog para los futuros Sprints. Se procederá a la creación o refinación de elementos del Product Backlog que serán estimados y clasificados por priorización. Esta planificación permitirá preparar el terreno y asegurar que el Sprint Planning sea más eficiente y productivo, reducir riesgos y mantener la calidad del producto.

**Justificación de la metodología:**

* Scrum nos permite trabajar de manera flexible y adaptarnos a la carga irregular de tareas.
* Gracias a nuestros acuerdos de comunicación, organización y colaboración, las reuniones y sprints funcionan mejor y todos sabremos qué hacer en cada momento.

## Definición del proceso de desarrollo

Nuestro proceso de desarrollo seguirá un flujo semana a semana, aprovechando los roles y acuerdos iniciales del equipo:

* **Planificación del sprint** A excepción de estas primeras semanas de planificación general del proyecto, se seguirá el siguiente proceso:
  * Cada miércoles, revisamos el backlog y decidimos si vamos a seguir la planificación de historias de usuario establecida.
  * Asignamos las tareas según los roles y la disponibilidad de cada miembro. 

* **Desarrollo y seguimiento**
  * Cada miembro trabaja en sus tareas asignadas.
  * Los lunes y viernes hacemos reuniones cortas de seguimiento (daily), contamos avances y problemas, y damos feedback.
  * Si alguien no puede cumplir su tarea, se redistribuye el trabajo entre el equipo según lo acordado.

* **Integración y control**
  * De manera ideal, el _DevOps_ se encarga de que todo lo desarrollado se integre y funcione correctamente. aunque cualquier miembro se podrá encargar de ello si así es necesario.
  * Se aplican revisiones de calidad y pruebas básicas para asegurar que el producto sigue siendo funcional y seguro.

* **Revisión y cierre del sprint**
  * Al final de la semana, se revisa todo lo hecho, se pone en común una vez más y se anotan mejoras.
  * Se recoge feedback y se decide qué se ajusta para el siguiente sprint.

* **Retrospectiva**
  * Se analizan problemas, errores o retrasos.
  * Se aplican mejoras en la organización, comunicación o reparto de tareas según los acuerdos iniciales del equipo.

## Diagrama semanal del proceso de desarrollo

El siguiente diagrama representa la secuencialidad de nuestro proceso de desarrollo semanal. Se muestra el flujo completo de actividades definido en nuestro marco Scrum adaptado, desde la revisión del backlog al inicio de cada semana hasta el cierre del sprint, incluyendo reuniones clave, integración, pruebas y mejora continua. El diagrama refleja de forma visual cómo se repiten estas actividades de manera cíclica en cada sprint y cómo se conectan entre sí para asegurar un desarrollo organizado y eficaz.

flowchart TD

A[Inicio de la semana<br>(Miércoles)] --> B[Revisión del Product Backlog<br>y selección de historias]
B --> C[Sprint Planning<br>Asignación de tareas según roles y disponibilidad]

C --> D[Desarrollo de tareas<br>(Trabajo individual)]
D --> E[Daily Meetings<br>(Lunes y Viernes)]
E --> F[Seguimiento y redistribución<br>si hay bloqueos]

F --> G[Integración continua<br>DevOps o miembro disponible]
G --> H[Pruebas y control de calidad]

H --> I[Sprint Review<br>Presentación de avances]
I --> J[Sprint Retrospective<br>Identificación de mejoras]

J --> K[Refinamiento del Backlog<br>(Sprint Grooming)]
K --> A

## Cálculo del esfuerzo del equipo
Esta tabla contiene las horas-esfuerzo disponibles diarias. El cálculo es realizado restando la media diaria de las horas usadas en otros proyectos, para tiempo personal y en actividades relativas a la metodología SCRUM.

| **Integrantes** | **Horas por día** | **Otros Proyectos** | **Tiempo Personal** | **Actividades SCRUM** | **Horas-Esfuerzo Disponible** |
|----------------|---------|-------|-------|-------|-------|
| Lucas | _13_ | _7,5_ | _2_ | _1,5_ | _2_ |
| Gabriel | _13_ | _7,5_ | _2_ | _1,5_ | _2_ |
| David | _13_ | _8_ | _2_ | _1,5_ | _1,5_ |
| Pablo | _13_ | _8_ | _2_ | _1,5_ | _1,5_ |
| Adrián | _13_ | _7,5_ | _2,5_ | _1,5_ | _1,5_ |