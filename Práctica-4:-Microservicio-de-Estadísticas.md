> Autor: **Antonio Gabriel Cabello González (DevOps)**

> Microservicio de **Estadísticas**

> Repositorio: **[https://github.com/AntoineGabriel002/proyecto-gps-25-26-ga05_estadisticas_SonarCloud](https://github.com/AntoineGabriel002/proyecto-gps-25-26-ga05_estadisticas_SonarCloud)**

<img width="300" height="70" alt="imagen" src="https://github.com/user-attachments/assets/39b94adc-9371-4e33-b94a-9ad87b520331" />

***

Este repositorio contiene una copia de todo el código y los recursos empleados para el microservicio de estadísticas usado para el proyecto. El objetivo de su creación es la realización de un análisis posterior a la fase de desarrollo para vislumbrar la calidad del código del servicio, eliminar posibles fallos de seguridad que pueden hacer vulnerable a la aplicación y llevar a cabo mejoras que reduzcan los tiempos de respuesta y eficiencia en el uso de recursos o bien facilitar la comprensión del código para ayudar al proceso de mantenimiento.
Para realizar esta tarea se contará con la herramienta SonarCloud que ofrece una plataforma online de análisis de código fuente y automatiza la detección de errores, vulnerabilidades de seguridad y malas prácticas. 

## Integración de GitHub y SonarCloud
Se ha seguido la guía que ofrece el profesorado en el temario de la asignatura para llevar acabo este proceso. En primer lugar ha sido necesario registrarse en SonarCloud con el perfil personal de github. Una vez dentro de la plataforma se debe de incorporar este nuevo proyecto para realizar el análisis pero para ello habrá sido necesario introducir dentro de las variables secretas del repositorio una clave de autenticación que proporciona SonarCloud, además de haber creado un nuevo workflow y configurado un archivo properties. 

## Problemas detectados
Dado que este microservicio es el más simple y su complejidad solo radica en la mayor parte con la comunicación con otros servicios, se han detectado únicamente **7** errores que no eran difíciles de corregir puesto que presentaban un grado de dificultad baja y algunos se encontraban repetidos. Podemos realizar una clasificación de los errores por su tipo:
* Eliminación de variables declaradas innecesarias
* Definición de constantes para evitar duplicados
* Reducción de la complejidad cognitiva

## Solución de errores
Ya que se contaba con pequeños errores se ha decidido por eliminarlos todos. La metodología empleada para resolver los fallos ha sido la generación de nuevas ramas a partir del main para agrupar los defectos de la misma categoría e ir haciendo merge siguiendo las pautas de la asignatura. Las ramas que se han creado son 
* *var_innecesarias*: este error se producía simplemente porque se definía una variable llamada "err" para manejar la salida de las funciones utilizadas comparándose con el valor nil(null de go). Pero esto no era necesario ya que se puede comparar de forma directa la salida de la función. Por lo que solo hubo que descartar la variable que se encontraba duplicada para varios casos en el archivo api_eventos.go
* *contanteJSON*: soluciona los fallos en los que se replica una cadena idéntica para dar una respuesta. Este fallo se repite dos veces, para la cadena "JSON Invalido" y "status code: %d". La solución del problema consistía en definir variables globales para ser usados en vez de los literales. Se sustituyo el mensaje de inválido por *jsonInvalido* en api_eventos.go, y el mensaje de status por *statusCode* en api_metricas.go (la rama no estaría bien nombrada pero no me di cuenta que había otro fallo igual)
* *reducirComplejidad*: se trata de la tarea más díficil y proviene de un método enorme provisto en api_usuarios.go. SonarQube detecta este tipo de errores por el número de estructuras de programación utilizadas(if,for,switch,...) o por el nivel de anidamiento de entre otras características. El remedio a este fallo ha sido la desestructuración de la función en otras más sencillas. En primera instancia se consideró que se había resuelto el defecto pero se originaron más errores de los que había tras el análisis. Sin embargo, su resolución fue más sencilla

## Resultados obtenidos
A continuación se muestra la gráfica ofrecida por SonarQube para la gestión de fallos tras cada commit realizado:
<img width="765" height="703" alt="image" src="https://github.com/user-attachments/assets/a9f1c472-c111-41e6-a8f9-7ace07dee21b" />
