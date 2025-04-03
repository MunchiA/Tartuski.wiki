# Configuración inicial
A la hora de configurar Ansible lo que tenemos que hacer es instalarlo dentro de un subsistema Ubuntu (WSL) de la siguiente forma:

## **Descargar ansible:**
```bash
sudo apt update
sudo apt install ansible
```
## **Descargar Paramiko y python:**

`sudo apt install python3-paramiko`
## **Entrar a todas las ip ssh para guardar la clave:**

`ssh -o KexAlgorithms=diffie-hellman-group14-sha1 -o HostKeyAlgorithms=+ssh-rsa -o StrictHostKeyChecking=no admin@192.168.99.1`

Una vez hemos instalado y hecho ssh a todos los switches crearemos una carpeta, en nuestro caso hemos la hemos llamado Ansible, dentro de la carpeta crearemos el primer fichero inventory.yml.
**Inventory** es donde tendremos los switches con su ip, user y password, etc…

Cuando ya tenemos creado inventory pasaremos a dividir los 4 switches en **Distribucion/Core y Access** (CD1-CD2, A1-A2) y crearemos 2 ficheros, Access.yml y Core-Distribucion.yml
**Access.yml** es donde pondremos los comandos que ejecutaremos en A1 y A2.
**Core-Distribucion** es donde pondremos los comandos que ejecutaremos en CD1 y CD2.

### A continuación tendréis links donde estará todo lo que hay en estos ficheros.

* [Inventario](https://github.com/MunchiA/Tartuski/wiki/Inventario)
* [Acceso](https://github.com/MunchiA/Tartuski/wiki/Acceso)
* [Core & Distribución](https://github.com/MunchiA/Tartuski/wiki/Core-&-Distribuci%C3%B3n)

> [!CAUTION]
> Es necesario tener un archivo **.env** en el cual se indique el usuario y contraseña  
> `ansible_user: usuario`  
> `ansible_password: password`

