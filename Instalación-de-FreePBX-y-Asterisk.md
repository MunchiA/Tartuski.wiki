## 📌 3. Instalación de FreePBX + Asterisk

## ✨ Guia Paso a Paso ✨

### 🔹 Usaremos la versión **16** de FreePBX y la **18** de Asterisk.

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXctArLokD198ZhfdwR2sktajW-v8MuRoVIgOUXHV6xmCd-urbR4k64bTgkNWRbjJSWcxbWPURzFbqpf_BoBBoDldpPlu3keLPn-syycJmxygrRxHTURFr-TqcP5b8Fy7-mG-AE-?key=JQ4KEYmUVidt_EEHC-eET94a){width=602 height=453}

### 🔹 Selección del entorno gráfico

Seleccionamos el entorno gráfico que mejor se adapte a nuestras especificaciones, en este caso **VGA**.
![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXe7SsvDMuwCmG9fXrTftZbDJ_A7UmuXb39ll-k8QZ0DBpU20TbK_3EjC1eamoirS4JpBc10MP27wFrJNNNRsyj_7K88lnCEoAr0sFkhoXnKD3Ck1ezy3L6rCgUTxn5-1or599Ji?key=JQ4KEYmUVidt_EEHC-eET94a){width=602 height=456}

### 🔹 Instalación automática

* Dejamos la instalación automática.
* Permitimos que instale todos los componentes y **reiniciamos la máquina**.

  ![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfWTx3bdbz7WnwLxRHMv1iVg9o59qO8QJWYWSloV9oyRZxzecQzAUlnvG1ps4II5JcZYrPx9aRsVepqoorm8IjmThlLhr1VcNLDZbzcR528ILvqDDsSoH7ly_euTWZrHq48ZTyi?key=JQ4KEYmUVidt_EEHC-eET94a){width=602 height=516}  

### 🔹 Configuración de red

Después del reinicio, al iniciar la máquina, veremos la **MAC** y la **IP por defecto**. Posteriormente, podremos cambiar la IP a la que necesitemos.

```plaintext
Usuario: root 
Contraseña: tarta123
```

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXc3fxDxG8l0KldN-J8jGaqhAWnukxIc3NwWu_EuYm2RtFb6Ww2JOGxxs0-7dPZE3UukSihBdI6JVCIys2EA-ZRWWIyUGwwc4OQ4xpNhD4ddQQck9uDP2pJpzNe1Rz90rpT8O7T4Ng?key=JQ4KEYmUVidt_EEHC-eET94a){width=602 height=453}

### 🔹 Acceso vía web

Ahora podemos acceder a la interfaz web utilizando la **IP asignada**.

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfhoWd3bB87BvKMEPJZ_AjYvVhWv6aQvZBQIt6mxq4aN0uuUpE9G_CrLPrnowgKFC3Oq7p1oYvNyiiV_b24jLa541PLh9Qbl93suwFZutdWAUjmi-gOagCsdsS-iZbJgt4WCwac?key=JQ4KEYmUVidt_EEHC-eET94a){width=602 height=312}

### 🔹 Especificación de credenciales

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfPP8Q5auO0SZBYUdLZZhXcCw-5DiaTDJhXwP4_n-Rh7Fx9_d_CnewqfynWkRaDy6H9hqrAtk2XwYnWh0Xn0raHwfy1OO-YGTyzIgLv6oZul1VHmP1QzmCAtFU6Y0pFVNY3w1ylNQ?key=JQ4KEYmUVidt_EEHC-eET94a)

Ingresamos el usuario y contraseña:

```plaintext
Usuario: tartuski  
Contraseña: Tarta123_
```

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXdkjyM42eB0_4H3G6J6XpuOcOLADgCeeidku4XSbDxrKZjQPJfzQCg8UDcovAe7jo6n8hDcqHb9q1hM3Qajb5G_tGRQNYYS0gnIdG3Q0xt2oJQDFcHL-PtRyf0H25XfVqXuCTFr?key=JQ4KEYmUVidt_EEHC-eET94a){width=602 height=463}
##  📞 Instalación de FreePBX + Asterisk en VirtualBox

FreePBX es una interfaz de administración basada en web para Asterisk, una de las soluciones más populares para implementar telefonía VoIP. En este caso, hemos realizado la instalación de **FreePBX + Asterisk** en **VirtualBox**, evaluando su funcionamiento en un entorno virtualizado y resolviendo problemas de compatibilidad con la ISO oficial.

📌 **Web de referencia:**
 🔗 [FreePBX Wiki Oficial](https://sangomakb.atlassian.net/wiki/spaces/FP/pages/13369425/FreePBX+16.0#ISO-Distro-Installation)

📌 **ISO utilizada:**
 🔗 [Descargar FreePBX Distro](https://downloads.freepbxdistro.org/ISO/)


##  📌 1. Configuración de la Máquina Virtual

Para instalar FreePBX en VirtualBox, configuramos la VM con los siguientes parámetros:

🔹 Requisitos de hardware recomendados

🖥 CPU: 2 núcleos o más

💾 RAM: 2 GB mínimo (4 GB recomendado)

💽 Disco: 20 GB de espacio libre

🌐 Red: Conexión a Internet para actualizaciones y configuración de extensiones
