# Recursos aplicados
> [!important]
> Queremos usar [DNS en Azure](https://github.com/MunchiA/Tartuski/wiki/DNS) para centralizar y gestionar de forma sencilla la resolución de nombres de nuestros servicios y aplicaciones en la nube.


> [!important]
> A través de [Terraform](https://github.com/MunchiA/Tartuski/tree/main/Azure-Terraform), definiremos y aprovisionaremos una aplicación en Azure Entra id que permita a nuestros usuarios autenticarse de forma segura en nuestra página web.

# 1. Creación de nuevo inquilino
Para crear un nuevo inquilino en Azure, iniciaremos sesión en [portal azure](https://portal.azure.com/#home) con un usuario de administrador global, iremos al servicio de Entra ID, seleccionaremos Administrar inquilinos.

![image](https://github.com/user-attachments/assets/c54bce7c-9fc8-43fa-93a7-b416e23c99d9)

Lo siguiente será clicar sobre + Crear

![image](https://github.com/user-attachments/assets/13a407d5-86e0-4d88-b29a-5cc31d3ae6c7)

Después seleccionaremos la opción de recursos

![image](https://github.com/user-attachments/assets/ba8b92e1-7efe-4ae9-87f4-51f1ccb76747)

Una vez completados los pasos anteriores, podrás asignar al inquilino un nombre, definir su dominio inicial y elegir la región donde estará ubicado.

![image](https://github.com/user-attachments/assets/a7b3d405-498c-43a6-9c90-0aa86d13a2f5)
# 2. Cambio de inquilino y asignación de suscripción
A continuación, para empezar a trabajar con nuestro nuevo inquilino, haremos clic en el icono de usuario (donde aparece nuestro correo) en la esquina superior derecha y seleccionaremos Cambiar directorio.

![image](https://github.com/user-attachments/assets/3c8fb0f4-d0ae-4c9c-99e0-f1e2a69742b5)

Aquí verás tu nuevo inquilino; simplemente haz clic en el botón Conmutar, pero no lo realizaremos aun ya que tenemos que asignar la suscripción de Azure.

![image](https://github.com/user-attachments/assets/7839302f-c6b1-4251-84f7-d7889ac65508)

Volvemos a nuestro inquilino principal con el que estábamos trabajando.

![image](https://github.com/user-attachments/assets/f4195aee-8fd0-4128-9e8f-a4b99d89b93a)

A continuación, abre el portal de Azure, ve al apartado Suscripciones y, dentro de él, haz clic en Cambiar directorio.

![image](https://github.com/user-attachments/assets/ef7707bf-cbd3-4788-96c5-32c415e08a79)

Ahora cambiaremos la suscripción del directorio actual al inquilino que deseamos.

![image](https://github.com/user-attachments/assets/fe4dbd26-4d4b-4c76-bcbb-198c2eb3c9f3)

Y como podemos ver ya se ha asignado la suscripción correctamente al inquilino.

![image](https://github.com/user-attachments/assets/a7fc0a96-4175-4fc7-8332-c094154671e7)
# 3. Creación de grupo de recursos

A continuación, crearemos un grupo de recursos, que servirá como contenedor lógico para organizar todos los elementos de nuestro proyecto de Entra ID; gracias a este enfoque, podremos aplicar políticas y permisos de manera homogénea, centralizar el control de costes y la asignación de presupuestos, y automatizar despliegues y actualizaciones mediante plantillas de Azure Resource Manager, garantizando así una infraestructura reproducible, segura y fácil de gestionar.

![image](https://github.com/user-attachments/assets/c558345a-ebd6-4124-8eb9-abdabc80b192)

En este paso, completaremos los campos esenciales con la información que deseemos, incluyendo el nombre del grupo de recursos, la suscripción asociada, la región de implementación

![image](https://github.com/user-attachments/assets/5812ad9d-e79e-4352-980f-111aa0528642)

Aquí podremos ver como se ha creado nuestro grupo de recursos.

![image](https://github.com/user-attachments/assets/09827e08-b7d1-4ad4-99f4-9d8f8c0e1cc6)

Como hemos mencionado anteriormente, a continuación procederemos a instalar el paquete de Microsoft Domain Services, una extensión fundamental que nos permitirá integrar y sincronizar dominios en nuestro entorno. Este componente facilitará la autenticación de usuarios, la gestión de políticas de grupo y la resolución de nombres DNS, reforzando así la seguridad y la coherencia operativa de nuestra infraestructura. Con su implementación, ganaremos en eficiencia al delegar gran parte de las tareas de administración de dominios en un servicio gestionado, reduciendo la complejidad y asegurando el cumplimiento de estándares corporativos.

![image](https://github.com/user-attachments/assets/00cf405a-2859-4c43-b9a2-344ed630894f)

En el formulario de configuración de Microsoft Domain Services deberemos indicar un nombre de recurso que identifique de forma única tu instancia, especificar el dominio DNS gestionado, seleccionar la SKU según el volumen de usuarios y las características de seguridad necesarias, elegir la red virtual y subred donde se desplegarán las máquinas administradas para garantizar conectividad y aislamiento, definir el método de sincronización de contraseñas, señalar la unidad organizativa (OU) donde se crearán los objetos y asignar las cuentas con permisos de administrador de dominio, añadir una dirección de correo para recibir notificaciones sobre el estado del servicio y eventos críticos, y, opcionalmente, configurar el número de réplicas y la alta disponibilidad distribuidas en distintas zonas para asegurar la continuidad operativa.

![image](https://github.com/user-attachments/assets/0d871b50-bc62-4baa-8efb-1655dec577a6)
![image](https://github.com/user-attachments/assets/45dba721-5d6c-4ddc-b57a-a3268ab0b796)

Aquí podremos ver las opciones que hemos seleccionado y lo que haremos es crearlo.

![image](https://github.com/user-attachments/assets/0c98af08-7f8b-4cb2-ba3d-f50111ba05bd)
![image](https://github.com/user-attachments/assets/683329ea-a50f-45f9-99cd-5254fc59d4f5)
# 4. Configuración de dominios y confianzas de Active directory

A continuación, accederemos al servidor local de Active Directory, navegaremos hasta la sección Dominios y Confianzas y añadiremos el nombre del dominio que deseamos integrar; de este modo, estableceremos la relación de confianza necesaria para que los equipos y usuarios puedan autenticarse y acceder a los recursos de manera segura y transparente.

![image](https://github.com/user-attachments/assets/0091d46d-2b09-4eb3-8e42-cd994ffee4b9)
# 5. Configuración de Azure connect
> [!important]
> [Descargar Azure connect](https://www.microsoft.com/en-ie/download/details.aspx?id=47594)

Una vez completada la descarga de Azure AD Connect, iniciaremos el asistente de instalación: ejecutaremos el instalador con privilegios de administrador, aceptaremos los términos de licencia, y configuraremos los parámetros básicos.

![image](https://github.com/user-attachments/assets/d4cb67db-86ca-4c7f-b81e-d3166f5486c5)

Seleccionaremos la opción de configuración personalizada.

![image](https://github.com/user-attachments/assets/c3b4b8a7-64ea-4d53-aa7a-198ce1fae882)

Clicaremos sobre el botón de instalar sin marcar ninguna opción.

![image](https://github.com/user-attachments/assets/30d23b35-57b5-4550-bf54-ee53891fa9fb)

En el siguiente paso, accederemos al portal de Entra ID y navegaremos hasta Usuarios > Nuevo usuario; allí definiremos un nombre de usuario y una dirección de correo, completaremos los datos de perfil y, en Roles y administradores, asignaremos el rol de Administrador global para garantizarle los permisos más elevados. De este modo, dispondremos de una cuenta capaz de gestionar políticas, configuraciones y recursos críticos en todo el inquilino de Entra ID.

![image](https://github.com/user-attachments/assets/8c8d4d25-77e5-4b0e-af60-133a27f72f64)
![image](https://github.com/user-attachments/assets/4e6737ed-2958-4b55-bc05-2e98f8872de3)

A continuación, elegiremos el método de sincronización de hash de contraseña y activaremos la casilla de Inicio de sesión único (SSO); con esto aseguramos que las credenciales de nuestros usuarios se mantengan sincronizadas entre el Active Directory local y Entra ID de forma segura, y que estos puedan acceder a todas las aplicaciones federadas sin necesidad de volver a introducir sus credenciales en cada servicio.

![image](https://github.com/user-attachments/assets/f9698f25-b0a1-4d28-a5ed-db16dba2492b)

Aquí introduciremos la cuenta de administrador que hemos creado anteriormente.

![image](https://github.com/user-attachments/assets/b2d37469-0f42-44fb-8592-30d8710b8648)

Para desactivar la automatización de los applets de Java, abriremos las Propiedades de Internet, nos dirigiremos a la pestaña Seguridad, seleccionaremos la zona Internet y haremos clic en Nivel personalizado…; a continuación, nos desplazaremos hasta la sección “Automatización de los applets de Java”, marcaremos Deshabilitar y pulsaremos Aceptar para guardar los cambios.

![image](https://github.com/user-attachments/assets/7edf53ee-38e7-4bc2-bc0c-6f87b2806b66)

Aquí introduciremos la cuenta de administrador de nuestro dominio local.

![image](https://github.com/user-attachments/assets/7297a1f3-f62c-40b9-9a36-1adced969735)

A continuación, añadiremos el sufijo de dominio correspondiente en el campo habilitado y, una vez verificado que coincide con nuestra nomenclatura, haremos clic en Siguiente para avanzar al siguiente paso del asistente. De este modo, garantizamos que todas las peticiones de resolución de nombres internas incluyan el sufijo adecuado y se resuelvan correctamente en nuestro entorno.

![image](https://github.com/user-attachments/assets/3644abae-d602-4b75-b11e-f2cfd29d867b)

Haremos clic en el botón Instalar y, a continuación, el asistente pondrá en marcha el proceso de sincronización automáticamente; veremos cómo avanza la barra de progreso y se registran los eventos de copia y verificación de objetos desde nuestro Active Directory local hacia Entra ID. Una vez finalizada la operación, recibiremos una confirmación de éxito y podremos revisar el informe de logs para asegurarnos de que todos los usuarios y grupos se han sincronizado correctamente.

![image](https://github.com/user-attachments/assets/3fdbbe10-a572-4e16-b713-5031cc83f16b)

Y como podremos ver en las siguientes fotos se ha sincronizado correctamente con nuestro dominio local.

![image](https://github.com/user-attachments/assets/06111d93-ade3-45d6-9c7c-9efaf877ca01)
![image](https://github.com/user-attachments/assets/0bfec82e-f74a-496e-bf6c-810092b0a5eb)

