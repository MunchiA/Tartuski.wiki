## 🛠 Instalación del Servidor RADIUS en Windows Server 2022

## 1\. Añadir NPS

Tendremos que añadir la característica si es que no la tenemos ya agregada.
Esta es “***Servicios de acceso y directivas de redes***”

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXco_6BWf0Fq8saY6Cn4hVmlpmgzUiVaPmKW6jFvpPeLDfiqmrGsVjON8iSxWhnxcI5wz1iYdq5fZCK89eD9-QBjwuPbSaSX6rSZCVurj_o_CZa6wTpGg4oiZJC6koz3B4z9x_eXpg?key=ABYD8sZADmcxyZvwIoMDfU4u)

Una vez instalada, accederemos a la herramienta **NPS**.

> | 🧠 **¿Qué es NPS?** |
> | --- |
> | **NPS** (Network Policy Server) es el servidor **RADIUS (Remote Authentication Dial-In User Service)** de Microsoft. Se utiliza para autenticar, autorizar y auditar el acceso a la red por parte de usuarios y dispositivos. Es común en entornos corporativos para controlar accesos a VPN, Wi-Fi y redes cableadas protegidas. |

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXcX4PUHd7WuuB4cCGqsMVE3fgO_MkGj1RZ5WocjX5hpMXp4ZF4pja-x1wQFo3H18t1aoP3Kq29pkHeg_KS200J-8dWKTNGWAAwxwXMmwlLzXNGHPybZqCfJ7s9imT1gL69FMBvkDg?key=ABYD8sZADmcxyZvwIoMDfU4u)

## 2\. Configurar Clientes y Servicios

En NPS, encontramos varios menús. Nos centraremos en **Clientes y Servicios** y **Directivas**.

Creamos una nueva entrada en *Clientes y Servicios*, usando el método **802.1X** y un nombre descriptivo

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfv3wxuSDwOYYtkCm0XOUP0j9SvbkVG_c_Xm3Blw619vgBujgcCjQhaa-3vJ_l3fgqEbgW0EzdVWx6dAC5Z_XYFpDGhUlZjstmgY4tWqvwl-3vhloV-n9F2bqgTGrvMVCQgI5wrIw?key=ABYD8sZADmcxyZvwIoMDfU4u)

Aquí añadimos los clientes que se conectarán al servidor RADIUS. Es **fundamental** introducir correctamente la IP o DNS del cliente, junto con la **clave compartida** que necesitaremos más adelante.

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfOP0ylIRvpP-9TtjavwOPQxz3WRMkN13nCfvTPmE-cg9GBlYep5-7n-5dYrFzQOAkV3PCiIzmfpHw_fIrE5knflKP-L9yK4wulAeyz6lVL3tc8DPZT2lekDz2WJG1R_azTnnxO?key=ABYD8sZADmcxyZvwIoMDfU4u)

## 3\. Método de autenticación: PEAP (EAP-MSCHAPv2)

Seleccionamos el método de autenticación **Microsoft EAP**.

Utilizamos **PEAP (EAP-MSCHAPv2)** porque ofrece un excelente equilibrio entre **seguridad**, **facilidad de implementación** y **compatibilidad** con múltiples dispositivos.

> PEAP permite autenticación usando credenciales de dominio (Active Directory) sin requerir certificados en los dispositivos cliente. Solo se necesita **un certificado en el servidor**, que crea un túnel seguro (TLS) para proteger las credenciales.

### Ventajas de PEAP:

* 🔐 **Seguro**: Cifra la información de autenticación.
* ⚙️ **Práctico**: No requiere certificados en los clientes.
* 🖥 **Compatible**: Funciona en Windows, Android, iOS, macOS, etc.

### 🔎 Comparativa con otros métodos EAP\*\*:\*\*

