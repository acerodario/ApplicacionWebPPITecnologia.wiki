# 🏗️ Scaffolding del Proyecto

El proyecto fue generado utilizando **Django**, que automáticamente crea una estructura básica de archivos.  
Sobre esa base, se agregaron carpetas y archivos personalizados para organizar la aplicación.

---

## 📂 Estructura de Carpetas

```plaintext
ApplicacionWebPPITecnologia/
│── core/                      # Configuración principal del proyecto
│   ├── __init__.py
│   ├── asgi.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
│
│── solvo/                     # Aplicación principal
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── forms.py
│   ├── models.py
│   ├── tests.py
│   ├── urls.py
│   └── views.py
│
│── static/                    # Archivos estáticos (recursos frontend)
│   ├── images/
│   ├── js/
│   └── themes/
│
│── templates/                 # Archivos HTML (interfaz de usuario)
│
│── venv/                      # Entorno virtual de Python
│
│── db.sqlite3                 # Base de datos SQLite
│── manage.py                  # Script principal de Django
│── .gitignore
│── README.md
