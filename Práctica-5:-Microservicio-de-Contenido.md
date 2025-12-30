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

Prometheus incluye su propio lenguaje de consultas, **PromQL**, que permite realizar todo tipo de operaciones. En este proyecto se utilizaron, entre otras:
* `rate(http_requests_total[5m])`: Tasa de peticiones por segundo
* `histogram_quantile(0.95, ...)`: Percentil 95 de latencia
* `up{job="contenido-app"}`: Estado del servicio (1 activo, 0 inactivo)

Una funcionalidad clave utilizada fue `remote_write`, que permite a Prometheus reenviar las métricas recolectadas a sistemas externos mientras mantiene una copia local. Esto permitió mantener la monitorización local con Prometheus, a la vez que se enviaban los datos a Grafana Cloud para poblar el dashboard.

## Preparación del proyecto base

El microservicio de contenido fue extendido para exponer métricas Prometheus:

### Implementación de endpoint `/metrics`

Se añadió `api_metrics.go` con métricas personalizadas.
* http_requests_total: Peticiones HTTP.
* http_request_duration_seconds: Historial de latencia.
* active_connections: Conexiones simultáneas.
* db_query_duration_seconds: Tiempo de consultas a BD.

Para capturar automáticamente los datos, se implementó un nuevo middleware gestionado por Gin.

### Configuración local de Prometheus

Se incluye a continuación el fichero `prometheus.yml` sin las claves de la API (habría que añadir los parámetros reales a `remote_write`).

```
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'contenido-app'
    static_configs:
      - targets: ['localhost:8081']  # Puerto mapeado del contenedor
    metrics_path: '/metrics'
    scrape_interval: 10s

  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']
        
remote_write:
  - url: URL_DE_GRAFANA
    basic_auth:
      username: USUARIO_DE_GRAFANA
      password: CONTRASEÑA_DE_GRAFANA
```

Para poner la monitorización en funcionamiento, se ejecuta el proyecto con `docker compose up`, y seguidamente se ejecuta el comando `prometheus` (con el software instalado y `prometheus.yml` en el mismo directorio). La monitorización local de Prometheus estará disponible en  `localhost:9090`.

## Dashboard resultante

<img width="960" height="540" alt="Práctica 5 (Microservicio de Contenido)-1767046473888" src="https://github.com/user-attachments/assets/239085be-0f71-496e-8280-0fce84cf4cfa" />

El dashboard público contiene **4 visualizaciones** que muestran el comportamiento en tiempo real:

### Panel 1: Latencia percentil 95

Utiliza la métrica `histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))`, y tiene como objetivo asegurar la calidad de servicio.

### Panel 2: Tasa de peticiones por segundo

Utiliza la métrica `rate(http_requests_total{endpoint!="/metrics"}[5m])`, y tiene como objetivo monitorizar la carga de trabajo en cada endpoint.

### Panel 3: Memoria usada

Utiliza la métrica `go_memstats_alloc_bytes`, y tiene como objetivo detectar fallos como fugas de memoria.

### Panel 4: Conexiones activas

Utiliza la métrica `sum(active_connections)`, y tiene como objetivo controlar la capacidad de la aplicación en un momento dado.