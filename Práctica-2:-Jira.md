## Introducción
Para la planificación del primer sprint se ha tratado de recoger aquellas tareas con mayor prioridad y que son imprescindibles para el desarrollo de la aplicación. A estos efectos, se ha intentado incluir tareas que, según la priorización por _MoSCoW_, están catalogadas como **"Must"** y **"Should"**. Además, se han tenido en cuenta las **dependencias** entre requisitos, y se ha esquematizado que la implementación debe comenzar por los componentes del núcleo de la aplicación, que no dependen de otros o cuyas dependencias están recogidas dentro del desarrollo del mismo Sprint 1.

La planificación acordada por el equipo propone un **desarrollo paralelo de _backend_ y _frontend_**, de forma que se implementen, prueben y desplieguen funcionalidades de la lógica interna, a la vez que las vistas para el usuario. Se ha decidido de manera conjunta que la distribución de tareas sea igualitaria entre los miembros del equipo de trabajo, atendiendo a su disponibilidad, su rol dentro de la organización y evitando a toda costa no sobrecargar a los miembros.

## Trabajo en _Jira_
Antes de pasar a introducir las historias de usuario y tareas en _Jira_, ha sido necesario trabajar bastante sobre la primera práctica de la asignatura: como la especificación de _ProjectLibre_ no estaba correctamente ajustada, el trabajo sobre _Jira_ se vio atrasado. Sin embargo, una vez las historias y tareas quedaron listas en los tres _ProjectLibre_, se procedió a su configuración en _Jira_ teniendo en cuenta diversos aspectos:
* Se especificaron en primer lugar las épicas, encargadas de agrupar las historias de usuario, y los sprints SCRUM.
* Todas las historias de usuario se añadieron al _backlog_.
* Las historias correspondientes al primer sprint se introdujeron con fechas concretas, y se especificaron los criterios de aceptación de cada una mediante las subtareas a realizar por cada integrante del equipo.
* Se asignaron etiquetas a todos los elementos del backlog.
* Se trasladaron las dependencias entre historias definidas en el _ProjectLibre_ a _Jira_ mediante dependencias que imponen bloqueos.

## Asignación de tareas

La asignación de tareas para cada uno de los integrantes se puede resumir de la siguiente forma:
- **Gabriel** reúne tareas relacionadas con la creación de endpoints sobre los microservicios de _Contenido_ y _Usuario_, asi como de añadir la lógica de procesamiento para los distintos tipos de compra (digital/física).
- **Lucas** tiene un conjunto de actividades relacionadas con el _frontend_, entre ellas crear las interfaces para el registro de usuarios, para el espacio de compras, para la personalización del perfil de artista y el formulario de publicación de álbumes. Se ha decidido que Lucas tenga estas tareas que no están implicadas directamente en el desarrollo _backend_ debido a que él no cursa la asignatura de _Arquitecturas Software para Entornos Empresariales_.
- **David** agrupa tareas centradas en la preparación de las bases de datos para los servicios de Contenido y Usuario, asi cómo de llevar a cabo la construcción de diversos endpoints.
- **Adrián** se centrará en implementar un método de procesamiento y validación para los álbumes que los artistas introduzcan, permitiendo de esta forma que las obras se almacenen en la base de datos correspondiente. También implementará la lógica detrás de los artistas colaboradores.
- **Pablo** deberá implementar una lógica de búsqueda que facilite la navegación y obtención del contenido deseado por el usuario. Además, buscará una solución para almacenar las portadas de los álbumes que introduzcan los artistas para sus obras y modificará las vistas para permitir artistas colaboradores.

Se ha omitido el comienzo de tareas relacionadas con el microservicio de _Estadísticas_ puesto que no se consideran primordiales, y aunque son necesarias, su desarrollo se beneficiará de tener primero una buena base de trabajo ya hecha. El equipo se ha enfocado en garantizar el correcto funcionamiento de las operaciones centrales del negocio, asegurando que consuman los recursos de manera eficiente.

## Diagrama de flujo acumulado
El siguiente gráfico muestra el estado inicial de todas las tareas recopiladas hasta el momento. Al tratarse del inicio del proyecto, todas las actividades se encuentran en el estado **"Por hacer"**, estando a la espera de ser valoradas para poner su desarrollo en curso (a pesar de que el diagrama muestre que en algún momento hubo tareas terminadas, se trata de un error derivado de la incorrecta asignación inicial de fechas).

<img width="925" height="625" alt="diagrama_de_flujo_acumulativo" src="https://github.com/user-attachments/assets/e7417122-bb59-4377-a033-b67d6f5b0fd9" />

## Otros informes

* **Gráfica de trabajo hecho:** Sirve para medir el estado del sprint con respecto de la tasa de evolución ideal, que no es más que una función lineal ascendente. Como no se ha completado nada de trabajo todavía, este esquema no tiene mayor utilidad.
* **Diagrama de trabajo pendiente de sprint:** Se trata del gráfico inverso al anterior. Muestra el trabajo total restante para el sprint actual con respecto de la tasa de evolución ideal, que en este caso es una función lineal descendente. Al igual que el anterior, como no se ha completado trabajo, en este punto es inútil.
* **Información de velocidad:** Este esquema sirve para predecir la cantidad de trabajo que el equipo es capaz de asumir en futuros sprints, pero como no se ha completado ninguno, ahora mismo es inaccesible.
* **Informe de duración de ciclo:** 
* **Informe de frecuencia de implementación:** 