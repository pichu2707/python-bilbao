# Información de la web de Python Bilbao

Utilizaremos `uv` para la creacíon del entorno de trabajo.

## Dependencias:

1. Paquetes de Google:

- `google-api-python-client`
- `google-auth`
- `google-auth-oauthlib`
- `google-auth-httplib2`

2. ICS:

- ics (`ics.py`)

3. Registro y login

- `django-allauth`: lo usaremos porque nos permite el login social sin depender de Firebase:
  - Resuelve el OAuth end-to-end dentro de Django
  - Gestiona cuentas, emails, linkgin de proveedores, etc
  - No necesitamos crear "puentes" de tokens

4. Sincronización asíncrona

- Redis
- Celery

5. Blog

- `django-ckeditor-5`

## Arquitectura de carpetas:

- `core/` -> Home, quienes somos, legales...
- `blog/`
- `accounts/`
- `events/`

## Cambios en el setting a tener en cuenta:

Tenemos que poner la zona horaria española para un buen funcionamiento del calendario y que no haya problemas para ver en que hora y cuando es cada evento (serán local en su mayoría con lo que no habría problemas en conexiónes o posibles diferencias horarias.)

```python
# settings.py
TIME_ZONE = "Europe/Madrid"
USE_TZ = True

GCAL_CALENDAR_ID = "TU_CALENDAR_ID_CENTRAL"
GCAL_CREDENTIALS_PATH = "/ruta/segura/credentials.json"
GCAL_TOKEN_PATH = "/ruta/segura/token.json"
```

creado por [JaviLazaro](https://www.javilazaro.es)
