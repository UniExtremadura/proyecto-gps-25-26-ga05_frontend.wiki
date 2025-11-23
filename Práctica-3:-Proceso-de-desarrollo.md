> [Acta 6](https://github.com/UniExtremadura/proyecto-gps-25-26-ga05_frontend/wiki/Actas-de-las-Pr%C3%A1cticas#acta-6%C2%AA-sesi%C3%B3n)
> [Acta 7](https://github.com/UniExtremadura/proyecto-gps-25-26-ga05_frontend/wiki/Actas-de-las-Pr%C3%A1cticas#acta-7%C2%AA-sesi%C3%B3n)
> [Acta 8](https://github.com/UniExtremadura/proyecto-gps-25-26-ga05_frontend/wiki/Actas-de-las-Pr%C3%A1cticas#acta-8%C2%AA-sesi%C3%B3n)
> [Acta 9](https://github.com/UniExtremadura/proyecto-gps-25-26-ga05_frontend/wiki/Actas-de-las-Pr%C3%A1cticas#acta-9%C2%AA-sesi%C3%B3n)

## Proceso de trabajo seguido
Para el desarrollo de esta práctica, se ha trabajado sobre cuatro repositorios alojados en el grupo GitHub de la asignatura, correspondientes a los tres microservicios esquematizados, añadiendo el frontend:
* [UniExtremadura/proyecto-gps-25-26-ga05_frontend](https://github.com/UniExtremadura/proyecto-gps-25-26-ga05_frontend)
* [UniExtremadura/proyecto-gps-25-26-ga05_contenido](https://github.com/UniExtremadura/proyecto-gps-25-26-ga05_contenido)
* [UniExtremadura/proyecto-gps-25-26-ga05_usuarios](https://github.com/UniExtremadura/proyecto-gps-25-26-ga05_usuarios)
* [UniExtremadura/proyecto-gps-25-26-ga05_estadisticas](https://github.com/UniExtremadura/proyecto-gps-25-26-ga05_estadisticas)

Sobre estos, se ha trabajado procurando seguir una metodología idéntica a la planteada por los profesores de la asignatura.

En cada uno de los repositorios, se creó una rama **develop** que sirvió para ir integrando todas las historias de usuario, siguiendo el modelo GitFlow simplificado. A partir de ella, el Scrum Master fue creando **ramas específicas para cada historia de usuario** (p.ej: GA05-30-Publicar-Albumes).

Cuando uno de los integrantes comenzaba a desarrollar un nueva funcionalidad, se situaba en la rama correspondiente a la historia de usuario, marcaba la tarea en Jira como “En curso”, y realizaba los commits haciendo referencia a las claves de la subtareas (marcándose como “Finalizadas” en Jira). A estos efectos, se procuró **realizar un único commit por subtarea**.

Después de completar el trabajo de una historia de usuario en su rama, se procedió a integrar los cambios con la rama develop mediante el siguiente **proceso**:
1. Actualización de la rama del requisito con **develop**.
2. Merge de la rama del requisito a **develop**.

En las siguientes imágenes se puede observar el buen funcionamiento de los commit en el flujo de trabajo (se realizan pocos commit, y se utiliza el merge no fast-forward):

<p>Commits del microservicio de contenido</p>
<img width="376" height="466" alt="image4" src="https://github.com/user-attachments/assets/41ba5c27-10b8-4cb1-a439-c0c72f646348" />

<p>Commits del frontend</p>
<img width="358" height="436" alt="image7" src="https://github.com/user-attachments/assets/f6d4ad8e-c34d-41c0-b832-666c1ae5ae2a" />

Finalmente se ha realizado un merge a la rama **main** para denotar la versión estable relativa a la entrega de GPS (se realizará otro merge después de la entrega de ASEE)

## Decisiones tomadas durante el desarrollo
Durante el desarrollo de la aplicación, se identificó que algunas historias de usuario presentaban funcionalidades duplicadas, o cuyo contenido ya estaba recogido por otra. En estos casos, se optó por marcarlas como finalizadas, puesto que sus requisitos ya se habían implementado dentro de otras historias. Los casos específicos fueron los siguientes:
   * **“Comunidad artistas (vista artista)” y “Comunidad artistas (vista usuario)”**: Tras pensar mejor en las funcionalidades que el grupo de trabajo quería incluir en las comunidades de artistas, se consideró que la única diferencia entre las vistas de artista y usuario consistía en que el artista tiene la capacidad de eliminar publicaciones en su comunidad, mientras que el usuario normal no. Dicho comportamiento ya estaba implementado en la historia de “Comunidad artista (vista artista”, por lo la otra vista se dio por completada.
   * **“Comunidad artistas (vista artista)” y “Moderar foros”**: El artista, como responsable de su comunidad, ya disponía de la capacidad de eliminar publicaciones inapropiadas (bajo su propio juicio): de esta forma, la historia de “Moderar Foros” se consideró como implementada.
   * **“Publicar álbumes”, “Subir portadas”, “Previews de canciones”, y “Filtrar búsquedas y explorar”**: Estas historias están estrechamente relacionadas. Como la publicación de álbumes (y sus canciones asociadas) representa un caso de uso fundamental para la página, se comenzó a desarrollar primero. Al diseñar la vista y los endpoints, se tuvo en cuenta que cada álbum debía tener una portada que almacenar en la base de datos, a la vez que las canciones debían disponer de los archivos de audio correspondientes. Con esta vista funcionando, se pasó a implementar la exploración de álbumes, y dentro de la vista concreta de cada álbum se podría reproducir cada canción. Teniendo en cuenta estos aspectos, es fácil entender por qué existen commits en “Publicar álbumes” y en “Filtrar búsquedas y explorar”, pero en “Subir portadas” y en “Previews de canciones” no: el desarrollo de estas últimas tuvo lugar dentro de las dos primeras.

## Problemas en el grupo
Durante el transcurso del proyecto, se llevó a cabo una revisión interna del reparto de tareas y del grado de participación de cada integrante del equipo. Tras varias reuniones y comunicaciones internas, se decidió de forma consensuada que **uno de los miembros dejará de formar parte del grupo**, debido a una participación insuficiente y al incumplimiento reiterado de las responsabilidades acordadas. Esta decisión se tomó con el objetivo de garantizar el correcto desarrollo del proyecto y mantener una carga de trabajo equilibrada entre los integrantes restantes.

A consecuencia de pasar de cinco miembros a cuatro, se decidió descartar 3 historias de usuario de los distintos sprints para cuadrar las horas disponibles de cada integrante del grupo. No fue posible descartar las tareas asignadas a este integrante, puesto que se trataban de funcionalidades fundamentales (relacionadas con el frontend). En su lugar, se descartaron las siguientes historias:
   *  **Artistas invitados**. Se decidió quitar esta historia, ya que se complicaba la implementación del _backend_ por cómo estaba ya organizado el proyecto. El enfoque inicial permitía integrar esta función de manera cómoda, pero a consecuencia de las futuras modificaciones que se han ido realizando, no ha sido posible hallar una solución rápida y eficiente para completar esta tarea.
   *  **Lista de reproducción**. También se decidió eliminar esta historia por falta de tiempo, ya que se tuvieron que realizar las tareas del compañero expulsado porque eran imprescindibles en el proyecto.
   *  **Aprobar contenido**. Se decidió descartar esta historia ya que habría que usar APIs externas para ello, lo que conlleva más tiempo de desarrollo. 

## Otras dificultades
 La planificación temporal del proyecto se ha considerado ajustada, ya que la dedicación de horas por parte de cada integrante se ha visto limitada por compromisos y actividades externas a la asignatura de GPS.

Además, se han detectado incongruencias en la definición inicial de las historias de usuario, derivadas de la falta de conocimiento detallado por parte de los integrantes del grupo, lo que impidió anticipar ciertos detalles. Estas deficiencias se han corregido de manera improvisada y durante periodos muy breves, debido a la corta duración de los sprints, lo que ha ralentizado el desarrollo de la aplicación web.

También han surgido obstáculos derivados de las restricciones de bloqueo entre las historias de usuario. Aunque desde el principio se intentó respetar la asignación de tareas, en varias ocasiones algunos miembros del equipo se vieron bloqueados a la espera de que otro integrante finalizara una tarea previa requerida. Esto complicó la coordinación general y la aplicación de buenas prácticas de desarrollo.

Por otra parte, se hizo hincapié en la correcta vinculación de cada historia de usuario con su rama correspondiente, reduciendo así los conflictos. Para mantener una rama develop totalmente funcional y sin ningún tipo de error que perjudique a funcionalidades ya correctamente implementadas, se usó la rama hotfix.

## Informes y métricas
La mejor forma de medir la eficiencia y llevar un control del trabajo realizado en el desarrollo de un producto software es la medición y el análisis de métricas clave. El objetivo de este contenido es evaluar de manera visual el proceso de desarrollo y la calidad de gestión.

Se presentan a continuación las que hemos considerado las más importantes dentro de las ofrecidas por Jira:
   * **Resumen de estado:** presenta el total de las actividades y el estado asignado a cada una, permitiendo ver el avance del proyecto con un vistazo. Como se mencionó anteriormente, las actividades pueden estar: completadas (done); por hacer (to do); en curso (in progress); eliminadas (eliminada). 
<img width="553" height="306" alt="image2" src="https://github.com/user-attachments/assets/3ec1425d-ea69-4ecf-9229-b66c6b1f80fa" />

   * **Progreso en las épicas:** es ideal para nuestra situación, donde desde el principio hemos orientado a épicas el desarrollo. Muestra el avance clasificando las tareas por épica, simple y directa.
<img width="719" height="408" alt="image5" src="https://github.com/user-attachments/assets/ddbbc3bd-3c72-44e6-b9ea-13b59bc73e00" />

   * **Informe de trabajo completado:** una vez más tenemos un título descriptivo, es una métrica útil para visualizar cómo ha avanzado gradualmente el desarrollo, aunque por motivos que desconocemos no muestra de manera fiel la evolución real. De manera alternativa se podría representar el opuesto (Trabajo restante). Ambas variantes presentan una directriz que muestra una estimación de la evolución del trabajo realizado para alcanzar los objetivos del sprint.
* Primer sprint:
<img width="1683" height="579" alt="image6" src="https://github.com/user-attachments/assets/cc1c3109-eec5-4219-b608-67f2f0b5f81a" />

* Segundo sprint:
<img width="1696" height="687" alt="image1" src="https://github.com/user-attachments/assets/8c540456-5752-4b2f-b58c-f2f2f3e8df18" />

* Tercer sprint:
<img width="1690" height="676" alt="image8" src="https://github.com/user-attachments/assets/9af6136a-74f5-463c-aa53-c24226c4134b" />


   * **Diagrama de flujo acumulado:** muestra los cambios en el estado de las actividades respecto al tiempo. Un aumento rápido en "Listo" y una banda estrecha de "En curso" demuestra un flujo de trabajo eficiente (pocas tareas abiertas al mismo tiempo).
<img width="1722" height="493" alt="image3" src="https://github.com/user-attachments/assets/2e225f78-ea0e-40be-9e33-74e92ae27c4d" />

