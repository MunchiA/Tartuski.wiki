> [!TIP]
> [Upgrade path](https://github.com/MunchiA/Tartuski/wiki/Fortinet-Path-Upgrade)

En esta sección proporcionaremos la configuración que hemos implementado en el Firewall Fortinet por medidas de seguiridad no podemos poner imagenes o configuraciones. Hemos implementado políticas de seguridad, VPN, control de acceso y otros mecanismos de protección en la red. Se han asignado IPs, configurado RADIUS, y verificado la conectividad antes de proceder con la implementación de las distintas funciones de seguridad.

**Configuración del Firewall**
Se ha realizado la configuración inicial del firewall, asegurando que las reglas básicas de acceso y seguridad están establecidas correctamente. Esto incluye:

* Asignación de interfaces de red y zonas de seguridad.
  ![](images/Fortinet/FGeneral/image.png)
* Configuración de reglas de tráfico entrante y saliente.
  ![](images/Fortinet/FGeneral/image1.png)
* Habilitación de registros y monitoreo del tráfico.
  ![](images/Fortinet/FGeneral/image2.png)
* Aplicación de actualizaciones y parches de seguridad.
  ![](images/Fortinet/FGeneral/image3.png)

**Configuración de VPN SSL**
Se configuró una VPN SSL para permitir el acceso remoto seguro a la red corporativa:

* Creación de usuarios y asignación de credenciales.
  ![](images/Fortinet/FGeneral/image4.png)
* Configuración de túneles SSL con cifrado seguro.
  ![](images/Fortinet/FGeneral/image6.png)
* Implementación de políticas de acceso basado en grupos y perfiles de usuario.
  ![](images/Fortinet/FGeneral/image7.png)
* Pruebas de conectividad y autenticación.
  ![](images/Fortinet/FGeneral/image9.png)
  ![](images/Fortinet/FGeneral/image8.png)

**Configuración de Filtrado Web**
Se implementó un sistema de filtrado de contenido web para restringir el acceso a sitios no autorizados:

* Creación de perfiles de filtrado basados en categorías.
  ![](images/Fortinet/FGeneral/image19.png)
* Aplicación de reglas de filtrado según usuarios.
  ![](images/Fortinet/FGeneral/image20.png)

**Implementación de Control de Aplicaciones**
Se configuró el control de aplicaciones para gestionar el uso de software dentro de la red:

* Identificación y clasificación de aplicaciones.
  ![](images/Fortinet/FGeneral/image22.png)
* Definición de reglas para bloquear o permitir aplicaciones específicas.
  ![](images/Fortinet/FGeneral/image23.png)

**Configuración de IPS (Intrusion Prevention System)**
Se implementó un sistema de prevención de intrusiones para detectar y mitigar ataques:

* Habilitación de firmas IPS y actualización de base de datos.

* Configuración de perfiles de inspección.
![alt text](images/Fortinet/FGeneral/image24.png)
* Aplicación de reglas de detección y respuesta automática.
![alt text](images/Fortinet/FGeneral/image25.png)
**Configuración de NAT en Fortinet**
Se establecieron reglas de NAT para gestionar la traducción de direcciones en la red:

* Configuración de NAT estático y dinámico.
![alt text](images/Fortinet/FGeneral/image26.png)

**Conexión con LDAP**
Se integró Fortinet con un servidor LDAP para la autenticación centralizada de usuarios:

* Configuración del servidor LDAP en Fortinet.
  ![](images/Fortinet/FGeneral/image12.png)
* Prueba de conexión y sincronización de usuarios.
  ![](images/Fortinet/FGeneral/image13.png)
  ![](images/Fortinet/FGeneral/image17.png)
  ![](images/Fortinet/FGeneral/image16.png)
  ![](images/Fortinet/FGeneral/image18.png)

**Configuración de RADIUS en Fortinet**
Se configuró la autenticación mediante RADIUS para mejorar la seguridad en la gestión de accesos:

* Creación de servidor RADIUS en Fortinet.
* Integración con Active Directory y bases de usuarios.
* Pruebas de autenticación y ajuste de reglas de acceso.
![image](https://github.com/user-attachments/assets/01dcea43-154f-4b86-adbe-0e55864df49e)
