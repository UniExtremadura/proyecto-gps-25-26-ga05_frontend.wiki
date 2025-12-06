> Autor: **David Blanco Miranda**

> Microservicio de **Usuarios**

> Repositorio de **Github**: **[https://github.com/DavidBlanco04/proyecto-gps-25-26-ga05_usuarios_Sonar.git](https://github.com/DavidBlanco04/proyecto-gps-25-26-ga05_usuarios_Sonar.git)**

<img width="300" height="70" alt="imagen" src="https://github.com/user-attachments/assets/39b94adc-9371-4e33-b94a-9ad87b520331" />

***

Para el desarrollo de esta práctica, cada uno de los integrantes del grupo ha ido asumiendo un componente del proyecto sobre el que trabajar: sobre éste, se ha trabajado con _SonarQube Cloud_ para mejorar la calidad software, realizando cambios sobre el código.

Concretamente, el alumno David Blanco Miranda (_Scrum Master_ del grupo de trabajo) se ha encargado de solucionar algunos de los aspectos problemáticos del Microservicio de Usuarios, realizando un fork del _[repositorio original](https://github.com/UniExtremadura/proyecto-gps-25-26-ga05_usuarios.git)_. 

## Problemas encontrados
Al crear el repositorio, se cometió un error al no incluir el token de autenticación necesario para vincular correctamente GitHub con SonarQube.
Como resultado, los primeros commits no fueron procesados por SonarQube, motivo por el cual no aparecen reflejados en los primeros análisis y no son detectados por la herramienta.

El primer análisis mostraba 42 incidencias,

mientras que los análisis posteriores solo detectaban 11.

Tras revisar la configuración con la ayuda del profesor, se identificó la causa del problema:
el proyecto en SonarQube se había creado en Windows en lugar de Linux, provocando inconsistencias en la detección de errores.

Después de recrear el proyecto en entorno Linux, las 42 incidencias volvieron a aparecer, coincidiendo con el análisis original.

Los primeros commits de la rama hija corresponden principalmente a tareas de configuración, ajuste del entorno y corrección de los errores detectados durante este proceso. Una vez establecida la configuración adecuada, el análisis de SonarQube comenzó a funcionar de forma consistente.

## Errores solucionados
## Resultados obtenidos
## Incidencias resueltas