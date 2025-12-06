> Autor: **David Blanco Miranda**

> Microservicio de **Usuarios**

> Repositorio de **Github**: **[https://github.com/DavidBlanco04/proyecto-gps-25-26-ga05_usuarios_Sonar.git](https://github.com/DavidBlanco04/proyecto-gps-25-26-ga05_usuarios_Sonar.git)**

<img width="300" height="70" alt="imagen" src="https://github.com/user-attachments/assets/39b94adc-9371-4e33-b94a-9ad87b520331" />

***

Para el desarrollo de esta práctica, cada uno de los integrantes del grupo ha ido asumiendo un componente del proyecto sobre el que trabajar: sobre éste, se ha trabajado con _SonarQube Cloud_ para mejorar la calidad software, realizando cambios sobre el código.

Concretamente, el alumno David Blanco Miranda (_Scrum Master_ del grupo de trabajo) se ha encargado de solucionar algunos de los aspectos problemáticos del Microservicio de Usuarios, realizando un fork del _[repositorio original](https://github.com/UniExtremadura/proyecto-gps-25-26-ga05_usuarios.git)_. 

## Problemas encontrados
Durante la creación del repositorio se cometió un error al **no incluir el token de autenticación** necesario para que GitHub y SonarQube trabajaran correctamente. Como consecuencia, los primeros _commits_ no fueron procesados por SonarQube y no aparecían reflejados en los análisis de calidad.
Este es el motivo por el que en el historial inicial del repositorio existen _commits_ que no están asociados a ningún análisis de SonarQube.

Una vez añadido el token correctamente, el sistema comenzó a funcionar, pero surgió un nuevo problema:

* El primer análisis mostraba **42 incidencias**.

* Los análisis posteriores solo detectaban **11**.

Tras revisar la configuración con la ayuda del profesor, se identificó la causa del problema:
el proyecto en SonarQube se había creado en **Windows** en lugar de **Linux**, provocando inconsistencias en la detección de errores.

Después de recrear el proyecto en entorno Linux, **las 42 incidencias volvieron a aparecer**, coincidiendo con el análisis original.

Los primeros _commits_ de la rama hija corresponden principalmente a tareas de **configuración, ajuste del entorno y corrección de los errores detectados** durante este proceso. Una vez establecida la configuración adecuada, el análisis de SonarQube comenzó a funcionar de forma consistente.

## Proceso seguido

Para garantizar una gestión ordenada y controlada de los errores encontrados en el proyecto, se ha seguido siempre el mismo procedimiento:
* Se crea una rama desde la rama **main**
* Se cambia a la **rama del error**
* Se soluciona el error
* Se hace _commit_
* Se cambia a la rama **main**
* Se hace un merge **no fast forward** hacia la rama **main** con el error resuelto

## Errores solucionados

Los 4 errores principales que se han solucionado son:
* **Ignorar errores de código**. En la mayoría del código ocurría este problema por lo que se arreglando todos los del código, lo que supuso arreglar un total de 23 incidencias. Se decanto por arreglar todas las incidencias de este tipo ya que eran incidencias de nivel alto por lo que se considero importante solucionar las mismas. La incidencia que daba **Sonar** es la siguiente: 
_Handle this error explicitly or document why it can be safely ignored(Functions should follow Go's explicit error handling patterns [godre:S8148](https://sonarcloud.io/organizations/davidblanco04/rules?open=godre%3AS8148&rule_key=godre%3AS8148))_. El _commit_ correspondiente a la solución de estas incidencias es `3c49850`.

* **Importación en blanco**. Esta incidencia solo ocurría una vez y era de nivel bajo. Esta incidencia es debida a que faltaba un comentario explicativo de porque se incluye en el código la importación en blanco del fichero _connection.go_. La incidencia que daba **Sonar** es la siguiente:
_Add a comment explaining why this blank import is needed(Blank imports should be documented to explain their purpose [godre:S8184](https://sonarcloud.io/organizations/davidblanco04/rules?open=godre%3AS8184&rule_key=godre%3AS8184))_. El _commit_ relacionado a la solución de esta incidencia es `700e4bc`.

* **Eliminar variables inncesarias**. De este tipo de incidencias se han solucionado las dos que existian en el código, es una incidencia de nivel bajo. Esta incidencia es para evitar variables y usar directamente la expresión en el código ya que no se repite varias veces la expresión. La incidencia que daba **Sonar** es la siguiente:
_Remove this unnecessary variable declaration and use the expression directly in the condition(Variables in if short statements should be used beyond just the condition [godre:S8193](https://sonarcloud.io/organizations/davidblanco04/rules?open=godre%3AS8193&rule_key=godre%3AS8193))_. El _commit_ relacionado a la solución de esta incidencia es `78de4f1`.

* **Código duplicado**. De este tipo de incidencias se han solucionado las dos que existían en el código, es una incidencia de nivel alto. Esta incidencia es para usar variables en vez de repetir código en los mensajes de error. El _commit_ relacionado a la solución de esta incidencia es `4fa1a99`. La incidencia que daba **Sonar** es la siguiente:
  * _Define a constant instead of duplicating this literal "ID de usuario inválido" 3 times(String literals should not be duplicated [go:S1192](https://sonarcloud.io/organizations/davidblanco04/rules?open=go%3AS1192&rule_key=go%3AS1192))_
  * _Define a constant instead of duplicating this literal "Usuario no encontrado" 4 times(String literals should not be duplicated [go:S1192](https://sonarcloud.io/organizations/davidblanco04/rules?open=go%3AS1192&rule_key=go%3AS1192))_

## Resultados obtenidos

Desde el análisis inicial, el proyecto presentaba un total de **42 incidencias**.
Tras el proceso de corrección realizado, se han solucionado **32 incidencias**, lo que representa un avance significativo en la calidad del código y la estabilidad del proyecto.

En la siguiente gráfica se muestra la evolución del número de incidencias corregidas durante los últimos tres días:
<img width="753" height="702" alt="image" src="https://github.com/user-attachments/assets/a34538cc-186a-4bf8-8191-63fb51f9aa40" />

El siguiente resumen global refleja el estado actual del análisis del repositorio, incluyendo métricas de calidad, seguridad, duplicación de código y mantenibilidad:
<img width="1050" height="701" alt="image" src="https://github.com/user-attachments/assets/814ff9fa-9471-40ad-b03e-5c9b93af12a3" />

Por último, se muestra un desglose visual del número de incidencias **resueltas**, **pendientes** y marcadas como **falsos positivos**:

<img width="356" height="187" alt="image" src="https://github.com/user-attachments/assets/e4f6f8b6-67cb-4e08-a3ce-51d70548197b" />

## Incidencias resueltas

Se han **finalizado** las siguientes incidencias:
* https://sonarcloud.io/project/issues?open=AZrjbksRY70eRiIXv7_j&id=DavidBlanco04_proyecto-gps-25-26-ga05_usuarios_Sonar
* https://sonarcloud.io/project/issues?open=AZrjbkxMY70eRiIXv7_7&id=DavidBlanco04_proyecto-gps-25-26-ga05_usuarios_Sonar
* https://sonarcloud.io/project/issues?open=AZrjbkxMY70eRiIXv7_5&id=DavidBlanco04_proyecto-gps-25-26-ga05_usuarios_Sonar
* https://sonarcloud.io/project/issues?open=AZrjbkxMY70eRiIXv7_8&id=DavidBlanco04_proyecto-gps-25-26-ga05_usuarios_Sonar
* https://sonarcloud.io/project/issues?open=AZrjbkxMY70eRiIXv7_6&id=DavidBlanco04_proyecto-gps-25-26-ga05_usuarios_Sonar
* https://sonarcloud.io/project/issues?open=AZrjbkxMY70eRiIXv7_9&id=DavidBlanco04_proyecto-gps-25-26-ga05_usuarios_Sonar
* https://sonarcloud.io/project/issues?open=AZrjbkulY70eRiIXv7_n&id=DavidBlanco04_proyecto-gps-25-26-ga05_usuarios_Sonar
* https://sonarcloud.io/project/issues?open=AZrjaz4fP-kchxdAj7He&id=DavidBlanco04_proyecto-gps-25-26-ga05_usuarios_Sonar
* https://sonarcloud.io/project/issues?open=AZrjaz4fP-kchxdAj7Hf&id=DavidBlanco04_proyecto-gps-25-26-ga05_usuarios_Sonar
* https://sonarcloud.io/project/issues?open=AZrjbkw7Y70eRiIXv7_o&id=DavidBlanco04_proyecto-gps-25-26-ga05_usuarios_Sonar
* https://sonarcloud.io/project/issues?open=AZrjbkw7Y70eRiIXv7_p&id=DavidBlanco04_proyecto-gps-25-26-ga05_usuarios_Sonar
* https://sonarcloud.io/project/issues?open=AZrjbkw7Y70eRiIXv7_q&id=DavidBlanco04_proyecto-gps-25-26-ga05_usuarios_Sonar
* https://sonarcloud.io/project/issues?open=AZrjbkw7Y70eRiIXv7_r&id=DavidBlanco04_proyecto-gps-25-26-ga05_usuarios_Sonar
* https://sonarcloud.io/project/issues?open=AZrjbkw7Y70eRiIXv7_s&id=DavidBlanco04_proyecto-gps-25-26-ga05_usuarios_Sonar
* https://sonarcloud.io/project/issues?open=AZrjbkw7Y70eRiIXv7_t&id=DavidBlanco04_proyecto-gps-25-26-ga05_usuarios_Sonar
* https://sonarcloud.io/project/issues?open=AZrjbkw7Y70eRiIXv7_u&id=DavidBlanco04_proyecto-gps-25-26-ga05_usuarios_Sonar
* https://sonarcloud.io/project/issues?open=AZrjbkw7Y70eRiIXv7_v&id=DavidBlanco04_proyecto-gps-25-26-ga05_usuarios_Sonar
* https://sonarcloud.io/project/issues?open=AZrjbkw7Y70eRiIXv7_w&id=DavidBlanco04_proyecto-gps-25-26-ga05_usuarios_Sonar
* https://sonarcloud.io/project/issues?open=AZrjbkw7Y70eRiIXv7_x&id=DavidBlanco04_proyecto-gps-25-26-ga05_usuarios_Sonar
* https://sonarcloud.io/project/issues?open=AZrjbkw7Y70eRiIXv7_y&id=DavidBlanco04_proyecto-gps-25-26-ga05_usuarios_Sonar
* https://sonarcloud.io/project/issues?open=AZrjbkw7Y70eRiIXv7_z&id=DavidBlanco04_proyecto-gps-25-26-ga05_usuarios_Sonar
* https://sonarcloud.io/project/issues?open=AZrjbkw7Y70eRiIXv7_0&id=DavidBlanco04_proyecto-gps-25-26-ga05_usuarios_Sonar
* https://sonarcloud.io/project/issues?open=AZrjbkw7Y70eRiIXv7_1&id=DavidBlanco04_proyecto-gps-25-26-ga05_usuarios_Sonar
* https://sonarcloud.io/project/issues?open=AZrjbkw7Y70eRiIXv7_2&id=DavidBlanco04_proyecto-gps-25-26-ga05_usuarios_Sonar
* https://sonarcloud.io/project/issues?open=AZrjbkw7Y70eRiIXv7_3&id=DavidBlanco04_proyecto-gps-25-26-ga05_usuarios_Sonar
* https://sonarcloud.io/project/issues?open=AZrjbkw7Y70eRiIXv7_4&id=DavidBlanco04_proyecto-gps-25-26-ga05_usuarios_Sonar
* https://sonarcloud.io/project/issues?open=AZrjbkuNY70eRiIXv7_l&id=DavidBlanco04_proyecto-gps-25-26-ga05_usuarios_Sonar
* https://sonarcloud.io/project/issues?open=AZrjbkuNY70eRiIXv7_m&id=DavidBlanco04_proyecto-gps-25-26-ga05_usuarios_Sonar

Se han considerado falsos positivos 5 incidencias ya que en _Postgres_ se llaman **VARCHAR** y no **VARCHAR2**.
Por lo tanto las incidencias que se han considerado **falsos positivos** son:
* https://sonarcloud.io/project/issues?open=AZrjaz19P-kchxdAj7HX&id=DavidBlanco04_proyecto-gps-25-26-ga05_usuarios_Sonar
* https://sonarcloud.io/project/issues?open=AZrjaz19P-kchxdAj7HY&id=DavidBlanco04_proyecto-gps-25-26-ga05_usuarios_Sonar
* https://sonarcloud.io/project/issues?open=AZrjaz19P-kchxdAj7HZ&id=DavidBlanco04_proyecto-gps-25-26-ga05_usuarios_Sonar
* https://sonarcloud.io/project/issues?open=AZrjaz19P-kchxdAj7Ha&id=DavidBlanco04_proyecto-gps-25-26-ga05_usuarios_Sonar
* https://sonarcloud.io/project/issues?open=AZrjaz19P-kchxdAj7Hb&id=DavidBlanco04_proyecto-gps-25-26-ga05_usuarios_Sonar