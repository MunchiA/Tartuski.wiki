# Configuración AP

Dentro del **Access Point**, seguimos los siguientes pasos:

1. Ir a:
   `System Configuration` → `Security`.

2. Buscar el apartado de **RADIUS Server** y especificar nuestros datos:

   * **Server IP/DNS**: `192.168.40.200`
     (Este es el servidor Windows donde se aloja el RADIUS).
   * **Key-1**:
     Hace referencia a la **Clave compartida** o **Shared Key** que configuramos previamente en el servidor RADIUS.

   ![image](https://github.com/user-attachments/assets/8c6ec78b-e6b9-4eca-b0a1-0e0b2fc8fe1d)

3. Veremos que debajo está el **protocolo** que usamos anteriormente:
   `802.1`
   Este es el protocolo comúnmente usado para accesos a redes inalámbricas (wireless). En este modelo de AP, es el protocolo estándar.

4. A continuación, debemos especificar el **método PEAP** de Microsoft, y el **usuario administrador**, el cual utilizará también el certificado correspondiente.
   
   ![image](https://github.com/user-attachments/assets/75fa6e14-0f32-4557-81fb-a01780db03cf)

5. Por último, es importante especificar el tipo de **seguridad**:

   * **WPA Enterprise**.
   * **Client Filter**: `RADIUS`.

   ![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfs1QZ6fl6Kw8-Czj_eVo1g6MFuxG5zW8WakzGGRiLoIUY_EicTP3TveKW7h2K9Zc9o-4SHEzM1tHApVSVKsOP10SP8SGq2FhO0v546Fuq66xXCz9oq1skisZ7s-zoz5K3J4DAR?key=ABYD8sZADmcxyZvwIoMDfU4u)