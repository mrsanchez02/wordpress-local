# WordPress con MariaDB - Docker Compose

Este proyecto contiene una configuración completa de WordPress con MariaDB usando Docker Compose para desarrollo local.

## 📖 Cómo funciona este proyecto

Este entorno utiliza **contenedores Docker** para crear un stack completo de WordPress que incluye:

1. **Contenedor MariaDB**: Actúa como servidor de base de datos
2. **Contenedor WordPress**: Servidor web Apache con PHP y WordPress
3. **Contenedor phpMyAdmin**: Interfaz web para administrar la base de datos
4. **Red Docker personalizada**: Permite comunicación segura entre contenedores
5. **Volúmenes persistentes**: Garantizan que los datos no se pierdan

### Arquitectura del sistema

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   WordPress     │    │    MariaDB      │    │   phpMyAdmin    │
│   Puerto: 8080  │───▶│   Puerto: 3306  │◀───│   Puerto: 8081  │
│                 │    │                 │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         └───────────────────────┼───────────────────────┘
                                 │
                    ┌─────────────────┐
                    │ Red Docker:     │
                    │wordpress_network│
                    └─────────────────┘
```

## 🚀 Servicios incluidos

- **MariaDB 10.11**: Base de datos
- **WordPress 6.4**: CMS con Apache
- **phpMyAdmin 5.2**: Administrador de base de datos (opcional)

## 📋 Requisitos previos

- Docker Desktop instalado
- Docker Compose disponible

## 🛠️ Instrucciones de uso

### 1. Iniciar los servicios
```powershell
docker-compose up -d
```

### 2. Verificar que los contenedores estén ejecutándose
```powershell
docker-compose ps
```

### 3. Acceder a los servicios

- **WordPress**: http://localhost:8080
- **phpMyAdmin**: http://localhost:8081
- **MariaDB**: localhost:3306

### 4. Credenciales de acceso

#### Base de datos MariaDB:
- **Host**: localhost:3306
- **Usuario root**: root
- **Contraseña root**: rootpassword123
- **Base de datos**: wordpress
- **Usuario WordPress**: wpuser
- **Contraseña WordPress**: wppassword123

#### phpMyAdmin:
- **URL**: http://localhost:8081
- **Usuario**: root
- **Contraseña**: rootpassword123

## 🗂️ Estructura de directorios

```
wordpress-local-fm/
├── docker-compose.yml    # Configuración de servicios
├── .env                  # Variables de entorno
├── wp-content/          # Contenido de WordPress (se crea automáticamente)
└── README.md            # Este archivo
```

## 🔧 Comandos útiles

### Parar todos los servicios
```powershell
docker-compose down
```

### Parar y eliminar volúmenes (⚠️ Elimina todos los datos)
```powershell
docker-compose down -v
```

### Ver logs de un servicio específico
```powershell
docker-compose logs wordpress
docker-compose logs db
docker-compose logs phpmyadmin
```

### Reiniciar un servicio específico
```powershell
docker-compose restart wordpress
```

### Ejecutar comandos dentro del contenedor de WordPress
```powershell
docker-compose exec wordpress bash
```

### Hacer backup de la base de datos
```powershell
docker-compose exec db mysqldump -u root -prootpassword123 wordpress > backup.sql
```

## 🎯 Configuración de WordPress

Al acceder por primera vez a http://localhost:8080, WordPress te pedirá:

1. **Idioma**: Selecciona tu idioma preferido
2. **Información del sitio**:
   - Título del sitio
   - Nombre de usuario del administrador
   - Contraseña del administrador
   - Correo electrónico

## 🔒 Seguridad

**⚠️ IMPORTANTE**: Las credenciales en este ejemplo son para desarrollo local. 
Para producción, cambia todas las contraseñas en el archivo `.env`.

## 🐛 Solución de problemas

### Puerto ya en uso
Si el puerto 8080 está ocupado, cambia el puerto en `docker-compose.yml`:
```yaml
ports:
  - "8081:80"  # Cambia 8080 por otro puerto disponible
