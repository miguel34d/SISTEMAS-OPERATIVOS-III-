# Práctica 2: Administración de contenedores con Portainer

![Estudiante](https://img.shields.io/badge/Estudiante-Miguel%20Ram%C3%ADrez%20Meli-blue?style=flat-square&labelColor=gray)
![Matrícula](https://img.shields.io/badge/Matr%C3%ADcula-2025--1367-blue?style=flat-square&labelColor=gray)
![Materia](https://img.shields.io/badge/Materia-Sistemas%20Operativos%20III-orangered?style=flat-square&labelColor=gray)
![Profesor](https://img.shields.io/badge/Profesor-Adrian%20Alcantara-orangered?style=flat-square&labelColor=gray)
![Institución](https://img.shields.io/badge/Instituci%C3%B3n-ITLA-lightgrey?style=flat-square&labelColor=gray)

## Objetivo

Instalar Portainer, conectar el servidor por medio del agente, detener NGINX desde la interfaz y publicar la misma página con Apache.

## Datos usados en la guía

| Dato | Valor |
|---|---|
| Servidor | 10.13.67.11 |
| Portainer | https://10.13.67.11:9443, usuario admin |
| Agente | 10.13.67.11:9001 |
| Página | /home/website/index.html |
| Contraseña | CONTRASEÑA_PORTAINER |

## Requisitos

- Docker instalado, puertos 8000, 8889, 9001 y 9443 libres.
- El contenedor nginx y /home/website de la práctica anterior.
- El token y la contraseña son secretos: no los captures ni los subas a un repositorio.

## Pasos

### 1. Portainer

```bash
sudo docker pull portainer/portainer-ce:lts
sudo docker volume create portainer_data
sudo docker run -d -p 8000:8000 -p 9443:9443 --name portainer --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer-ce:lts
sudo docker ps
```
Resultado esperado: portainer Up.

### 2. Administrador

```bash
sudo docker logs portainer 2>&1 | grep setup_token
```
Abre https://10.13.67.11:9443, acepta el certificado, pega el token y crea admin con 12 caracteres o más. Hazlo en los primeros 5 minutos; si vence:

```bash
sudo docker restart portainer
```
### 3. Agente y entorno

Add Environments, Docker Standalone, Start Wizard, Agent. Usa el comando que muestre tu versión, con sudo. El de esta práctica:

```bash
sudo docker run -d -p 9001:9001 --name portainer_agent --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v /var/lib/docker/volumes:/var/lib/docker/volumes -v /:/host portainer/agent:2.45.6
```
Name dc01, URL 10.13.67.11:9001, Connect. Resultado esperado: dc01 Up.

### 4. Detener NGINX

```bash
sudo docker start nginx
```
En Portainer: dc01, Containers, nginx, Stop.

```bash
sudo docker ps -a
```
Resultado esperado: nginx Exited.

### 5. Apache

Containers, Add container:

| Campo | Valor |
|---|---|
| Name | apache |
| Image | httpd:latest |
| Port mapping | host 8889, contenedor 80, TCP |
| Volumes, container | /usr/local/apache2/htdocs |
| Volumes, tipo | Bind |
| Volumes, host | /home/website |

Deploy the container y abre http://10.13.67.11:8889. Resultado esperado: nombre y matrícula.

### 6. Detener o deshacer

Para apagar sin borrar:

```bash
sudo docker stop apache portainer portainer_agent
```
AVISO: lo siguiente borra los contenedores y la configuración de Portainer.

```bash
sudo docker rm -f apache portainer portainer_agent
sudo docker volume rm portainer_data
```

## Comandos útiles

| Comando | Para qué sirve |
|---|---|
| sudo docker ps -a | Ver contenedores |
| sudo docker logs apache | Ver registros |
| sudo docker volume ls | Ver volúmenes |

## Problemas comunes

| Síntoma | Causa | Solución |
|---|---|---|
| Invalid container name | Espacios u otros signos en Name | Escribir solo el nombre |
| Portainer dice que venció el tiempo | No se creó admin a tiempo | Reiniciar portainer y usar el nuevo token |
| El entorno no conecta | Agente detenido o URL sin puerto | Revisar docker ps y usar :9001 |
| Página con error 403 | Volumen mal enlazado | Revisar la ruta del Bind |

## En caso de reinicio

portainer y portainer_agent arrancan solos por --restart=always. apache puede quedar detenido según su política de reinicio, y nginx queda detenido.

```bash
sudo docker ps -a
sudo docker start portainer portainer_agent apache
```
Vuelve a entrar en https://10.13.67.11:9443.
