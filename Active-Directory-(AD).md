> [!CAUTION]
>[Copias de Seguridad](https://github.com/MunchiA/Tartuski/wiki/Copias-de-seguridad-S3-AWS)

> [!TIP]
>[Perfiles móviles](https://github.com/MunchiA/Tartuski/wiki/Perfiles-m%C3%B3viles)

# 📘 Documentación de Instalación de Active Directory

1. 🧱 Agregar el rol de servidor de Active Directory

   * Accede al Administrador del Servidor 🖥️.
   * Selecciona Agregar roles y características ➕.
   * En la lista de roles, selecciona Servicio de Dominio de Active Directory (AD DS) 🗂️.
   * Asegúrate de agregar las características recomendadas y necesarias por Windows ⚙️✅.

   ![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfoyOV030VkWR-MkIch1s-UIxSkYjLvLB5x_JV-tXIEvrJfRkIe-fuAnZB6n2aWIsswfQB5leNVNg8bdABSXmLY1lxv-KiKHi6sCreYbcWI1cRFc27oFhFnEei8H9sM3Mx--0mmaw?key=elq4ZnI5Y62Uhl3q6xUzZW20)

2. 🧐 Revisar el resumen de instalación

   * Revisa el resumen de instalación para verificar que todos los datos y configuraciones sean correctos 📋.
   * Si todo está bien, haz clic en Instalar 🚀.

   ![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXeKb_DpvFIWSFmpLlWLaJhiGheMAs7K0LqkhhdImLar5Q-HWGvaOGQur8benpttVNOOkMlXO0naNYh7mG4ghiUiBg6O0h1bxkoZm_OA-1MKF8r9EPcyiBEyLGZo0IFBJ9nfmtblgQ?key=elq4ZnI5Y62Uhl3q6xUzZW20)

3. 🌲 Configurar el nuevo bosque de Active Directory

   * Selecciona la opción para crear un nuevo bosque y configúralo como raíz 🌳.
   * Elige el nivel funcional del bosque y dominio. En este caso, selecciona Windows Server 2016 🪟🛠️.

   ![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXc1lt6nATWn-fTbc9ScOKsDoZl6swdMsfD82hUpC_yMUoKI-9cEi5gDeMmCLPjtD7nYaJSHt6KaSvzaiZnVxYh5yg2DMKg1lKRCOTakCMDgei7N5hMr_CNY6RpMsER6QxXfw3Q9yw?key=elq4ZnI5Y62Uhl3q6xUzZW20)

4. 🔐 Configurar la contraseña del administrador

   * Define una contraseña segura para el Administrador del dominio que vas a crear 🔑🧑‍💼.

   ![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfr0bMyFXwI8ENGmrgZfUmN2sar9Byb56mZZrOpPdrBtpOubj427qGTOkrC_O1LYjAzuqFNcVwpYeLjMB5itHTOwYUe5FpgFv-d9l4OSSi9n3UC5IRPR4Gs98rvZTBZ4ndTPpWDCg?key=elq4ZnI5Y62Uhl3q6xUzZW20)

5. 🔄 Instalar y reiniciar el servidor

   * Inicia la instalación ⚙️.
   * El servidor se reiniciará automáticamente una vez que la instalación termine 🔁💻.

   ![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXd4vWIhv6JUd9-oHwvIt6lnkp9QP1ey8DBam4eENWmAROnvX2MIgOQWfRLkNvtoIyL3t4-pZF6ybrpRxQWNhrGRzuSs6OUKHnY2zaetB2WmOJWq4VV2ubQLppqK22BTqP5lI9GKEQ?key=elq4ZnI5Y62Uhl3q6xUzZW20)

6. 📡 Verificar el estado del servicio de Active Directory

   * Después del reinicio, verifica el estado del servicio Active Directory 📊.
   * Accede a la Consola de Administración de Active Directory para confirmar que el dominio esté activo y funcionando correctamente ✅.

   ![](image.png)![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXcOYDYwpaeREWp1P9XOe2yV-pAsTs8DPmHZqPN4U2W6sAIrq2QVlFCsE4l288mbjf8nQ1EAFm56n2fuJbuCe4xPlWFTzkR8TONYViJT8wYP_qm7tYfh21B0GNTq-DOOVtWLFMLuCw?key=elq4ZnI5Y62Uhl3q6xUzZW20)

---

Con estos pasos, habrás configurado con éxito un nuevo dominio de Active Directory en tu servidor con Windows Server. 🎉🖥️👑