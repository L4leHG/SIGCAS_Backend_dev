# Manual de Instalación y Despliegue - Sistema de Catastro y Registro

## 📋 Descripción del Proyecto

Este proyecto es un sistema integral de catastro y registro que incluye:

- **Backend**: API REST desarrollada en Django con Django REST Framework
- **Frontend**: Aplicación React con Vite y Tailwind CSS
- **Base de Datos**: PostgreSQL con extensión PostGIS para datos geoespaciales
- **Servidor de Mapas**: GeoServer para servicios de mapas
- **Contenedores**: Docker y Docker Compose para el despliegue

## 🛠️ Requisitos Previos

### Software Requerido

- **Docker**: Versión 20.10 o superior
- **Docker Compose**: Versión 2.0 o superior
- **Git**: Para clonar el repositorio
- **Node.js**: Versión 18 o superior (para desarrollo frontend)
- **Python**: Versión 3.11 o superior (para desarrollo backend)

### Recursos del Sistema

- **RAM**: Mínimo 8GB, recomendado 16GB
- **Almacenamiento**: Mínimo 20GB de espacio libre
- **CPU**: Mínimo 4 cores

## 🚀 Instalación y Despliegue

### 1. Clonar el Repositorio

```bash
git clone <URL_DEL_REPOSITORIO>
cd django_catastro_registro
```

### 2. Configuración de Variables de Entorno

#### Backend (.env)
Crear el archivo `backend.env` en la raíz del proyecto:

```env
# Backend Configuration
SECRET_KEY='tu-clave-secreta-aqui'
DEBUG=True
POSTGRES_DB=db
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres
DATABASE_HOST=db
DATABASE_PORT=5432
CORS_ALLOWED_ORIGINS=http://localhost:8085,http://127.0.0.1:8085
ALLOWED_HOSTS=backend,localhost,127.0.0.1
```

#### Frontend (.env)
Crear el archivo `frontend/frontend.env`:

```env
# Frontend Configuration
REACT_APP_API_ENDPOINT="http://localhost:8500"
```

### 3. Despliegue con Docker Compose

#### Opción A: Despliegue Completo (Recomendado)

```bash
# Construir y levantar todos los servicios
docker-compose up --build -d

# Verificar que todos los servicios estén corriendo
docker-compose ps
```

#### Opción B: Despliegue por Servicios

```bash
# 1. Levantar solo la base de datos
docker-compose up -d db

# 2. Esperar a que la base de datos esté lista y levantar el backend
docker-compose up -d backend

# 3. Levantar GeoServer
docker-compose up -d geoserver

# 4. Levantar el frontend (si está configurado en Docker)
docker-compose up -d frontend
```

### 4. Configuración Inicial de la Base de Datos

```bash
# Acceder al contenedor del backend
docker exec -it backend_registro bash

# Ejecutar migraciones
python manage.py makemigrations
python manage.py migrate

# Crear superusuario
python manage.py createsuperuser

# Salir del contenedor
exit
```

### 5. Configuración de GeoServer

1. Acceder a GeoServer: `http://localhost:8082`
2. Credenciales por defecto:
   - Usuario: `admin`
   - Contraseña: `geoserver`

3. Configurar el workspace y datastore para PostGIS:
   - Workspace: `cartografia`
   - Datastore: `cartografia_general`
   - Host: `db`
   - Puerto: `5432`
   - Base de datos: `db`
   - Usuario: `postgres`
   - Contraseña: `postgres`

## 🔧 Desarrollo Local

### Backend (Django)

```bash
# Navegar al directorio del backend
cd backend/app

# Crear entorno virtual
python -m venv venv

# Activar entorno virtual
# Windows:
venv\Scripts\activate
# Linux/Mac:
source venv/bin/activate

# Instalar dependencias
pip install -r requirements.txt

# Configurar variables de entorno
cp ../../backend.env .env

# Ejecutar migraciones
python manage.py makemigrations
python manage.py migrate

# Crear superusuario
python manage.py createsuperuser

# Ejecutar servidor de desarrollo
python manage.py runserver 0.0.0.0:8500
```

### Frontend (React)

```bash
# Navegar al directorio del frontend
cd frontend

# Instalar dependencias
npm install

# Configurar variables de entorno
cp frontend.env .env

# Ejecutar servidor de desarrollo
npm run dev
```

## 📊 Servicios y Puertos

| Servicio | Puerto | URL | Descripción |
|----------|--------|-----|-------------|
| Backend (Django) | 8500 | http://localhost:8500 | API REST |
| Frontend (React) | 8085 | http://localhost:8085 | Interfaz de usuario |
| GeoServer | 8082 | http://localhost:8082 | Servidor de mapas |
| PostgreSQL | 5500 | localhost:5500 | Base de datos |

## 🗄️ Estructura de la Base de Datos

### Aplicaciones Django

- **catastro**: Gestión de predios y catastro
- **login**: Autenticación y autorización
- **users**: Gestión de usuarios
- **utils**: Utilidades y funciones comunes

### Extensiones PostGIS

