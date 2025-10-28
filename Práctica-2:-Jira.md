> Enlace al proyecto de Jira: [https://ga05-gps25.atlassian.net/jira/software/projects/GA05/summary?atlOrigin=eyJpIjoiNjIwNmZiNjhjYjBhNDNiZTk5N2I0NmIwMWE3NTVhMmYiLCJwIjoiaiJ9](https://ga05-gps25.atlassian.net/jira/software/projects/GA05/summary?atlOrigin=eyJpIjoiNjIwNmZiNjhjYjBhNDNiZTk5N2I0NmIwMWE3NTVhMmYiLCJwIjoiaiJ9)

> [Acta 4](https://github.com/UniExtremadura/proyecto-gps-25-26-ga05_frontend/wiki/Actas-de-las-Pr%C3%A1cticas#acta-4%C2%AA-sesi%C3%B3n)
> [Acta 5](https://github.com/UniExtremadura/proyecto-gps-25-26-ga05_frontend/wiki/Actas-de-las-Pr%C3%A1cticas#acta-5%C2%AA-sesi%C3%B3n)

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
El siguiente gráfico muestra el estado inicial de todas las tareas recopiladas hasta el momento. Al tratarse del inicio del proyecto, todas las actividades se encuentran en el estado **"Por hacer"**, estando a la espera de ser valoradas para poner su desarrollo en curso.

_Nota: A pesar de que el diagrama muestre que en algún momento hubo tareas terminadas, se trata de un error derivado de la incorrecta asignación inicial de fechas._

<img width="960" height="625" alt="image" src="https://github.com/user-attachments/assets/ad1daaa0-b09c-4c9d-bbae-e74911f1d3f5" />

## Otros informes

* **Gráfica de trabajo hecho:** Sirve para medir el estado del sprint con respecto de la tasa de evolución ideal, que no es más que una función lineal ascendente. Como no se ha completado nada de trabajo todavía, este esquema no tiene mayor utilidad.
<img width="912" height="550" alt="image" src="https://github.com/user-attachments/assets/46554410-e075-4db9-9930-1ff973d2208a" />

* **Diagrama de trabajo pendiente de sprint:** Se trata del gráfico inverso al anterior. Muestra el trabajo total restante para el sprint actual con respecto de la tasa de evolución ideal, que en este caso es una función lineal descendente. Al igual que el anterior, como no se ha completado trabajo, en este punto es inútil.
<img width="912" height="550" alt="image" src="https://github.com/user-attachments/assets/501be7ef-005d-4b22-aa92-6a0922e137ea" />


* **Información de velocidad:** Este esquema sirve para predecir la cantidad de trabajo que el equipo es capaz de asumir en futuros sprints, pero como no se ha completado ninguno, ahora mismo es inaccesible.
* **Informe de duración de ciclo:** Calcula el tiempo medio que el equipo tarda en completar una tarea, usando los datos de las últimas 12 semanas. Por ahora estos datos no existen, y además Jira no se encuentra todavía conectado con _GitHub_.
* **Informe de frecuencia de implementación:** Muestra con qué regularidad y volumen su equipo despliega código, permitiendo identificar la calidad de los despliegues. Al igual que el anterior informe, ni siquiera carga porque los datos no existen y no Jira no está vinculado a los repositorios.

## Configuración del entorno

Se han creado los siguientes cuatro repositorios de _GitHub_:
- `proyecto-gps-25-26-ga05_frontend`
- `proyecto-gps-25-26-ga05_contenido`
- `proyecto-gps-25-26-ga05_usuarios`
- `proyecto-gps-25-26-ga05_estadisticas`

Cada uno de ellos tiene configuradas las siguiente ramas:
- `main`: Código estable y listo para producción. Se ha configurado como **rama protegida**.
- `develop`: Código en desarrollo para subir al `main` en la próxima _release_. Se ha configurado como **rama protegida**.
- `hotfix`: Correcciones de errores.

Además, conforme se vayan implementando las historias de usuario, se irán creando ramas `feature` para cada una de ellas.

## Conclusiones

Esta práctica ha servido al equipo como una extensión utilitaria de la primera, ya que ha servido para aplicar y extender la planificación a las herramientas reales con las que estarán trabajando durante la gestión de su proyecto software. Los desarrolladores cuentan ahora con todo a su disposición para comenzar con el código, y sólo con el tiempo será posible determinar si todo este trabajo de planificación se acerca a la realidad, o si por el contrario habrá que apoyarse en las tareas de gestión SCRUM, dedicadas a corregir desvíos y cuestiones problemáticas.