Hemos desarrollado una página web utilizando Flask como framework backend, desplegada en un servidor con Nginx para la gestión de peticiones web. La autenticación de usuarios se realiza mediante integración con Azure Entra ID, permitiendo el inicio de sesión con cuentas corporativas del Directorio Activo sincronizado.

El sitio web está orientado a ofrecer servicios IT, incluyendo:

- Help Desk y soporte técnico.

- Telefonía VoIP, basada en soluciones Asterisk.

- Firewall y ciberseguridad, con experiencia en soluciones como Fortinet.

- Instalación y configuración de redes LAN, incluyendo diseño físico y lógico.

Este proyecto demuestra la capacidad de integrar servicios web modernos con autenticación corporativa y ofrecer una plataforma centralizada para servicios IT.

A continuación mostraremos algunos funciones que utiliza la página web.

```python
# Configurar OAuth con Azure AD
oauth = OAuth(app)
azure = oauth.register(
    name='azure',
    client_id=client_id,
    client_secret=client_secret,
    api_base_url='https://graph.microsoft.com/v1.0/',
    authorize_url=f"https://login.microsoftonline.com/{tenant_id}/oauth2/v2.0/authorize",
    access_token_url=f"https://login.microsoftonline.com/{tenant_id}/oauth2/v2.0/token",
    jwks_uri=f"https://login.microsoftonline.com/{tenant_id}/discovery/v2.0/keys",
    client_kwargs={'scope': 'openid profile email User.Read'},
)
```

Las variables de entorno las guardamos en un .env para mayor protección
```python
# Cargar variables de entorno
load_dotenv()
client_id = os.getenv('AZURE_AD_CLIENT_ID')
tenant_id = os.getenv('AZURE_AD_TENANT_ID')
client_secret = os.getenv('AZURE_AD_CLIENT_SECRET')
```

> [!NOTE]
> Despliegue de la [página web](https://github.com/MunchiA/TartuskiWeb)