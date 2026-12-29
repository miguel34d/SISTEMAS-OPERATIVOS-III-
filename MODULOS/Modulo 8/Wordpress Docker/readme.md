# Práctica 3: WordPress y MySQL con Docker Compose

![Estudiante](https://img.shields.io/badge/Estudiante-Miguel%20Ram%C3%ADrez%20Meli-blue?style=flat-square&labelColor=gray)
![Matrícula](https://img.shields.io/badge/Matr%C3%ADcula-2025--1367-blue?style=flat-square&labelColor=gray)
![Materia](https://img.shields.io/badge/Materia-Sistemas%20Operativos%20III-orangered?style=flat-square&labelColor=gray)
![Profesor](https://img.shields.io/badge/Profesor-Adrian%20Alcantara-orangered?style=flat-square&labelColor=gray)
![Institución](https://img.shields.io/badge/Instituci%C3%B3n-ITLA-lightgrey?style=flat-square&labelColor=gray)
![Estado](https://img.shields.io/badge/Estado-Funcional%2C%20t%C3%ADtulo%20del%20sitio%20sin%20matr%C3%ADcula-yellow?style=flat-square&labelColor=gray)

## Objetivo

Desplegar WordPress y MySQL como dos contenedores definidos en un solo archivo de Docker Compose.

## Topología

![Topología](topologia.png)

| Contenedor en dc01 (10.13.67.11) | Imagen | Puerto | Volumen |
|---|---|---|---|
| wordpress_app | wordpress:latest | 8080 a 80 | wordpress_data |
| wordpress_db | mysql:8.4 | 3306 interno, sin publicar | db_data |

## Parte 1: Preparación

### 1. Detener los contenedores anteriores

```bash
sudo docker stop apache portainer portainer_agent
```
![01_detener_anteriores](capturas/01_detener_anteriores.png)

Se detuvieron los contenedores de las prácticas anteriores.  
Docker confirmó los tres nombres.

### 2. Instalar Docker Compose

```bash
sudo apt update
sudo apt install docker-compose-v2 -y
```
![02_compose_instalado](capturas/02_compose_instalado.png)

Se pidió instalar el paquete de Compose.  
Ya estaba instalado en su versión más reciente.

### 3. Comprobar versiones y puerto

```bash
docker --version
docker compose version
sudo ss -tulpn | grep ':8080 '
```
![03_version_docker](capturas/03_version_docker.png)

Se consultó la versión de Docker.  
El servidor tiene la 29.1.3.

![04_version_compose](capturas/04_version_compose.png)

Se consultó la versión de Compose.  
Respondió la 2.40.3.

![05_puerto_libre](capturas/05_puerto_libre.png)

Se buscó un servicio en el puerto 8080.  
Sin salida, por lo tanto estaba libre.

## Parte 2: Proyecto

### 4. Crear la carpeta y los archivos

```bash
mkdir ~/wordpress-docker
cd ~/wordpress-docker
nano .env
nano docker-compose.yml
```
![06_carpeta_proyecto](capturas/06_carpeta_proyecto.png)

Se creó la carpeta del proyecto.  
Dentro se editaron .env y docker-compose.yml.

Sin captura del contenido de .env porque guarda las contraseñas.

### 5. Revisar docker-compose.yml

```bash
cat docker-compose.yml
```
![07_docker_compose_yml](capturas/07_docker_compose_yml.png)

El archivo define los servicios db y wordpress.  
Las contraseñas se leen de variables de .env.

## Parte 3: Despliegue

### 6. Levantar los contenedores

```bash
sudo docker compose up -d
```
![08_compose_up](capturas/08_compose_up.png)

Se descargaron las dos imágenes.  
Se crearon la red, los volúmenes y los contenedores.

### 7. Comprobar el estado

```bash
sudo docker ps -a
```
![09_contenedores_activos](capturas/09_contenedores_activos.png)

wordpress_app y wordpress_db están Up.  
Solo WordPress publica un puerto, el 8080.

Nota: portainer y portainer_agent aparecen Up aunque se detuvieron en el paso 1. Tienen --restart=always; lo más probable es que Docker se reiniciara, pero no se comprobó. No usan el puerto 8080.

### 8. Entrar a WordPress

Se abre http://10.13.67.11:8080, se completa la instalación y se crea el usuario.

Sin captura de la pantalla de instalación porque no se tomó en ese momento.

![10_panel_wordpress](capturas/10_panel_wordpress.png)

Se entró al panel con el usuario admin.  
WordPress responde en la IP del servidor, puerto 8080.

Nota: el título del sitio quedó como Miguel, sin apellidos ni matrícula, y no se capturó la página pública.

## Parte 4: Detener

### 9. Detener WordPress y MySQL

```bash
sudo docker stop wordpress_app wordpress_db
sudo docker ps -a
```
![11_detener_wordpress](capturas/11_detener_wordpress.png)

Se detuvieron los dos contenedores.  
Ambos aparecen Exited (0).

## Problemas encontrados

No hubo errores durante el despliegue.

## Conclusión

Con un archivo de Compose y un comando quedaron creados WordPress, MySQL, su red y sus volúmenes. La base de datos no se expone fuera de Docker y las contraseñas quedaron fuera del YAML.

## Estructura de la entrega

```text
readme.md
guia.md
topologia.png
capturas/
```