```

### Problemas de permisos
En Windows, asegúrate de que Docker Desktop esté ejecutándose como administrador.

### Contenedor no inicia
Verifica los logs:
```powershell
docker-compose logs [nombre-del-servicio]
```

## 📁 Volúmenes y persistencia

Los datos se guardan en volúmenes de Docker:
- `db_data`: Datos de MariaDB
- `wordpress_data`: Archivos de WordPress
- `./wp-content`: Contenido de WordPress (plugins, themes, uploads)

Esto asegura que los datos persistan aunque elimines los contenedores.

## 🔍 Explicación técnica detallada

### Docker Compose y orquestación

El archivo `docker-compose.yml` define tres servicios que trabajan juntos:

#### 1. Servicio de Base de Datos (MariaDB)
- **Imagen**: `mariadb:10.11`
- **Función**: Almacena todos los datos de WordPress
- **Configuración**:
  - Base de datos: `wordpress`
  - Usuario específico: `wpuser`
  - Puerto expuesto: 3306
  - Volumen persistente: `db_data`

#### 2. Servicio WordPress
- **Imagen**: `wordpress:6.4-apache`
- **Función**: Servidor web con PHP y WordPress
- **Configuración**:
  - Se conecta automáticamente a MariaDB
  - Puerto expuesto: 8080 (mapea al 80 interno)
  - Volúmenes: datos principales + contenido compartido

#### 3. Servicio phpMyAdmin
- **Imagen**: `phpmyadmin/phpmyadmin:5.2`
- **Función**: Interface web para administrar la base de datos
- **Puerto expuesto**: 8081

### Red de contenedores

Todos los contenedores están conectados a una red personalizada (`wordpress_network`), lo que permite:
- Comunicación segura entre servicios
- Resolución de nombres (ej: `db:3306`)
- Aislamiento del tráfico externo

### Variables de entorno

El archivo `.env` contiene configuraciones sensibles:
- Credenciales de base de datos
- Configuración de conexión WordPress
- Puertos de acceso

## 🚀 Flujo de trabajo típico

### Desarrollo diario
```powershell
# Iniciar entorno
docker-compose up -d

# Verificar estado
docker-compose ps

# Ver logs si hay problemas
docker-compose logs wordpress

# Trabajar en http://localhost:8080

# Parar al finalizar
docker-compose down
```

### Gestión de datos
```powershell
# Backup completo
docker-compose exec db mysqldump -u root -prootpassword123 wordpress > backup_$(Get-Date -Format "yyyyMMdd_HHmmss").sql

# Restaurar backup
docker-compose exec -i db mysql -u root -prootpassword123 wordpress < backup.sql

# Limpiar todo (⚠️ elimina datos)
docker-compose down -v
docker system prune -f
```

## 🔧 Personalización avanzada

### Cambiar versiones
Modifica las imágenes en `docker-compose.yml`:
```yaml
db:
  image: mariadb:11.0  # Versión más nueva
wordpress:
  image: wordpress:6.4-php8.2-apache  # PHP específico
```

### Agregar servicios adicionales
Ejemplo para agregar Redis (caché):
```yaml
redis:
  image: redis:7-alpine
  container_name: wordpress_redis
  restart: unless-stopped
  networks:
    - wordpress_network
```

### Configuración de PHP personalizada
Crea `php.ini` y móntalo:
```yaml
wordpress:
  volumes:
    - ./php.ini:/usr/local/etc/php/conf.d/custom.ini
```

## 🎯 Casos de uso comunes

### Desarrollo de plugins/themes
1. Coloca tus archivos en `wp-content/plugins/` o `wp-content/themes/`
2. Se sincronizan automáticamente con el contenedor
3. Los cambios se reflejan inmediatamente

### Testing de múltiples versiones
```powershell
# WordPress 6.3
docker-compose exec wordpress wp core update --version=6.3

# Volver a 6.4
docker-compose exec wordpress wp core update --version=6.4
```

### Importar sitio existente
1. Coloca archivos WordPress en `wp-content/`
2. Importa base de datos via phpMyAdmin
3. Ajusta `wp-config.php` si es necesario

## 📊 Monitoreo y logs

### Ver logs en tiempo real
```powershell
# Todos los servicios
docker-compose logs -f

# Servicio específico
docker-compose logs -f wordpress

# Últimas 50 líneas
docker-compose logs --tail=50 db
```

### Información del sistema
```powershell
# Uso de recursos
docker stats

# Información de volúmenes
docker volume ls
docker volume inspect wordpress-local-fm_db_data

# Información de red
docker network inspect wordpress-local-fm_wordpress_network
```

## 🛠️ Mantenimiento

### Actualizaciones
```powershell
# Actualizar imágenes
docker-compose pull

# Recrear contenedores con nuevas imágenes
docker-compose up -d --force-recreate
```

### Limpieza periódica
```powershell
# Eliminar contenedores parados
docker container prune -f

# Eliminar imágenes no utilizadas
docker image prune -f

# Limpieza completa del sistema
docker system prune -a -f
```

---

## 📝 Notas importantes

- Este entorno está configurado para **desarrollo local únicamente**
- Para producción, cambia todas las credenciales por defecto
- Los datos persisten mientras no uses `docker-compose down -v`
- El directorio `wp-content` se sincroniza con tu sistema local
