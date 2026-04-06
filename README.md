# Proyecto Django - ISPC

Trabajo práctico de Programación II de la Tecnicatura en Desarrollo Web y Aplicaciones Móviles (ISPC).

## Descripción
En este proyecto desarrollé una API REST utilizando Django y Django REST Framework, siguiendo el material de estudio.

La API permite gestionar usuarios y roles, donde cada usuario está asociado a un rol (relación uno a muchos).

Se utilizó SQLite como base de datos, manteniendo la configuración por defecto de Django.

## Tecnologías utilizadas
- Python
- Django
- Django REST Framework
- SQLite

## Ejecución del proyecto
1. Crear y activar un entorno virtual
2. Instalar dependencias:
   pip install django djangorestframework
3. Ejecutar migraciones:
   python manage.py migrate
4. Iniciar servidor:
   python manage.py runserver

## Endpoints disponibles
- /api/users
- /api/roles

Los endpoints pueden probarse usando la Browsable API de Django REST Framework.
