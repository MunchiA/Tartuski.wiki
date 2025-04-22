> [!TIP]
> Cuando conectemos el Access Point y accedamos vía web, se iniciará el asistente de configuración inicial. A continuación, se detallan los pasos que hemos realizado:

## **1. Firmware Upgrade**
* En esta sección se nos informa del firmware actualmente instalado y se ofrece la posibilidad de actualizarlo en caso de que haya una versión más reciente.

![image](https://github.com/user-attachments/assets/7528c8d3-8a6d-4c5f-a20a-d831f48dfb4e)

## **2. Restore Configuration**
* Si contamos con una copia de seguridad, aquí podremos restaurarla para recuperar una configuración anterior.

![image](https://github.com/user-attachments/assets/bdd512a6-10a2-4672-acc2-1f3f08238737)

## **3. Configure Device - IP Address**
* En esta sección elegimos el método mediante el cual el AP obtiene su dirección IP. En nuestro caso, seleccionamos **DHCP**.

![image](https://github.com/user-attachments/assets/a5acd857-20dc-4cd0-aed0-53ae977ff696)

## **4. Single Point Setup – Set a Cluster**
* Aquí podemos decidir si queremos establecer un clúster con otros puntos de acceso. En nuestro caso, no configuramos esta opción, ya que no usaremos Single Point Setup.

![image](https://github.com/user-attachments/assets/bb01e23a-c5dc-4d3a-ac3c-41fd603bccb5)

## **5. Configure Device – Set System Date and Time**
* Configuramos la zona horaria. En nuestro caso, seleccionamos **UTC+1 (España)**.

![image](https://github.com/user-attachments/assets/c88c2538-5ff8-4b14-9d89-a6807269dbc1)

## **6. Configure Device – Set Password**
* En esta parte establecemos las credenciales de acceso al AP. Es fundamental definir un usuario y contraseña seguros.

![image](https://github.com/user-attachments/assets/27d20220-a401-4064-9968-65aae5be0aeb)

## **7. Configure Radio 1 – Name Your Wireless Network**
* Asignamos el **nombre (SSID)** de la red inalámbrica en la banda de **2.4GHz**.

![image](https://github.com/user-attachments/assets/c5357a97-da76-4000-83c4-5905ae108c1c)

## **8. Configure Radio 1 – Secure Your Wireless Network**
* Establecemos la contraseña para la red **2.4GHz**, asegurando el acceso mediante cifrado WPA2 o superior.

![image](https://github.com/user-attachments/assets/fb6bf06d-6dcf-49ab-bc4e-eac763dbc708)

## **9. Configure Radio 1 – Assign the VLAN ID for Your Wireless Network**
* Indicamos la **VLAN ID** correspondiente para los clientes que se conecten a esta red. Esto permite la correcta asignación de direcciones mediante DHCP y segmentación del tráfico.

![image](https://github.com/user-attachments/assets/6fb38ce1-d10a-4154-970e-8f8b9870597f)

## **10. Configure Radio 2 – Name Your Wireless Network**
* Repetimos los pasos anteriores, pero esta vez para la red de **5GHz**:
  * Asignamos el nombre de la red
  * Establecemos la contraseña
  * Indicamos la VLAN correspondiente

![image](https://github.com/user-attachments/assets/e89f9410-e3ab-4e3a-b647-f968d60a7471)
![image](https://github.com/user-attachments/assets/55e19c44-5324-4b34-a8c1-07d88b15bc47)
![image](https://github.com/user-attachments/assets/882378ea-4294-48eb-b479-7a625cd05edd)
![image](https://github.com/user-attachments/assets/c94e5d55-a897-4d00-90bc-567edcbead1e)

## **11. Enable Captive Portal – Create Your Guest Network**
* Aquí configuramos una red para invitados con un **portal cautivo**, permitiendo acceso controlado y aislado del resto de la red.

![image](https://github.com/user-attachments/assets/8156d580-c8fa-44c8-b846-340fd887ba63)

## **12. Summary – Confirm Your Settings**
* Finalmente, se nos presenta un **resumen** de toda la configuración realizada. Al hacer clic en **Submit**, el sistema aplicará los cambios y reiniciará el punto de acceso si es necesario.

![image](https://github.com/user-attachments/assets/5595a4aa-c7ba-44b7-ac82-d35b6ac2f5bb)
![image](https://github.com/user-attachments/assets/ee0a77ab-47f0-4909-a871-e4e8a55e878d)
