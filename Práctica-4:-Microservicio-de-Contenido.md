> Autor: **Adrián Benítez Merino**

> Microservicio de **Contenido**

> Repositorio: **[https://github.com/abenitezm/proyecto-gps-25-26-ga05_contenido_sonarcloud](https://github.com/abenitezm/proyecto-gps-25-26-ga05_contenido_sonarcloud)**

<img width="300" height="70" alt="imagen" src="https://github.com/user-attachments/assets/39b94adc-9371-4e33-b94a-9ad87b520331" />

***


Para el desarrollo de esta práctica, cada uno de los integrantes del grupo ha ido asumiendo un componente del proyecto sobre el que trabajar: sobre éste, se ha trabajado con _SonarQube Cloud_ para mejorar la calidad software, realizando cambios sobre el código.

Concretamente, el alumno Adrián Benítez Merino (_Tech Leader_ del grupo de trabajo) se ha encargado de solucionar algunos de los aspectos problemáticos del Microservicio de Contenido, realizando un _[fork del repositorio original](https://github.com/abenitezm/proyecto-gps-25-26-ga05_contenido_sonarcloud)_. 

## Commits

Dentro de la bifuración, se han efectuado los siguientes cambios correspondientes a incidencias marcadas por _SonarQube Cloud_:

* **Commit `e61799e`:** Soluciona _Define a constant instead of duplicating this literal "Álbum no encontrado" 5 times (String literals should not be duplicated [go:S1192](https://sonarcloud.io/organizations/abenitezm/rules?open=go%3AS1192&rule_key=go%3AS1192))._ Para ello, declara una constante `ERR_ALBUM_NO_ENCONTRADO`.

* **Commit `7670299`:** Soluciona un _Security Hotspot_ que aparecía nueve veces en la lista de problemas. El problema era que el código era vulnerable a SQL Injection, pero se ha reimplementado utilizando consultas parametrizadas. Desafortunadamente, _SonarQube Cloud_ trata a las _Security Hotspots_ de forma distinta respecto de las _Issues_ convencionales, y para añadirlas como arregladas, el alumno debería haberlas marcado como _Fixed_: ahora no se puede trazar su procedencia ([https://community.sonarsource.com/t/traceability-for-security-hotspots/92860](https://community.sonarsource.com/t/traceability-for-security-hotspots/92860)).

* **Commit `a3d19fa`:** Soluciona _Define a constant instead of duplicating this literal " WHERE " 9 times (String literals should not be duplicated [go:S1192](https://sonarcloud.io/organizations/abenitezm/rules?open=go%3AS1192&rule_key=go%3AS1192))_ y _Define a constant instead of duplicating this literal " OFFSET $" 3 times. (String literals should not be duplicated [go:S1192](https://sonarcloud.io/organizations/abenitezm/rules?open=go%3AS1192&rule_key=go%3AS1192))_. Estos problemas surgieron a partir de los arreglos para prevenir SQL Injections, pero se solucionaron fácilmente añadiendo las constantes `C_WHERE` y `C_OFFSET`.

* **Commit `498701d`:** Soluciona un _Security Hotspot_ que aparecía una única vez en la lista de problemas. El problema era que se estaba utilizando una etiqueta mutable para la Github Action de _SonarQube_ (si alguien malintencionado reemplaza el contenido de la etiqueta `v6`, el workflow ejecutaría código malicioso). La solución fue pasar a utilizar un hash de commit específico, asegurando que siempre se ejecutará la misma versión del código. Una vez más, no se puede trazar la procedencia de este problema.

* **Commit `e478451`:** Soluciona _Define a constant instead of duplicating this literal 20 times (String literals should not be duplicated [plsql:S1192](https://sonarcloud.io/organizations/abenitezm/rules?open=plsql%3AS1192&rule_key=plsql%3AS1192))_. El problema era que que se estaba repitiendo la dirección de el archivo de música utilizado como ejemplo para las canciones de la base de datos. Para solucionarlo, se empezaron a utilizar dos constantes: `sample_audio_path`, para la dirección del archivo, y `sample_audio_data` para el archivo en sí (se obtiene de la dirección del archivo).

* **Commit `584f639`:** Soluciona _Refactor this method to reduce its Cognitive Complexity from 17 to the 15 allowed (Cognitive Complexity of functions should not be too high [go:S3776](https://sonarcloud.io/organizations/abenitezm/rules?open=go%3AS3776&rule_key=go%3AS3776))_ y _Refactor this method to reduce its Cognitive Complexity from 19 to the 15 allowed (Cognitive Complexity of functions should not be too high [go:S3776](https://sonarcloud.io/organizations/abenitezm/rules?open=go%3AS3776&rule_key=go%3AS3776))_. Solucionar este par de fallos ha implicado algo más de trabajo, pues se tuvieron que implementar diversas funciones auxiliares que facilitaran la interpretación del código, reduciendo su complejidad.

* **Commit `8cb91f2`:** Soluciona _Handle this error explicitly or document why it can be safely ignored (Functions should follow Go's explicit error handling patterns [godre:S8148](https://sonarcloud.io/organizations/abenitezm/rules?open=godre%3AS8148&rule_key=godre%3AS8148))_. Este error se solventa sencillamente manejando el error que antes se estaba descartando al obtener el nombre del usuario artista.

* **Commit `6e38e21`:** Soluciona _Complete the task associated to this TODO comment (Track uses of "TODO" tags [go:S1135](https://sonarcloud.io/organizations/abenitezm/rules?open=go%3AS1135&rule_key=go%3AS1135))_. Este error se producía por una curiosa coincidencia: se estaba utilizando la palabra "todo" del castellano en un comentario de código. Esto es algo problemático, puesto que muchos IDEs y analizadores de código detectan esta palabra como "TO DO", o lo que es lo mismo, una tarea por hacer. Se soluciona utilizando el sinónimo "completamente".

* **Commit `6432f83`:** Soluciona _Remove this unnecessary variable declaration and use the expression directly in the condition (Variables in if short statements should be used beyond just the condition [godre:S8193](https://sonarcloud.io/organizations/abenitezm/rules?open=godre%3AS8193&rule_key=godre%3AS8193))_. Se estaba declarando una variable `err2` que únicamente se usaba en la condición, por lo que se eliminó.

* _NOTA: el alumno marcó los fallos del tipo _Use VARCHAR2 instead of VARCHAR ("VARCHAR2" should be used [plsql:VarcharUsageCheck](https://sonarcloud.io/organizations/abenitezm/rules?open=plsql%3AVarcharUsageCheck&rule_key=plsql%3AVarcharUsageCheck))_ como falsos positivos, pues se está utilizando el SGBD _PostgreSQL_, donde se usa `VARCHAR` en vez de `VARCHAR2`. El análisis de _SonarCloud_ asume erróneamente que se está utilizando _Oracle_._

## Resultados

Como resultado, se han reducido los problemas de 46 a 37 (aunque, en la práctica, aquí no figuran algunos _Security Hotspots_ que se han arreglado): 

<img width="667" height="619" alt="imagen" src="https://github.com/user-attachments/assets/4acfdd97-8654-4730-9986-bcbfe12d08a8" />

<img width="1146" height="816" alt="imagen" src="https://github.com/user-attachments/assets/5b85898b-6aae-41c4-bbb6-02385b11c182" />


## Issues

* *Fixed (Arreglados)*
  * https://sonarcloud.io/project/issues?open=AZre6Mdb5xqckuCspmPE&id=abenitezm_proyecto-gps-25-26-ga05_contenido_sonarcloud
  * https://sonarcloud.io/project/issues?open=AZre6Mip5xqckuCspmPx&id=abenitezm_proyecto-gps-25-26-ga05_contenido_sonarcloud
  * https://sonarcloud.io/project/issues?open=AZre6Mip5xqckuCspmPy&id=abenitezm_proyecto-gps-25-26-ga05_contenido_sonarcloud
  * https://sonarcloud.io/project/issues?open=AZre6Mip5xqckuCspmPz&id=abenitezm_proyecto-gps-25-26-ga05_contenido_sonarcloud
  * https://sonarcloud.io/project/issues?open=AZrjrg5Pbjsq9HJQWHHw&id=abenitezm_proyecto-gps-25-26-ga05_contenido_sonarcloud
  * https://sonarcloud.io/project/issues?open=AZre6Mia5xqckuCspmPa&id=abenitezm_proyecto-gps-25-26-ga05_contenido_sonarcloud
  * https://sonarcloud.io/project/issues?open=AZre6Mia5xqckuCspmPj&id=abenitezm_proyecto-gps-25-26-ga05_contenido_sonarcloud
  * https://sonarcloud.io/project/issues?open=AZrhN0M17Jovpk89aJRe&id=abenitezm_proyecto-gps-25-26-ga05_contenido_sonarcloud
  * https://sonarcloud.io/project/issues?open=AZrhN0M17Jovpk89aJRf&id=abenitezm_proyecto-gps-25-26-ga05_contenido_sonarcloud
  * https://sonarcloud.io/project/issues?open=AZre6Mia5xqckuCspmPi&id=abenitezm_proyecto-gps-25-26-ga05_contenido_sonarcloud
  * https://sonarcloud.io/project/issues?open=AZre6Mia5xqckuCspmPh&id=abenitezm_proyecto-gps-25-26-ga05_contenido_sonarcloud
* *False Positives (Falsos Positivos)*
  * https://sonarcloud.io/project/issues?open=AZre6Mfn5xqckuCspmPF&id=abenitezm_proyecto-gps-25-26-ga05_contenido_sonarcloud
  * https://sonarcloud.io/project/issues?open=AZre6Mfn5xqckuCspmPG&id=abenitezm_proyecto-gps-25-26-ga05_contenido_sonarcloud
  * https://sonarcloud.io/project/issues?open=AZre6Mfn5xqckuCspmPH&id=abenitezm_proyecto-gps-25-26-ga05_contenido_sonarcloud
  * https://sonarcloud.io/project/issues?open=AZre6Mfn5xqckuCspmPI&id=abenitezm_proyecto-gps-25-26-ga05_contenido_sonarcloud
  * https://sonarcloud.io/project/issues?open=AZre6Mfn5xqckuCspmPJ&id=abenitezm_proyecto-gps-25-26-ga05_contenido_sonarcloud
  * https://sonarcloud.io/project/issues?open=AZre6Mfn5xqckuCspmPK&id=abenitezm_proyecto-gps-25-26-ga05_contenido_sonarcloud