# Práctica 3: WordPress y MySQL con Docker Compose

![Estudiante](https://img.shields.io/badge/Estudiante-Miguel%20Ram%C3%ADrez%20Meli-blue?style=flat-square&labelColor=gray)
![Matrícula](https://img.shields.io/badge/Matr%C3%ADcula-2025--1367-blue?style=flat-square&labelColor=gray)
![Materia](https://img.shields.io/badge/Materia-Sistemas%20Operativos%20III-orangered?style=flat-square&labelColor=gray)
![Profesor](https://img.shields.io/badge/Profesor-Adrian%20Alcantara-orangered?style=flat-square&labelColor=gray)
![Institución](https://img.shields.io/badge/Instituci%C3%B3n-ITLA-lightgrey?style=flat-square&labelColor=gray)

## Objetivo

Desplegar WordPress y MySQL como dos contenedores definidos en un solo archivo de Docker Compose.

## Datos usados en la guía

| Dato | Valor |
|---|---|
| Servidor | dc01, 10.13.67.11 |
| Carpeta | ~/wordpress-docker |
| URL | http://10.13.67.11:8080 |
| Base de datos | wordpress |
| Usuario de la base | wpuser |
| Contraseñas | CONTRASEÑA_DB y CONTRASEÑA_ROOT |

## Requisitos

Ubuntu Server 22.04 con Docker instalado, acceso sudo, internet y el puerto 8080 libre.

## Pasos

### 1. Instalar Compose

```bash
sudo apt update
sudo apt install docker-compose-v2 -y
docker compose version
sudo ss -tulpn | grep ':8080 '
```
Resultado esperado: se muestra la versión y el último comando no devuelve nada.

### 2. Crear el proyecto y las contraseñas

```bash
mkdir -p ~/wordpress-docker
cd ~/wordpress-docker
nano .env
```
Contenido, con contraseñas propias de letras y números:

```text
DB_PASSWORD=CONTRASEÑA_DB
DB_ROOT_PASSWORD=CONTRASEÑA_ROOT
```
El archivo .env es secreto: no lo captures ni lo subas a un repositorio. Protégelo:

```bash
chmod 600 .env
echo .env >> .gitignore
```

### 3. Crear el archivo de Compose

```bash
nano docker-compose.yml
```

```yaml
services:
  db:
    image: mysql:8.4
    container_name: wordpress_db
    restart: always
    environment:
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wpuser
      MYSQL_PASSWORD: ${DB_PASSWORD}
      MYSQL_ROOT_PASSWORD: ${DB_ROOT_PASSWORD}
    volumes:
      - db_data:/var/lib/mysql

  wordpress:
    image: wordpress:latest
    container_name: wordpress_app
    restart: always
    ports:
      - "8080:80"
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: wpuser
      WORDPRESS_DB_PASSWORD: ${DB_PASSWORD}
      WORDPRESS_DB_NAME: wordpress
    volumes:
      - wordpress_data:/var/www/html

volumes:
  db_data:
  wordpress_data:
```

Respeta los espacios. Comprueba la sintaxis:

```bash
sudo docker compose config --quiet
```
Resultado esperado: sin salida.

### 4. Levantar

```bash
sudo docker compose up -d
sudo docker compose ps
```
Resultado esperado: los dos contenedores en Up.

### 5. Instalar WordPress

Abre http://10.13.67.11:8080. Elige el idioma, escribe como título tu nombre y matrícula, crea el usuario con una contraseña fuerte y entra al panel.

Si ya instalaste, cambia el título en Ajustes, Generales, Título del sitio, y guarda.

### 6. Detener

```bash
cd ~/wordpress-docker
sudo docker compose stop
sudo docker compose ps -a
```
Resultado esperado: ambos en Exited. Los datos se conservan.

## Comandos útiles

| Comando (dentro de ~/wordpress-docker) | Uso |
|---|---|
| sudo docker compose ps -a | Ver estado |
| sudo docker compose logs wordpress | Registros de WordPress |
| sudo docker compose logs db | Registros de MySQL |
| sudo docker compose start | Iniciar |
| sudo docker compose stop | Detener |
| sudo docker compose down | Borrar contenedores y red, conserva datos |

Aviso: sudo docker compose down -v borra también los volúmenes, con la base de datos y el sitio. No se puede deshacer.

## Problemas comunes

| Síntoma | Causa | Solución |
|---|---|---|
| Error al conectar con la base de datos | MySQL todavía está iniciando | Esperar un minuto y recargar |
| El error persiste | Contraseña de .env cambiada después del primer arranque | Volver a la contraseña original |
| port is already allocated | El 8080 está ocupado | Cambiar a "8081:80" |
| Error de sintaxis YAML | Espacios mal alineados | Revisar con docker compose config |

## En caso de reinicio

Con restart: always, los dos contenedores vuelven a arrancar cuando se reinicia la máquina o Docker, aunque los hayas detenido a mano.

```bash
cd ~/wordpress-docker
sudo docker compose ps -a
sudo docker compose start
```

Para que no arranquen solos:

```bash
sudo docker update --restart=no wordpress_app wordpress_db
```
Si luego ejecutas docker compose up -d, puede volver a aplicarse lo que diga el archivo.