| **Método EAP** | **Certificado Cliente** | **Seguridad Alta** | **Gestión Sencilla** | **Recomendado para** |
| --- | --- | --- | --- | --- |
| **PEAP (MSCHAPv2)** | ❌ No | ✅ Sí | ✅ Sí | Empresas grandes y medianas |
| **EAP-TLS** | ✅ Sí | ✅✅ Muy alta | ❌ Compleja | Seguridad máxima, entornos regulados |
| **EAP-MD5** | ❌ No | ❌ Débil | ✅ | No recomendado |
| **EAP-TTLS** | ❌ No (o opcional) | ✅ | ✅ | No tan común en entornos Windows |

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXd9HAhwsIcznKwQiKREoACi43HXl3M8Aa5n5XQP4gQdDkWgiLKOYtTlsS134C-pOdjsgLGSUej1OsH_-YMKcOpkd7XuLnv-K4tXENIsjEiyXxLH0UNkap75dFjXZR3sro92mdfVGw?key=ABYD8sZADmcxyZvwIoMDfU4u)



## 4\. Configurar usuarios autorizados

Creamos un grupo en Active Directory con los usuarios que **sí podrán autenticarse** en la red Wi-Fi 5G.

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXcs42YPAX5Cq-utk8rnEWMAzkVRf0wq-Ol9HVXGMpuJ1f0_kEvxqDaVyCt-SSW2GZLlXWTQ6YP8JfXjRXJDRJb9GSGOFRNquviPDRgSrPGTQ7pX76SzIh-lEXe1JzTFk9eAH7q3WQ?key=ABYD8sZADmcxyZvwIoMDfU4u)

Añadimos los usuarios que querramos que utilicen dicho wifi

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfnxvi8GKir1Sa9MWaXgLxOL5x5fEtpAw8AC2whE4GBZUc522zsgWW0LQtw_icTianByVJYYxveudTjnTucPQobPOQxSlkl0ARmo5T9npDbhxCUwUYuPtbg1pFF2Et13jTlvKtaEQ?key=ABYD8sZADmcxyZvwIoMDfU4u)

Especificamos este grupo en las directivas del servidor NPS:

<p align="center">
  <img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXcc-C-qcW1X_m1XofCB0bDXVvQFJLAghL5TmB8XA1AP3sG4mf6EhKssvxdmDW2ze0G3PGD7lPTCtg3I4kSzDNq3JQhE68IXTl3cxanyRwhByrNnctkjH1y158EEkRqrhUKi2v6z?key=ABYD8sZADmcxyZvwIoMDfU4u" width="45%">
  <img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXdMOfBP7LA-mFN1GZRj2N3lG0GtJ_XO6uRaUKtdje3QmbkOuzrzQUJgPeO11d2c7IjznhZJSGdCGdOi07-h15TAiu0h8iEwlgvccTnFxHQuvKtF95qR02OPqKWHc9gXReEtU0TZ?key=ABYD8sZADmcxyZvwIoMDfU4u" width="45%">
</p>

## 5\. Crear certificado para el servidor

Como usamos PEAP, necesitamos un **certificado digital** en el servidor. Este único certificado nos permite añadir múltiples clientes.
![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfnSNpgNlP_LB95Olu-DVuoRaLukIZiL2wBrj8HEVd5KfjqlmI7N4-x3TM5yQRQZ5QsammEnfpWUl0YLbmKZW9PsXm5pQEayHWktKeEOntvKN8sazsPwSkZdqvRUUUHIpK1TYWhAg?key=ABYD8sZADmcxyZvwIoMDfU4u)

Para generar el certificado, debemos instalar la característica **Servicio de certificados de Active Directory**.

<p align="center">
  <img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXev6_af1BGPB0M18C9wIpFdi0uoSWK_STAk8HpQVgLu8bVIjnzkg7-WvoFaiUlQeCJRCJW8chUgq2FIP7SlEpDPzXUdhTaDI4k-Cwh2iqewOMCxvLuoOM_8H4ehUElwpQPOKcS0?key=ABYD8sZADmcxyZvwIoMDfU4u" width="45%">
  <img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXckmmFMrjAb6eu6GQhgaGu59ZQVQRIMmyLQ_XMPfp8iypANDDdcnlLFQtE-JezGSbG0row_eneCNbRgq9IKEN52DGg-ivfjME5aQewdmO0Hq2Q2W4lT6-iZASS3iNNe_2MCklrPTw?key=ABYD8sZADmcxyZvwIoMDfU4u" width="45%">
