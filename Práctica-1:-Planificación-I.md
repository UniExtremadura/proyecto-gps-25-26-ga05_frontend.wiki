> Definiciones iniciales

> [Acta 1](https://github.com/UniExtremadura/proyecto-gps-25-26-ga05_frontend/wiki/Actas-de-las-Pr%C3%A1cticas#acta-1%C2%AA-sesi%C3%B3n)
> [Acta 2](https://github.com/UniExtremadura/proyecto-gps-25-26-ga05_frontend/wiki/Actas-de-las-Pr%C3%A1cticas#acta-2%C2%AA-sesi%C3%B3n)
> [Acta 3](https://github.com/UniExtremadura/proyecto-gps-25-26-ga05_frontend/wiki/Actas-de-las-Pr%C3%A1cticas#acta-3%C2%AA-sesi%C3%B3n)

## Definición de la empresa de desarrollo de software

Somos el equipo de desarrollo de Undersounds, una pequeña _startup_ fundada por un equipo de cinco ingenieros informáticos apasionados por el desarrollo web y la cultura musical. Queremos crear una plataforma de música online inspirada en webs como Bandcamp, con un enfoque en la creación de comunidades de usuarios y la visibilización de artistas _indies_.

Nuestra propuesta se basa en un par de ideas fundamentales:
* Buscamos darle al **artista** la mayor cantidad de control y transparencia posible. Ellos serán los que decidan cómo, cuándo y a qué precio distribuir su trabajo, y además verán cómo obtendrán un porcentaje por venta mucho más alto al de otras plataformas.
* Ofreceremos a los **oyentes** una experiencia de interesante y fresca, con una alta calidad de sonido y una interfaz adaptada a las necesidades de cada usuario.

## Definición del equipo de trabajo

Nuestro equipo tomará los **5 roles típicos** de un proyecto desarrollado con metodología SCRUM: _Product Owner_, _Tech Leader_, _Developer_, _DevOps_ y _SCRUM Master_.

* **Product Owner:** Define la visión del producto,, prioriza el trabajo y maximiza el valor de cada entrega de las prácticas.
* **Tech Lead:** Define la arquitectura, toma decisiones técnicas y garantiza la calidad del código.
* **Developer:** Implementa funcionalidades, escribe código y realiza pruebas (aunnque estas tareas también las llevarán a cabo los demás roles).
* **DevOps:** Trabaja con la infraestructura, automatiza despliegues y asegura la calidad del software mediante pruebas.
* **SCRUM Master:** Facilita y gestiona el proceso SCRUM, elimina impedimentos y promueve la mejora continua en cada sprint.

**Nota:** _Dado que estamos en un entorno académico y no en un proyecto profesional real, el reparto de tareas puede ser flexible. Esto significa que, en caso de que haya demasiada o poca carga de trabajo, indisponibilidad o imposibilidad de la realización de tareas por alguno de los miembros relativos al grupo, o cualquier otro motivo, algunas tareas podrían ser asumidas por un rol distinto que las realizaría en un entorno profesional. Esto nos permite mantener la dinámica de trabajo y cumplir con los objetivos del proyecto dentro de los plazos establecidos._

| **Integrante** | **Rol** |
|----------------|---------|
| Lucas Méndez Fernández | _Product Owner_ |
| Adrián Benítez Merino | _Tech Leader_ |
| Pablo Fernández Rollán | _Developer_ |
| Antonio Gabriel Cabello González | _DevOps_ |
| David Blanco Miranda | _SCRUM Master_ |

## Definición de la idea o producto a desarrollar

El objetivo principal de la web será que cualquier usuario pueda adquirir, escuchar o publicar música y otros proyectos o productos relacionados (como merchandising), ver noticias relcionadas o a cualquier artista que sea de su interés y descubrir trabajos y obras que no conocía anteriormente. A estos efectos, la idea es desarrollar una plataforma similar a la ya existente **[Bandcamp](https://bandcamp.com/)**.

Habrá distintos roles dentro de la web: **usuario normal o premium**, distinguiéndose en que el segundo tendrá acceso a varias funcionalidades adicionales a cambio de una mensualidad; **artista**, que podrá compartir sus proyectos musicales y productos varios; y **administrador**, que controlará determinadas funcionalidades y espacios de la web para comprobar el buen funcionamiento de la misma y el cumplimiento de la normativa.

Como el desarrollo de esta aplicación se llevará a cabo conjuntamente con la asignatura de ASEE, la propuesta implica la implementación de una arquitectura de tres microservicios: _usuarios_, _contenido_ y _estadísticas_. Esto hará que el producto final sea fácilmente escalable en entornos empresariales y, por tanto, con un rendimiento excelente en situaciones de alta carga de usuarios.