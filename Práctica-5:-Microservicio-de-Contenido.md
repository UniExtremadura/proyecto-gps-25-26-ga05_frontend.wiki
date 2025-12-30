> Autor: **Adrián Benítez Merino**

> Microservicio de **Contenido**

> Dashboard: **[https://abenitezm.grafana.net/public-dashboards/d2d466e4caa44cd3a4303f57cec81922](https://abenitezm.grafana.net/public-dashboards/d2d466e4caa44cd3a4303f57cec81922)**

> Repositorio: **[https://github.com/UniExtremadura/proyecto-gps-25-26-ga05_contenido](https://github.com/UniExtremadura/proyecto-gps-25-26-ga05_contenido)**

<img width="512" height="168" alt="imagen" src="https://github.com/user-attachments/assets/d148bb0d-2799-4ffc-b857-c86686c36d1c" />

***


Para el desarrollo de esta práctica, el alumno Adrián Benítez Merino (_Tech Leader_ del grupo de trabajo) ha trabajado en el Microservicio de Contenido para preparar un _Dashboard **Grafana**_, encargado de monitorizar algunos aspectos de rendimiento y patrones de uso de la aplicación.

## Configuración de _Grafana Cloud_

Se creó una cuenta gratuita en **Grafana Cloud** para alojar las métricas en tiempo real. El proceso incluyó:

1. Creación de cuenta y espacio de trabajo en Grafana Cloud.
2. Configuración de _Hosted Prometheus Metrics_ para recibir datos y generación del API Token.
3. Configuración de `remote_write` desde Prometheus local hacia _Grafana Cloud_.

## ¿Qué es Prometheus y cómo funciona?

**Prometheus** es un sistema de monitoreo y alerta de código abierto, diseñado específicamente para aplicaciones en contenedores y microservicios.

Prometheus opera bajo un modelo de extracción, donde periódicamente "scrapea" métricas de los endpoints HTTP expuestos por las aplicaciones. Cada microservicio debe exponer un endpoint `/metrics` que devuelve datos en formato texto plano legible por Prometheus. Estas métricas se almacenan como **series temporales con etiquetas**, que permiten filtrar y agregar datos.


## Preparación del proyecto base

## Dashboard resultante