</p>

Agregamos la **Entidad de Certificación**, que es la que nos interesa.![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXeHC4L9jVnx72Sw1zVPaTFtr9KAnW1mt8NRoNYCKxM7vg4fNH9GLlI7KGJq2f4yOCjQc6hcxMe15b1_xS2RrntzrL_XEbQC87DWe2TCDQWMHXEhNBtXLUPB9WVW_lxnYHBM9m_k5g?key=ABYD8sZADmcxyZvwIoMDfU4u)

## 📒Administración de certificados desde la Consola MMC📒

Presionamos **Windows + R** y escribimos `mmc`. Esto abre la **Consola de administración de Microsoft** (Microsoft Management Console).

Desde aquí se pueden abrir varias herramientas administrativas como:

* **Usuarios y equipos de Active Directory** (`dsa.msc`)
* **Administrador de certificados** (`certmgr.msc`)
* **Editor de directivas de grupo** (`gpedit.msc`)
* **Servicios** (`services.msc`)
* **Visor de eventos** (`eventvwr.msc`)

En nuestro caso, nos interesa el complemento que administra los certificados:

![Abrir MMC](https://lh7-rt.googleusercontent.com/docsz/AD_4nXdL-_gEfPrYeAxfQOK3sGIOd163fIWsZF0tszgNXni6WqrpJ3zE9XYhGXO6-cXU7Cbkjl9IYwScx7r0NEfSHUq86Npgfs32WQnZ6mXZUufqQzBIoPj3RtFsaXBZwf_iC4EghDzD?key=ABYD8sZADmcxyZvwIoMDfU4u)

Añadimos el complemento de **certificados** seleccionando el equipo local:
<p align="center">
  <img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXc1_3TEXKsgV3I1IT3mhYqZeP00BRt_jaL4jUn55cH8rVFP8Bto8sL9sPrtW_Bjl1EzdBhizNfZFvygBttcCjlpgaYlbv91LKfiZ5JUblqe-NQMMdqCQpLLd12tgdM8sfrlc70Tpw?key=ABYD8sZADmcxyZvwIoMDfU4u" width="45%">
  <img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXcCiXDYY6cHsyl7zBqopVFFxV6qz-z5FxgojnW7b_MXlcjfhGM9d3hDVm25ZpXXsu75nstwRaUvycCF_-WFqbTGKLxd9ERvE_e2jmm6pfInAlpltlAvv8M-6AQcl8yWhvX2bGx8gg?key=ABYD8sZADmcxyZvwIoMDfU4u" width="45%">
</p>

Una vez abierto el árbol de certificados, procedemos a crear un nuevo certificado para RADIUS desde PowerShell con el siguiente comando:

```powershell
New-SelfSignedCertificate -DnsName "hostname.dominio.foo" `
-CertStoreLocation "cert:\LocalMachine\My" `
-KeyUsage DigitalSignature, KeyEncipherment `
-KeyLength 2048 `
-FriendlyName "Certificado RADIUS" `
-NotAfter (Get-Date).AddYears(1)
```

Este comando crea un certificado autofirmado válido por un año, con el nombre "Certificado RADIUS".



Por último, volvemos a la configuración del cliente que queremos agregar a nuestro servidor RADIUS, y esta vez el certificado aparecerá como opción válida para su uso:

### Configuración final del cliente RADIUS

![Configuración cliente RADIUS](https://lh7-rt.googleusercontent.com/docsz/AD_4nXdRJ4e8W5qy2R5MiqIBqBrunksAZVtFP2HvfiSef93_h7zMhTt4C2Qa87hpgL8LLRccnuJCNGgUEtOXCUPuma9DyFgNsqI8A_CQgWB4J2Ph2mEAuPj6VTzjQLOzwBmT9P-U8zis0Q?key=ABYD8sZADmcxyZvwIoMDfU4u)

> [!IMPORTANT]
> Configuracion AP [AP y RADIUS server](https://github.com/MunchiA/Tartuski/wiki/Instalaci%C3%B3n-de-FreePBX-y-Asterisk)
