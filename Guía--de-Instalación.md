# 🚀 Guía Completa de Instalación

Esta guía te llevará paso a paso para instalar y configurar el proyecto **AplicacionWebPPITecnologia** en tu máquina local.

## 📋 Requisitos del Sistema

Antes de comenzar, asegúrate de tener instalado:

### **Requisitos Obligatorios:**
- **Python 3.13.7 o superior** - [[Descargar aquí](https://www.python.org/downloads/)](https://www.python.org/downloads/)
- **Git** - [[Descargar aquí](https://git-scm.com/downloads)](https://git-scm.com/downloads)
- **pip** (viene incluido con Python)

### **Herramientas Recomendadas:**
- **Visual Studio Code** - Editor de código
- **Git Bash** (Windows) - Terminal mejorado
- **Postman** - Para probar APIs (opcional)

### **Verificar Instalación:**
```bash
# Verificar Python
python --version
# Debe mostrar: Python 3.13.7 o superior

# Verificar pip
pip --version

# Verificar Git
git --version
```

---

## 📥 Descarga del Proyecto

### **1. Clonar el repositorio:**
```bash
git clone https://github.com/acerodario/AplicacionWebPPITecnologia.git
```

### **2. Navegar al directorio del proyecto Django:**
```bash
# Primero ir a la carpeta principal
cd AplicacionWebPPITecnologia

# Luego entrar a la carpeta del proyecto Django
cd Solvo
```

### **3. Verificar contenido:**
```bash
# Ver archivos del proyecto Django
dir  # Debe mostrar manage.py y carpetas del proyecto
```

---

## 🖥️ Configuración en VS Code (Desarrollo)

### **¿Por qué usar VS Code y entorno virtual?**
Un entorno virtual te permite:
- ✅ Aislar las dependencias del proyecto
- ✅ Evitar conflictos con otros proyectos Python
- ✅ Mantener versiones específicas de librerías
- ✅ Trabajar cómodamente con terminal integrada

### **Pasos desde VS Code:**

### **1. Abrir la terminal integrada de VS Code:**
```
Presionar: Ctrl + ñ
O ir a: Ver → Terminal
```

### **2. Navegar a la carpeta del proyecto Django:**
```bash
# Ruta completa de tu proyecto:
cd C:\Users\USER\Desktop\AplicacionWebPPITecnologia\Solvo

# Verificar que estás en la carpeta correcta
dir  # Debe mostrar manage.py y carpetas como venv, templates, etc.
```

```

### **3. Activar el entorno virtual:**
```bash
# En Windows PowerShell (recomendado para evitar restricciones)
.\venv\Scripts\activate.bat

# Verificar activación (debe aparecer (venv) al inicio)
# Ejemplo: (venv) PS C:\Users\USER\Desktop\proyecto>
```

### **⚠️ Notas importantes para Windows:**
- **Usar siempre `activate.bat`** en PowerShell para evitar errores de política de ejecución
- Si `Activate.ps1` falla, usa el archivo `.bat`
- El entorno debe estar activo antes de instalar dependencias

---

## 📦 Instalación de Dependencias

### **4. Instalar dependencias del proyecto:**

**Si existe requirements.txt:**
```bash
pip install -r requirements.txt
```

**Si NO existe requirements.txt (o instalación manual):**
```bash
pip install django
```

### **⚠️ Mensaje común de pip:**
- Si pip muestra mensajes sobre instalación en ruta de usuario (warnings), está bien
- **Importante**: Asegúrate de que el venv esté activado antes de instalar
- Las dependencias deben ir al entorno virtual, no al sistema

### **Verificar instalación:**
```bash
pip list
# Debe mostrar Django y otras dependencias
```

---

## ⚙️ Configuración y Ejecución del Proyecto

### **5. Aplicar migraciones de la base de datos:**
```bash
python manage.py migrate
```

**Mensaje común que puedes ver:**
```
You have X unapplied migration(s). Your project may not work properly until you apply the migrations...
```
**Solución**: Simplemente ejecuta `python manage.py migrate` para solucionarlo.

### **6. Levantar el servidor de desarrollo:**
```bash
python manage.py runserver
```

**Deberías ver algo como:**
```
Watching for file changes with StatReloader
Performing system checks...

System check identified no issues (0 silenced).
Django version 4.x.x, using settings 'proyecto.settings'
Starting development server at http://127.0.0.1:8000/
Quit the server with CTRL-BREAK.
```

### **7. Abrir la aplicación en el navegador:**
- **Aplicación principal**: http://127.0.0.1:8000/
- Debe cargar correctamente sin errores

### **8. (Opcional) Crear usuario administrador:**
**Abrir una nueva terminal** (Ctrl + Shift + ` en VS Code) y ejecutar:
```bash
# Activar entorno virtual en la nueva terminal
.\venv\Scripts\activate.bat

# Crear superusuario
python manage.py createsuperuser

# Seguir las instrucciones para crear usuario y contraseña
```

**Acceder al panel admin:**
- http://127.0.0.1:8000/admin/

### **⚠️ Nota importante sobre el servidor:**
- El servidor `runserver` es **SOLO para desarrollo**
- **NO usar en producción**
- Para detener el servidor: `Ctrl + C` en la terminal

---

## 🛠️ Comandos Útiles de Django

### **Gestión del Proyecto:**
```bash
# Ver todas las opciones disponibles
python manage.py help

# Crear nueva aplicación
python manage.py startapp nombre_app

# Verificar problemas del proyecto
python manage.py check

# Ejecutar shell interactivo de Django
python manage.py shell
```

### **Base de Datos:**
```bash
# Crear migraciones para cambios específicos
python manage.py makemigrations nombre_app

# Ver SQL de las migraciones
python manage.py sqlmigrate nombre_app numero_migracion

# Revertir migraciones
python manage.py migrate nombre_app numero_migracion
```

### **Desarrollo:**
```bash
# Ejecutar tests
python manage.py test

# Cargar datos de prueba (si existen fixtures)
python manage.py loaddata datos.json

# Crear backup de datos
python manage.py dumpdata > backup.json
```

---

## 🔧 Solución de Problemas Comunes en VS Code

### **Error: "No se puede ejecutar scripts" (PowerShell)**
```bash
# Usar activate.bat en lugar de activate.ps1
.\venv\Scripts\activate.bat

# NO uses: .\venv\Scripts\Activate.ps1
```

### **Error: "django-admin not found"**
```bash
# Asegúrate de tener el entorno virtual activado
.\venv\Scripts\activate.bat

# Verifica que Django esté instalado
pip list | findstr Django
```

### **Error: "No module named 'django'"**
```bash
# Verifica que el entorno virtual esté activado
# Debe aparecer (venv) al inicio de la línea

# Si no está activado:
.\venv\Scripts\activate.bat

# Instalar Django
pip install django
```

### **Error: "You have X unapplied migration(s)"**
```bash
# Simplemente ejecuta las migraciones
python manage.py migrate
```

### **Error: "Port already in use" (Puerto ocupado)**
```bash
# Usar puerto diferente
python manage.py runserver 8001

# O detener procesos en puerto 8000
netstat -ano | findstr :8000
# Encontrar el PID y terminarlo en Task Manager
```

### **Terminal no reconoce comandos Python**
```bash
# Verifica que Python esté en PATH
python --version

# Si no funciona, usar:
py --version

# O usar py en lugar de python:
py manage.py runserver
```

### **Warnings de pip sobre rutas de usuario**
- **Es normal** mientras el entorno virtual esté activado
- **Verifica** que aparezca `(venv)` al inicio de la línea
- Las dependencias se instalan correctamente en el entorno virtual

---

## 📚 Próximos Pasos

Una vez instalado correctamente:

1. **[[Ver Arquitectura del Proyecto](https://claude.ai/chat/Arquitectura)](./Arquitectura)**
2. **[[Entender el Scaffolding](https://claude.ai/chat/Scaffolding)](./Scaffolding)**
3. **[[Configurar para Deployment](https://claude.ai/chat/Deployment)](./Deployment)**
4. **[[Desarrollo y Testing](https://claude.ai/chat/Testing)](./Testing)**

---


---

## 📞 ¿Necesitas Ayuda?

Si tienes problemas con la instalación:

1. **Revisa esta guía** desde el principio
2. **Verifica los requisitos** del sistema


**¡Ya tienes todo listo para desarrollar! 🎉**