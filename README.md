
# Proyecto Django: python-bilbao

Este proyecto es una aplicación web desarrollada con Django, estructurada para gestionar diferentes módulos como blog, usuarios, eventos, contacto y funcionalidades core.

## Estructura del proyecto

```
python-bilbao/
├── db.sqlite3
├── main.py
├── manage.py
├── pyproject.toml
├── README.md
└── webBilbao/
   ├── __init__.py
   ├── asgi.py
   ├── db.sqlite3
   ├── urls.py
   ├── wsgi.py
   ├── apps/
   │   ├── blog/
   │   ├── contact/
   │   ├── core/
   │   ├── events/
   │   └── users/
   └── settings/
      ├── __init__.py
      ├── base.py
      ├── local.py
      └── prod.py
```

## Aplicaciones incluidas
- **blog**: Gestión de publicaciones y artículos.
- **users**: Gestión de usuarios y autenticación.
- **core**: Funcionalidades principales y utilidades comunes.
- **contact**: Formulario y gestión de contactos.
- **events**: Gestión de eventos.

## Configuración de apps
Las apps están incluidas en `INSTALLED_APPS` usando el path completo, por ejemplo:
```
'webBilbao.apps.blog',
'webBilbao.apps.users',
...
```

## Ejecución del servidor
1. Activa el entorno virtual:
  ```bash
  source .venv/bin/activate
  ```
2. Ejecuta el servidor de desarrollo:
  ```bash
  python manage.py runserver
  ```

## Notas
- Si mueves la carpeta `apps` fuera de `webBilbao`, deberás actualizar los paths en `INSTALLED_APPS`.
- El proyecto utiliza Django y una base de datos SQLite por defecto.

---

Si necesitas ayuda para modificar la estructura o tienes dudas sobre la configuración, ¡no dudes en preguntar!


## Cambios en el setting a tener en cuenta

Recuerda poner la zona horaria española para un buen funcionamiento del calendario:

```python
# settings.py
TIME_ZONE = "Europe/Madrid"
USE_TZ = True

GCAL_CALENDAR_ID = "TU_CALENDAR_ID_CENTRAL"
GCAL_CREDENTIALS_PATH = "/ruta/segura/credentials.json"
GCAL_TOKEN_PATH = "/ruta/segura/token.json"
```

## Arquitectuira final
```
mi_proyecto/
│
├── manage.py
├── requirements.txt
│
├── config/                 # Configuración global del proyecto
│   ├── __init__.py
│   ├── settings/
│   │   ├── base.py
│   │   ├── dev.py
│   │   └── prod.py
│   ├── urls.py
│   ├── wsgi.py
│   └── asgi.py
│
├── apps/
│   ├── core/               # Home, quiénes somos, legales
│   ├── users/              # Registro, login, perfil
│   ├── blog/               # Blog
│   ├── events/             # Eventos y calendario
│   ├── contact/            # Formulario contacto
│
├── templates/
│   ├── base.html
│   └── includes/
│
├── static/
│
└── media/
```

## Modelos en futuro.
### app core
```python
class Page(models.Model):
    title = models.CharField(max_length=200)
    slug = models.SlugField(unique=True)
    content = models.TextField()
    is_published = models.BooleanField(default=True)
```

## App User:
🔹 2.2 App: users
Responsable de:
Registro
Login
Logout
Perfil de usuario
Control de permisos
Modelo de usuario
Recomendación profesional:
➡️ Crear un Custom User Model desde el inicio, aunque sea simple.
```python
from django.contrib.auth.models import AbstractUser

class User(AbstractUser):
    is_verified = models.BooleanField(default=False)
```

**En settings tendremos**
```python
AUTH_USER_MODEL = 'users.User'
```

Roles
Django ya permite:
* is_staff → acceso a admin
* is_superuser → superadmin
No necesitas crear roles adicionales si solo habrá:
* usuarios normales
* administradores
creado por [JaviLazaro](https://www.javilazaro.es) contacto en [hola@javilazaro.es](mailto:hola@javilazaro.es)

## App Blog
Responsable de:
* Listado de posts
* Detalle de post
* Categorías (opcional)
* Imágenes destacadas

```python
class Category(models.Model):
    name = models.CharField(max_length=100)
    slug = models.SlugField(unique=True)

class Post(models.Model):
    title = models.CharField(max_length=200)
    slug = models.SlugField(unique=True)
    author = models.ForeignKey(settings.AUTH_USER_MODEL, on_delete=models.CASCADE)
    content = models.TextField()
    featured_image = models.ImageField(upload_to='blog/')
    category = models.ForeignKey(Category, on_delete=models.SET_NULL, null=True)
    created_at = models.DateTimeField(auto_now_add=True)
    is_published = models.BooleanField(default=True)
```

La configuración de las URL será:
```python
/blog/
/blog/<slug>/
```

 ### App events
 🔹 2.4 App: events

Responsable de:
* Calendario
* Creación de eventos (solo admin)
* Página individual del evento
* Galería de fotos posterior

```python
class Event(models.Model):
    title = models.CharField(max_length=200)
    slug = models.SlugField(unique=True)
    description = models.TextField()
    start_date = models.DateTimeField()
    end_date = models.DateTimeField()
    location = models.CharField(max_length=255)
    cover_image = models.ImageField(upload_to='events/')
    is_published = models.BooleanField(default=True)
```

La galería para las imágenes asociadas será
```python
class EventImage(models.Model):
    event = models.ForeignKey(Event, related_name='images', on_delete=models.CASCADE)
    image = models.ImageField(upload_to='events/gallery/')
```

### Permisos de views
```python
from django.contrib.auth.decorators import user_passes_test

def admin_required(user):
    return user.is_staff

@user_passes_test(admin_required)
def create_event(request):
    ...
```

### App Contact
Responsable de:
* Formulario de contacto
* Envío de email
* Guardado opcional en base de datos

```python
class ContactMessage(models.Model):
    name = models.CharField(max_length=150)
    email = models.EmailField()
    message = models.TextField()
    created_at = models.DateTimeField(auto_now_add=True)
```

## Templates
```
templates/
│
├── base.html
├── includes/
│   ├── navbar.html
│   └── footer.html
│
├── core/
├── blog/
├── events/
├── users/
└── contact/
```

`base.html` contendrá:
* header
* navbar
* bloque content
* footer

## URLs globales
```python
urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('apps.core.urls')),
    path('blog/', include('apps.blog.urls')),
    path('eventos/', include('apps.events.urls')),
    path('contacto/', include('apps.contact.urls')),
    path('usuarios/', include('apps.users.urls')),
]
```

## Gestión de los medios
```python
MEDIA_URL = '/media/'
MEDIA_ROOT = BASE_DIR / 'media'
```

## Seguridad mínima obligatoria
CSRF activado
SECURE_SSL_REDIRECT = True en producción
Cookies seguras
Validación de formularios
django-cleanup para eliminar imágenes borradas
Configurar LOGIN_REDIRECT_URL

## Escalabilidad futura

Esta arquitectura permite:
Añadir comentarios al blog
Añadir sistema de inscripción a eventos
Añadir panel privado de usuario
Convertir en SaaS más adelante
Integrar API futura sin reestructurar dominio

## Resumen Arquitectónico
Arquitectura basada en:
🔹 Separación por dominios (apps independientes)
🔹 Custom User desde el inicio
🔹 Control de permisos vía Django Auth
🔹 Templates organizados por app
🔹 Media separado de estáticos
🔹 Settings por entorno