El proyecto utiliza las siguientes extensiones de PostGIS:
- `postgis`: Funcionalidades geoespaciales básicas
- `postgis_topology`: Topología espacial
- `postgis_raster`: Datos raster

## 🔒 Configuración de Seguridad

### Variables de Entorno Críticas

```env

SECRET_KEY='django-insecure-lh3rq)18_)e*8=h+(ow&avu+6&vuqg^o$8f2f9)eez-a(&)0nh'
DEBUG=False
CORS_ALLOWED_ORIGINS=http://localhost:8085,http://127.0.0.1:8085
ALLOWED_HOSTS=backend,localhost,127.0.0.1 

### Configuración de CORS

```python
# settings.py
CORS_ALLOWED_ORIGINS = [
    "http://104.251.216.35:5173",
    "http://104.251.216.35:5173",
]

CORS_ALLOW_CREDENTIALS = True
```

## 🚀 Despliegue en Producción

### 1. Configuración de Producción

```bash
# Crear archivo de configuración de producción
cp backend.env 

### 2. Docker Compose para Producción

```yaml
# docker-compose.prod.yml
version: '3.8'
services:
  db:
    image: postgis/postgis:16-3.5-alpine
    environment:
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    restart: always

  backend:
    build: ./backend/app
    environment:
      - DEBUG=False
    env_file:
      - ./backend.prod.env
    depends_on:
      - db
    restart: always

  geoserver:
    image: kartoza/geoserver:2.21.0
    environment:
      - GEOSERVER_ADMIN_PASSWORD=${GEOSERVER_PASSWORD}
    volumes:
      - geoserver_data:/opt/geoserver_data
    restart: always

volumes:
  postgres_data:
  geoserver_data:
```

### 3. Comandos de Despliegue

```bash
# Desplegar en producción
docker-compose -f docker-compose.yml up -d

# Verificar logs
docker-compose -f docker-compose.yml logs -f

# Hacer backup de la base de datos
docker exec db_registro pg_dump -U postgres db > backup.sql
```

## 🔧 Mantenimiento

### Comandos Útiles

```bash
# Ver logs de todos los servicios
docker-compose logs -f

# Ver logs de un servicio específico
docker-compose logs -f backend

# Reiniciar un servicio
docker-compose restart backend

# Parar todos los servicios
docker-compose down

# Parar y eliminar volúmenes
docker-compose down -v

# Actualizar imágenes
docker-compose pull
docker-compose up -d
```

### Backup y Restauración

```bash
# Backup de la base de datos
docker exec db_registro pg_dump -U postgres db > backup_$(date +%Y%m%d_%H%M%S).sql

# Restaurar base de datos
docker exec -i db_registro pg_restore -c -v -U postgres -W -h localhost -d db < 20250723_db.dump


# Backup de archivos de GeoServer
tar -czf geoserver_backup_$(date +%Y%m%d_%H%M%S).tar.gz geoserver-data/
```

## 🐛 Solución de Problemas

### Problemas Comunes

#### 1. Error de Conexión a la Base de Datos
```bash
# Verificar que PostgreSQL esté corriendo
docker-compose ps db

# Verificar logs de la base de datos
docker-compose logs db

# Reiniciar el servicio de base de datos
docker-compose restart db
```

#### 2. Error de CORS en el Frontend
- Verificar que `CORS_ALLOWED_ORIGINS` incluya la URL del frontend
- Asegurar que `CORS_ALLOW_CREDENTIALS = True`

#### 3. GeoServer no Accesible
```bash
# Verificar que GeoServer esté corriendo
docker-compose ps geoserver

# Verificar logs de GeoServer
docker-compose logs geoserver

# Reiniciar GeoServer
docker-compose restart geoserver
```

#### 4. Problemas de Memoria
```bash
# Aumentar memoria compartida para PostgreSQL
# En docker-compose.yml:
shm_size: '4g'
```

### Logs y Debugging

```bash
# Ver logs en tiempo real
docker-compose logs -f

# Ver logs de un servicio específico
docker-compose logs -f backend

# Acceder al contenedor del backend
docker exec -it backend_registro bash

# Verificar estado de los servicios
docker-compose ps
```

## 📚 Recursos Adicionales

### Documentación Oficial
- [Django Documentation](https://docs.djangoproject.com/)
- [Django REST Framework](https://www.django-rest-framework.org/)
- [PostGIS Documentation](https://postgis.net/documentation/)
- [GeoServer Documentation](https://docs.geoserver.org/)
- [Docker Documentation](https://docs.docker.com/)

### Comandos Útiles de Django

```bash
# Crear migraciones
python manage.py makemigrations

# Aplicar migraciones
python manage.py migrate

# Crear superusuario
python manage.py createsuperuser

# Shell de Django
python manage.py shell

# Recolectar archivos estáticos
python manage.py collectstatic

# Verificar configuración
python manage.py check
```

## 📞 Soporte

Para reportar problemas o solicitar soporte:

1. Revisar la sección de solución de problemas
2. Verificar los logs del sistema
3. Consultar la documentación oficial
4. Crear un issue en el repositorio del proyecto

---
