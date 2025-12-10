> Requisitos e historias de usuario

> [Acta 1](https://github.com/UniExtremadura/proyecto-gps-25-26-ga05_frontend/wiki/Actas-de-las-Pr%C3%A1cticas#acta-1%C2%AA-sesi%C3%B3n)
> [Acta 2](https://github.com/UniExtremadura/proyecto-gps-25-26-ga05_frontend/wiki/Actas-de-las-Pr%C3%A1cticas#acta-2%C2%AA-sesi%C3%B3n)
> [Acta 3](https://github.com/UniExtremadura/proyecto-gps-25-26-ga05_frontend/wiki/Actas-de-las-Pr%C3%A1cticas#acta-3%C2%AA-sesi%C3%B3n)

## Aceptación de requisitos
Se considera un requisito apto para su desarrollo cuando:
* Está claramente definido, sin ambigüedades y con un alcance comprensible para todas las partes
* Responde a una necesidad real del usuario o del negocio, y su propósito está justificado
* Es factible técnica y funcionalmente, confirmando que puede desarrollarse con los recursos, tecnologías y tiempos disponibles.
* Tiene criterios de éxito identificables, aunque aún no se hayan convertido en criterios de aceptación formales
* Está alineado con los objetivos del proyecto y no contradice otros requisitos existentes
* Ha sido validado y aprobado por los stakeholders relevantes para avanzar a la fase de redacción de historias de usuario.

## Definición de las historias de usuario

Para la definición de las historias, usamos la plantilla típica:

**Como `rol` quiero `característica` para `acción`.**

Identificamos una larga lista de requisitos que siguen esta plantilla, para los tres roles de usuario fundamentales: "Usuario" (estándar), "Artista" y "Administrador".

**Usuario**

1. Como usuario, quiero registrarme con email o redes sociales, para acceder rápidamente a la plataforma.

2. Como usuario quiero comprar todo tipo de productos musicales para poder disfrutar de su contenido.

3. Como usuario quiero poder gestionar mis métodos de pago para tener compras seguras y rápidas.

4. Como usuario quiero poder buscar en la página para encontrar mis álbumes favoritos.

5. Como usuario quiero poder filtrar las búsquedas por género, artista o año, para encontrar música de forma más precisa.

6. Como usuario quiero guardar mis canciones, álbumes y artistas favoritos, para mantener una biblioteca de contenido.

7. Como usuario, quiero crear playlists propias, para organizar mi música a mi manera.

8. Como usuario quiero poder escuchar previews de canciones antes de comprarlas, para decidir mejor.

9. Como usuario quiero disponer de un historial o recuento de mis compras para poder gestionar mis ahorros.

10. Como usuario quiero poder modificar mi perfil para ajustarlo a mis gustos.

11. Como usuario, quiero recibir recomendaciones basadas en mis gustos, para descubrir nueva música.

12. Como usuario quiero ver noticias y novedades sobre mis artistas favoritos para mantenerme al día.

13. Como usuario, quiero compartir canciones en redes sociales, para mostrar mi música favorita a mis amigos.

14. Como usuario quiero un espacio en el que pueda comunicarme con artistas y otros usuarios para compartir ideas y opiniones.

15. Como usuario quiero poder acceder a un mes gratis de premium para probarlo sin necesidad de pagar por él.

16. Como usuario quiero poder acceder a una lista con los artistas más escuchados en mi región.

17. Como usuario quiero tener acceso a un resumen anual de mi actividad en la aplicación para poder compartirlo con mis amigos.

18. Como usuario quiero tener opciones de compra digital y física para que se adapten a mis necesidades y gustos.

**Artista**

19. Como artista, quiero crear un perfil con mi nombre, biografía y foto, para darme a conocer a los oyentes.

20. Como artista quiero publicar álbumes o singles.

21. Como artista, quiero poner precio a mis canciones o álbumes (o dejarlas gratis), para poder monetizar mi trabajo.

22. Como artista quiero poder modificar información relativa a mis canciones y álbumes subidos para añadir nuevos datos o solucionar erratas.

23. Como artista, quiero ver estadísticas de mis reproducciones y ventas, para entender mi alcance y audiencia.

24. Como artista quiero poder acceder a las valoraciones relativas a mis trabajos subidos a la web.

25. Como artista, quiero subir portadas para acompañar mis discos o sencillos.

26. Como artista quiero poder añadir artistas invitados en mis álbumes para realizar colaboraciones con ellos.

27. Como artista quiero poder borrar trabajos de la web para eliminar los que me parezcan obsoletos o que no cumplen con los requisitos de calidad.

28. Como artista quiero acceder y modificar mi información personal para actualizarla asiduamente.

29. Como artista, quiero enlazar mis redes sociales, para aumentar mi visibilidad.

30. Como artista, quiero tener un panel de control sencillo, para gestionar fácilmente mi catálogo y perfil.

31. Como artista quiero que mis seguidores tengan la oportunidad de usar mi comunidad como un foro para aumentar mi alcance como artista.

32. Como artista quiero poder crear publicidad relativa a mi trabajo para aumentar mi alcance como artista.

33. Como artista quiero poder programar la publicación de un trabajo a la web para avisar con antelación a mis seguidores.

34. Como artista quiero publicar mis eventos en directo dentro de la página para atraer al público.

**Administrador**

35. Como administrador quiero poder aprobar o rechazar contenido subido para evitar material inapropiado.

36. Como administrador quiero poder borrar un usuario o artista si este no cumple con las condiciones de comportamiento para que sea una página segura.

37. Como administrador quiero poder gestionar las suscripciones premium (activar, desactivar, renovar), para mantener controlado el servicio.

38. Como administrador quiero poder gestionar incidencias reportadas por usuarios, para mantener una comunidad segura.

39. Como administrador quiero poder moderar foros de artistas para asegurar un ambiente ideal para los usuarios.

40. Como administrador quiero visualizar el stock restante de cada producto para poder reponerlo de la manera más rápida posible.

41. Como administrador quiero poder ver cuántos usuarios premium hay para entender las tendencias de uso de la web.

42. Como administrador quiero borrar un producto de merchandising si ya no tiene demanda, para que no ocupe espacio en nuestros almacenes.

43. Como administrador quiero poder publicar noticias para mantener a los usuarios entretenidos e informados.

44. Como administrador quiero acceder a las noticias menos influyentes para poder borrarlas.

## Relaciones de las historias de usuario
Los siguientes requisitos tienen una relación entre sí:
* **Creación de listas de reproducciones relacionadas con gusto y recomendaciones(HU 6, HU 7 y HU 11).** Estos requisitos están relacionados con la creación de listas de reproducciones para el usuario.
* **Noticias publicadas por los administradores(HU 12, HU 43 y HU 44).** Estos requisitos están relacionados ya que el usuario va a querer ver las noticias y los administradores son los encargados de manejar las mismas.
* **Promover álbumes en redes sociales(HU 13,  HU 29 y HU 32).** Estos requisitos están relacionados ya que el R13 quiere compartir las canciones que él escucha y el HU 29 Y HU 32 es para promover sus canciones.
* **Filtros de música(HU 4, HU 5 y HU 6).** Estos requisitos están relacionados ya que todos están relacionados con la filtración de música, ya sea por artista género o por las que más le gustan al usuario.
* **Usuarios premium(HU 15, HU 37 y HU 41).** Estos requisitos están relacionados ya que todos tiene que ver con el tipo de usuario Premium , el usuario que quiere poder probarlos un mes y el administrador que es el encargado de revisar los usuarios Premium y hacer una estadística anual de los suscritos.
* **Colaboraciones(HU 20, HU 22 y HU 26).** Estos requisitos están relacionados con las colaboraciones ya que puedes modificar un álbum si se te ha olvidado meter a un artista invitado y puedes crear un álbum con artista invitados en sus canciones.
* **Eliminación de contenido(HU 27 y HU 35).** Estos requisitos están relacionados ya que el contenido puede ser borrado tanto por el artista que lo ha subido como por el administrador si lo ve contenido inapropiado.
* **Registro y gestión de perfiles(HU 1, HU 19, HU 28 y HU 36).** Estos requisitos están relacionados ya que un usuario puede iniciar sesión con su correo, un artista puede crear un perfil y modificarlo y el administrador puede borrar cualquiera de las cuentas si tiene contenido ofensivo o inapropiado.
* **Compras y stock(HU 2, HU 3, HU 9, HU 18, HU 21, HU 40 y HU 42).** Estos requisitos están relacionados con las compras ya sea modificaciones de productos subidos o recién creados. También el control de stock de cada producto.
* **Comunidad del artista(HU 14, HU 31, HU 38 y HU 39).** Estos requisitos están relacionados con las comunidades ya sea que un artistas puede ver los comentarios de su comunidad y publicar contenido como que un usuario pueda escribir en el foro de un artista. Además, los administradores pueden gestionar los comentarios de cada comunidad.

## Dependencias entre historias de usuario

* **HU 1 -> Casi todo el sistema (HU 2, HU 3, HU 6, HU 7, etc.):** Sin registro no hay usuarios, artistas ni personalización.
* **HU 19 -> HU 20 -> HU 21 -> HU 25 -> HU 26:** Flujo básico de la funcionalidad del artista.
* **HU 4 -> HU 5:** Si no existe la búsqueda, no se pueden aplicar filtros.
* **HU 2 -> HU 9 -> HU 3:** Flujo básico de la funcionalidad de compra.
* **HU 5 -> HU 7:** Los favoritos y las playlists se implementan de forma similar.
* **HU 14 -> HU 31 -> HU 39:** Flujo básico de la funcionalidad de foro.
* **HU 12 -> HU 43 -> HU 44:** Sistema de noticias completo.

## Diagrama de dependencias entre historias de usuario

Este diagrama muestra las dependencias funcionales entre las historias de usuario. Algunas funcionalidades requieren que otras existan previamente, como el registro antes de comprar o personalizar contenido, la búsqueda antes de aplicar filtros, o la creación de perfil de artista antes de publicar y gestionar álbumes. También se representan flujos completos, como el sistema de noticias o la comunidad de artistas, lo que facilita identificar qué historias deben implementarse primero para asegurar un desarrollo coherente y progresivo del sistema.

<img width="1383" height="252" alt="Untitled diagram-2025-12-10-101457" src="https://github.com/user-attachments/assets/8af853cd-260a-4f27-b26b-1b3f0733bc6d" />


## Planning Poker y paso de puntos de historias a horas

En este apartado se describe el procedimiento seguido por el equipo para estimar el esfuerzo de las distintas historias de usuario mediante la técnica **Planning Poker**. La dinámica se realizó en clase con todos los integrantes del grupo. Cada persona anotó en un papel su valoración de puntos de historia para evitar influir en las estimaciones del resto y favorecer una decisión independiente.

Una vez reveladas todas las estimaciones para cada historia, se discutieron aquellas que mostraban mayor dispersión hasta llegar a un consenso. Tras completar el proceso para todas las historias de usuario, el equipo acordó la siguiente equivalencia entre puntos de historia y horas aproximadas de trabajo:

* 1/2 -> **Menos de 1 hora**
* 1 -> **1 hora**
* 2 -> **Entre 2 y 3 horas**
* 3 -> **Entre 3 y 4 horas**
* 5 -> **Entre 4 y 5 horas**
* 8 -> **Entre 5 y 7 horas**
* 13 -> **Mas de 7 horas**

Esta conversión se estableció teniendo en cuenta la complejidad relativa que representan los puntos de historia, la experiencia previa del equipo y el tiempo estimado que suele requerir cada tipo de tarea en nuestro proyecto. Aunque los puntos de historia no buscan medir tiempo de forma directa, esta tabla permitió facilitar la planificación del sprint y prever la carga de trabajo de manera más realista.

Además, el equipo asumió que estas estimaciones podrían ajustarse en sprints futuros si se observaban desviaciones significativas entre las horas previstas y las horas reales invertidas, manteniendo así un proceso de mejora continua en la estimación.

## Priorización y Estimación de Requisitos. Estimación del proyecto

Para la priorizar las historias de usuario, se ha seguido la métrica _MoSCoW_:
* **Must:** Imprescindible.
* **Should:** Debería tenerlo.
* **Could:** Podría tenerlo.
* **Won't:** No lo tendrá por ahora.

Por otra parte, el proceso de estimación se ha llevado a cabo utilizando _Planning Poker_, una técnica de planificación gamificada muy usada en SCRUM. Se ha tenido en cuenta un mazo típico de _Planning Poker_: 0, 1/2, 1, 2, 3, 5, 8, 13, 20, 40, 100.

| Historia de usuario | Prioridad (MoSCoW) | Estimación (Planning Poker) | Estimación (por horas) |
|---------------------|-------------------|--------------------------|----------------------|
| **USUARIO** | | | |
| 1. Como usuario, quiero registrarme con email o redes sociales, para acceder rápidamente a la plataforma. | Must | 2 | 2-3h |
| 2. Como usuario quiero comprar todo tipo de productos musicales para poder disfrutar de su contenido. | Must | 5 | 4-5h |
| 3. Como usuario quiero poder gestionar mis métodos de pago para tener compras seguras y rápidas. | Could | 3 | 3-4h |
| 4. Como usuario quiero poder buscar en la página para encontrar mis álbumes favoritos. | Must | 2 | 2-3h |
| 5. Como usuario quiero poder filtrar las búsquedas por género, artista o año, para encontrar música de forma más precisa. | Should | 3 | 3-4h |
| 6. Como usuario quiero guardar mis canciones, álbumes y artistas favoritos, para mantener una biblioteca de contenido. | Should | 2 | 2-3h |
| 7. Como usuario, quiero crear playlists propias, para organizar mi música a mi manera. | Should | 3 | 3-4h |
| 8. Como usuario quiero poder escuchar previews de canciones antes de comprarlas, para decidir mejor. | Could | 3 | 3-4h |
| 9. Como usuario quiero disponer de un historial o recuento de mis compras para poder gestionar mis ahorros. | Should | 3 | 3-4h |
| 10. Como usuario quiero poder modificar mi perfil para ajustarlo a mis gustos. | Should | 1/2 | <1h |
| 11. Como usuario, quiero recibir recomendaciones basadas en mis gustos, para descubrir nueva música. | Could | 13 | 7h+ |
| 12. Como usuario quiero ver noticias y novedades sobre mis artistas favoritos para mantenerme al día. | Must | 3 | 3-4h |
| 13. Como usuario, quiero compartir canciones en redes sociales, para mostrar mi música favorita a mis amigos. | Could | 2 | 2-3h |
| 14. Como usuario quiero un espacio en el que pueda comunicarme con artistas y otros usuarios para compartir ideas y opiniones. | Must | 3 | 3-4h |
| 15. Como usuario quiero poder acceder a un mes gratis de premium para probarlo sin necesidad de pagar por él. | Won't | 2 | 2-3h |
| 16. Como usuario quiero poder acceder a una lista con los artistas más escuchados en mi región. | Could | 3 | 3-4h |
| 17. Como usuario quiero tener acceso a un resumen anual de mi actividad en la aplicación para poder compartirlo con mis amigos. | Could | 5 | 4-5h |
| 18. Como usuario quiero tener opciones de compra digital y física para adaptarse a mis necesidades y gustos. | Must | 1 | 1-2h |
| **ARTISTA** | | | |
| 19. Como artista, quiero crear un perfil con mi nombre, biografía y foto, para darme a conocer a los oyentes. | Must | 1 | 1-2h |
| 20. Como artista quiero publicar álbumes o singles. | Must | 5 | 4-5h |
| 21. Como artista, quiero poner precio a mis canciones o álbumes (o dejarlas gratis), para poder monetizar mi trabajo. | Must | 1/2 | <1h |
| 22. Como artista quiero poder modificar información relativa a mis canciones y álbumes subidos para añadir nuevos datos o solucionar erratas. | Could | 2 | 2-3h |
| 23. Como artista, quiero ver estadísticas de mis reproducciones y ventas, para entender mi alcance y audiencia. | Could | 5 | 4-5h |
| 24. Como artista quiero poder acceder a las valoraciones relativas a mis trabajos subidos a la web. | Won't | 8 | 5-7h |
| 25. Como artista, quiero subir portadas para acompañar mis discos o sencillos. | Must | 1/2 | <1h |
| 26. Como artista quiero poder añadir artistas invitados en mis álbumes para realizar colaboraciones con ellos. | Must | 1 | 1-2h |
| 27. Como artista quiero poder borrar trabajos de la web para eliminar los que me parezcan obsoletos o que no cumplen con mis requisitos de calidad. | Could | 1 | 1-2h |
| 28. Como artista quiero acceder y modificar mi información personal para actualizarla asiduamente. | Should | 1 | 1-2h |
| 29. Como artista, quiero enlazar mis redes sociales, para aumentar mi visibilidad. | Could | 1/2 | <1h |
| 30. Como artista, quiero tener un panel de control sencillo, para gestionar fácilmente mi catálogo y perfil. | Could | 2 | 2-3h |
| 31. Como artista quiero que mis seguidores tengan la oportunidad de usar mi comunidad como un foro para aumentar mi alcance como artista. | Must | 3 | 3-4h |
| 32. Como artista quiero poder crear publicidad relativa a mi trabajo para aumentar mi alcance como artista. | Won't | 5 | 4-5h |
| 33. Como artista quiero poder programar la publicación de un trabajo a la web para avisar con antelación a mis seguidores. | Could | 8 | 5-7h |
| 34. Como artista quiero publicar mis eventos en directo dentro de la página para atraer al público. | Could | 8 | 5-7h |
| **ADMINISTRADOR** | | | |
| 35. Como administrador quiero poder aprobar o rechazar contenido subido para evitar material inapropiado. | Should | 5 | 4-5h |
| 36. Como administrador quiero poder borrar un usuario o artista si este no cumple con las condiciones de comportamiento para que sea una página segura. | Should | 5 | 4-5h |
| 37. Como administrador quiero poder gestionar las suscripciones premium (activar, desactivar, renovar), para mantener controlado el servicio. | Could | 2 | 2-3h |
| 38. Como administrador quiero poder gestionar incidencias reportadas por usuarios, para mantener una comunidad segura. | Could | 13 | 7h+ |
| 39. Como administrador quiero poder moderar foros de artistas para asegurar un ambiente ideal para los usuarios. | Should | 3 | 3-4h |
| 40. Como administrador quiero visualizar el stock restante de cada producto para poder reponerlo de la manera más rápida posible. | Could | 2 | 2-3h |
| 41. Como administrador quiero poder ver qué cuántos usuarios premium hay para entender las tendencias de uso de la web. | Could | 1/2 | <1h |
| 42. Como administrador quiero borrar un producto de merchandising si ya no tiene demanda, para que no ocupe espacio nuestros almacenes. | Should | 2 | 2-3h |
| 43. Como administrador quiero poder publicar noticias para mantener a los usuarios entretenidos e informados. | Must | 5 | 4-5h |
| 44. Como administrador quiero acceder a las noticias menos influyentes para poder borrarlas. | Must | 2 | 2-3h |

## DOR (Definition of Ready)
Un elemento o tarea del Product Backlog se considerará “Listo para comenzar” cuando cumpla con los siguientes criterios:

### Criterios generales
* La tarea está claramente definida, con objetivos y alcance bien especificados.
* Los requisitos funcionales y no funcionales están detallados y entendidos por el equipo.
* Se han identificado todas las dependencias necesarias para su ejecución (otros módulos, recursos o aprobaciones).
* La tarea tiene estimación de esfuerzo (tiempo o puntos de historia) realizada por el equipo.
* Los criterios de aceptación están definidos, claros y medibles.
* Los recursos necesarios (herramientas, acceso a servidores, imágenes, bases de datos, APIs, etc.) están disponibles o planificados.

### Responsabilidad y trazabilidad
* El Product Owner o responsable del backlog ha revisado y validado la información de la tarea.
* Todos los miembros del equipo que ejecutarán la tarea entienden lo que se espera y no existen dudas sobre cómo abordarla.

### Criterios de aceptación
La tarea no se considera lista para trabajar si:
* Los objetivos o requisitos son confusos o incompletos.
* Faltan recursos clave para su desarrollo.
* Los criterios de aceptación no están claros o son ambiguos.

## DOD (Definition of Done)
Un elemento o tarea del Product Backlog se considerará “Hecho” cuando cumpla con los siguientes criterios:
### Criterios generales
* La tarea cumple con el objetivo funcional para el que fue creada.
* Se ha realizado la documentación completa y actualizada, incluyendo detalles técnicos, pasos seguidos y resultados obtenidos.
* Se han efectuado todas las pruebas necesarias (funcionales, de rendimiento y usabilidad), garantizando la ausencia de errores y la eficiencia en el uso de recursos.
* El código o producto entregable ha sido revisado y validado por los miembros del equipo o el responsable asignado.

### Responsabilidad y trazabilidad
* El miembro responsable de la tarea debe quedar claramente identificado.
* Este deberá aportar una explicación detallada del enfoque utilizado, la solución implementada y los beneficios o impactos de dicha implementación.

### Criterios de aceptación
La tarea será considerada no completada si:
* La solución no es aprobada por el equipo de desarrollo o por el cliente/product owner.
* Los requisitos funcionales o de calidad no se cumplen plenamente.
* Existen observaciones pendientes o desacuerdos respecto a la implementación.