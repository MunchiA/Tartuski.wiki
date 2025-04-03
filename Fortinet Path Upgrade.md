# Actualizar firmware fortinet

Primero detectamos la versión que actualmente  tenemos,  hemos detectado que tenemos la versión 5.0

Revisando en la documentación que versiones tenemos que actualizar para llegar a la actual o a la mayor que resiste nuestro fortinet, en este caso esta es la tabla donde llega hasta el 6.2.16

![pathUpgrade](images/Fortinet/FUpgrade/path.png)

Hay que ir descargando versión a versión ya que al saltar una versión a la otra se puede corromper la versión.

En nuestro caso instalaremos las siguientes:

## Versión 5.0 → 5.2.5
* Mejoras en estabilidad y seguridad.

* Soporte mejorado para VPN SSL.

* Optimizaciones en inspección profunda de paquetes (DPI).

![alt text](images/Fortinet/FUpgrade/5.2.5.png)

## Versión 5.2.5 → 5.2.7
* Correcciones de errores críticos en rendimiento de firewall y VPN.

* Mejoras en la integración con FortiAnalyzer.

![alt text](images/Fortinet/FUpgrade/5.2.7.png)

## Versión 5.2.7 → 5.2.9
* Optimización de IPS (Sistema de Prevención de Intrusos).

* Mejoras en la interfaz gráfica de usuario (GUI).

![alt text](images/Fortinet/FUpgrade/5.2.7.png)

## Versión 5.2.9 → 5.2.11
* Mejoras en el motor de filtrado web y seguridad en la nube.

* Correcciones de estabilidad en tráfico VPN IPsec.

![alt text](images/Fortinet/FUpgrade/5.2.9.png)

## Versión 5.2.11 → 5.4.4
* Introducción de FortiTelemetry para mejor visibilidad de la red.

* Mejoras en administración de políticas y consolidación de logs.

![alt text](images/Fortinet/FUpgrade/5.2.11.png)

## Versión 5.4.4 → 5.4.5
* Corrección de vulnerabilidades detectadas.

* Estabilidad en conexiones VPN y administración remota.

![alt text](images/Fortinet/FUpgrade/5.4.4.png)
![alt text](images/Fortinet/FUpgrade/image8.png)

## Versión 5.4.5 → 5.6.2
* Nueva interfaz gráfica más moderna.

* Implementación de SD-WAN básica.

* Soporte para TLS 1.2 en conexiones seguras.

![](images/Fortinet/FUpgrade/image9.png)

## Versión 5.6.2 → 5.6.6
* Mejoras en rendimiento de filtrado web y control de aplicaciones.

* Ajustes en detección y respuesta de amenazas avanzadas.

![](images/Fortinet/FUpgrade/image10.png)

## Versión 5.6.6 → 5.6.8
* Optimizaciones en políticas de seguridad y administración de tráfico.

* Compatibilidad con más modelos de FortiAP y FortiSwitch.

![](images/Fortinet/FUpgrade/image11.png)

## Versión 5.6.8 → 5.6.11
* Mejoras en la estabilidad del sistema.

* Corrección de bugs en configuraciones avanzadas de VPN.

![](images/Fortinet/FUpgrade/image12.png)



## Versión 5.6.13 → 6.0.18
* Correcciones de errores en políticas de seguridad.

* Mejoras en la estabilidad del sistema y en el manejo de tráfico VPN.

Optimización del rendimiento en inspección SSL.
![](images/Fortinet/FUpgrade/image13.png)

## Versión 6.0.18 → 6.2.16
* Nueva arquitectura de SD-WAN con mayor optimización.

* Mejor administración de políticas basadas en identidad.

* Integración con FortiSandbox para análisis de amenazas avanzadas.

![](images/Fortinet/FUpgrade/image14.png)

## Versión 6.2.16 (última versión soportada en este caso)
* Mejoras en la administración de ancho de banda.

* Optimización en la integración con soluciones en la nube.

* Mayor estabilidad y seguridad en el sistema.

![](images/Fortinet/FUpgrade/image15.png)