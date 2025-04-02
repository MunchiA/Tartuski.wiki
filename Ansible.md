# ⚙️ Documentación sobre Ansible: Automatización de Infraestructura

Ansible es una herramienta de automatización de código abierto que permite gestionar la configuración de sistemas, la implementación de aplicaciones y la orquestación de tareas de TI de manera sencilla y eficiente. Utiliza un enfoque sin agentes y un lenguaje basado en YAML para definir tareas y configuraciones.

A continuación, exploraremos los recursos más importantes para entender, configurar e implementar Ansible, con ejemplos visuales y videos explicativos.

---

## 📌 1. Biblioteca de Documentación de Ansible

La [Documentación Oficial de Ansible](https://docs.ansible.com/) es un recurso fundamental donde se encuentran guías, tutoriales y referencias sobre módulos y roles de Ansible.

### 🔹 **Ejemplo: Guía de Introducción a Ansible**

Dentro de esta biblioteca, una de las secciones más importantes es la guía de introducción, que cubre:

* Instalación de Ansible en diferentes plataformas.
* Uso de archivos de inventario.
* Creación y ejecución de Playbooks.
* Administración de configuraciones con Roles y Colecciones.

🔎 En este ejemplo, se muestra un Playbook de Ansible que instala y configura un servidor web en Linux.

📺 **Video: Introducción a Ansible #1 - Curso de Ansible**


[![Introducción a Ansible #1](https://img.youtube.com/vi/aYfqoh1PhBk/0.jpg)](https://www.youtube.com/watch?v=aYfqoh1PhBk)


🔗 *[Ver en YouTube](https://www.youtube.com/watch?v=aYfqoh1PhBk)*

---

## 📌 2. Instalación y Configuración de Ansible

Para comenzar a usar Ansible, primero debemos instalarlo en nuestro sistema. Ansible es compatible con Linux y macOS de forma nativa, y en Windows se puede ejecutar a través de WSL (Subsistema de Windows para Linux).

### 🔹 **Requisitos previos**

Antes de instalar Ansible, es recomendable actualizar los paquetes del sistema y asegurarse de tener acceso a una cuenta con privilegios de administrador.

### 🔹 **Ejemplo: Instalación en Ubuntu**

```bash
sudo apt update
sudo apt install ansible -y
```


📺 **Video: Cómo instalar Ansible en Linux**


[![Instalación de Ansible](https://img.youtube.com/vi/-Q4T9wLsvOQ/0.jpg)](https://www.youtube.com/watch?v=-Q4T9wLsvOQ)


🔗 *[Ver en YouTube](https://www.youtube.com/watch?v=-Q4T9wLsvOQ)*

---

## 📌 3. Uso de Playbooks en Ansible

Los Playbooks de Ansible son archivos escritos en YAML que definen una serie de tareas a ejecutar en los servidores administrados. Son el núcleo de la automatización en Ansible y permiten gestionar configuraciones, desplegar aplicaciones y ejecutar comandos de manera estructurada.

Un Playbook consta de los siguientes elementos clave:

* **hosts**: Define en qué servidores se ejecutarán las tareas.
* **become**: Indica si las tareas deben ejecutarse con privilegios de superusuario.
* **tasks**: Lista de acciones a ejecutar en los servidores.

### 🔹 **Ejemplo: Playbook para instalar Nginx**

```yaml
- name: Instalar y habilitar Nginx
  hosts: servidores_web
  become: yes
  tasks:
    - name: Instalar Nginx
      apt:
        name: nginx
        state: present
    - name: Iniciar Nginx
      service:
        name: nginx
        state: started
```

📺 **Video: Uso de Playbooks en Ansible**


[![Uso de Playbooks](https://img.youtube.com/vi/goe8C4qKdBE/0.jpg)](https://www.youtube.com/watch?v=goe8C4qKdBE)


🔗 *[Ver en YouTube](https://www.youtube.com/watch?v=goe8C4qKdBE)*

---

## 📌 4. Biblioteca de Módulos de Ansible

Ansible cuenta con una gran cantidad de módulos para administrar servidores, redes y aplicaciones.

### 🔹 **Algunos módulos esenciales:**

* **apt/yum**: Instalación de paquetes.
* **service**: Administración de servicios.
* **copy/template**: Copia de archivos y plantillas.
* **user**: Administración de usuarios.

📺 **Video: Explicación de Módulos en Ansible**


[![Módulos en Ansible](https://img.youtube.com/vi/IGUw53Bdb4M/0.jpg)](https://www.youtube.com/watch?v=IGUw53Bdb4M)


🔗 *[Ver en YouTube](https://www.youtube.com/watch?v=IGUw53Bdb4M)*

---

## 🏁 Conclusión

Ansible es una herramienta poderosa para la automatización de infraestructura, ofreciendo una administración eficiente y escalable de servidores y aplicaciones.

✅ **Beneficios de Ansible:**

* Automatización sin agentes y fácil de usar.
* Gran cantidad de módulos para diferentes tareas.
* Compatible con múltiples sistemas y servicios en la nube.
* Simplifica la gestión de configuraciones y despliegues.

🛠 **Más información en:**
🔗 [Sitio oficial de Ansible](https://www.ansible.com/)
🔗 [Documentación de Ansible](https://docs.ansible.com/)
🔗 [Repositorio en GitHub](https://github.com/ansible/ansible)