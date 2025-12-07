> Autor: **Pablo Fernández Rollán**

> **Frontend**

> Repositorio: **[https://github.com/Pxbloo/proyecto-gps-25-26-ga05_frontend](https://github.com/Pxbloo/proyecto-gps-25-26-ga05_frontend)**

<img width="300" height="70" alt="imagen" src="https://github.com/user-attachments/assets/39b94adc-9371-4e33-b94a-9ad87b520331" />

***

Para el desarrollo de esta práctica, cada uno de los integrantes del grupo ha ido asumiendo un componente del proyecto sobre el que trabajar: sobre éste, se ha trabajado con _SonarQube Cloud_ para mejorar la calidad software, realizando cambios sobre el código.

Concretamente, el alumno Pablo Fernández Rollán (_Dev_ del grupo de trabajo) se ha encargado de solucionar algunos de los aspectos problemáticos del Frontend, realizando un _[fork del repositorio original](https://github.com/Pxbloo/proyecto-gps-25-26-ga05_frontend)_.

### Detalles de la Práctica

* _[Repositorio Git Público](https://github.com/Pxbloo/proyecto-gps-25-26-ga05_frontend)_

* _[Proyecto SonarCloud Público](https://sonarcloud.io/project/overview?id=Pxbloo_proyecto-gps-25-26-ga05_frontend)_

## Fallos detectados por _SonarQube Cloud_

La cantidad de fallos presentes en el Frontend asciende a 204 inicialmente (un número muy superior al del resto de microservicios) siendo 200 de ellos fallos de tipo _code smell_ y 4 de ellos _bugs_. Tras las correcciones llevadas a cabo se resuelven 6 de estos _code smells_, llevandose el número total de fallos a 198.

## Commits

Dada la simplicidad de resolución de los fallos de tipo _code smell_, se ha optado por hacer una corrección rapida de 6 de ellos en un unico _commit_:

El _**commit `842a864`**_ ha servido para solucionar en los siguientes archivos:
* `src/controllers/AdminUsersController.js`:
    * [Prefer `globalThis` over `window`.](https://sonarcloud.io/project/issues?open=AZrjyz5ZI-4ayEhPrcyV&id=Pxbloo_proyecto-gps-25-26-ga05_frontend)
    * [Prefer `globalThis` over `window`.](https://sonarcloud.io/project/issues?open=AZrjyz5ZI-4ayEhPrcyW&id=Pxbloo_proyecto-gps-25-26-ga05_frontend)
    * [Prefer `globalThis` over `window`.](https://sonarcloud.io/project/issues?open=AZrjyz5ZI-4ayEhPrcyX&id=Pxbloo_proyecto-gps-25-26-ga05_frontend)
    * [Prefer using an optional chain expression instead, as it's more concise and easier to read.](https://sonarcloud.io/project/issues?open=AZrjyz5ZI-4ayEhPrcyY&id=Pxbloo_proyecto-gps-25-26-ga05_frontend)
* `src/controllers/CommunityController.js`:
    * [Handle this exception or don't catch it at all.](https://sonarcloud.io/project/issues?open=AZrjyz0ZI-4ayEhPrcxz&id=Pxbloo_proyecto-gps-25-26-ga05_frontend)
* `src/controllers/artistaController.js`:
    * [Use an object spread instead of `Object.assign` eg: `{ ...foo }`.](https://sonarcloud.io/project/issues?open=AZrjyz2JI-4ayEhPrcyD&id=Pxbloo_proyecto-gps-25-26-ga05_frontend)


## Resultados
<img width="665" height="611" alt="{D58B9612-F791-407F-9838-C3AC558AA932}" src="https://github.com/user-attachments/assets/fa4e2273-3ad2-4f23-a37f-bde048ae72ff" />
<img width="1120" height="138" alt="{EDE3384B-A82F-4480-9E7A-867AD8FB08AF}" src="https://github.com/user-attachments/assets/c411d554-cf13-4485-a8c9-9aa813e1ef08" />
<img width="1018" height="720" alt="{6BE75FBF-3E5B-449C-BFC4-AF2381C42789}" src="https://github.com/user-attachments/assets/06d1de3f-c4b1-4bd3-93e5-a05593d77697" />


