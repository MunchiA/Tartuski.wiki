## Perfiles móviles

Para la gestión de perfiles móviles, crearemos un apartado en el servidor de datos que ya tenemos creado.  
*![image](https://github.com/user-attachments/assets/b004c075-c8d7-4672-a2c4-c3d056d0aff4)*

Para que los usuarios tengan permisos sobre sus propias carpetas y para que puedan crearlas otros usuarios (por ejemplo, administradores), creamos el grupo **COMUN**, el cual se asigna a los usuarios con perfiles móviles.  
*
![image](https://github.com/user-attachments/assets/0d78dbfc-f9d2-4b2c-a139-d597cd27510a) 
![image](https://github.com/user-attachments/assets/636b590c-b094-4558-9613-9609d388dce7)
*

Con las carpetas compartidas y sus permisos bien gestionados, podemos añadir en el perfil de cada usuario su ruta personalizada.  
(Si ya tienes muchos usuarios creados, puedes automatizar esto con un script de PowerShell).

De lo contrario, lo estableceremos manualmente en el siguiente apartado:  
*![image](https://github.com/user-attachments/assets/6bc1a012-8ce0-4de7-9bdd-8b6d947c1603)*

Probamos con un usuario para verificar que funciona correctamente.

![image](https://github.com/user-attachments/assets/da3c1347-2e0f-4f94-bad3-96655f9fdeb2)

> [!CAUTION]
> Es posible que la carpeta no aparezca al iniciar sesión, ya que los cambios se guardan **al cerrar la sesión**.  
> Notarás que el PC tarda un poco más en apagarse por este motivo.