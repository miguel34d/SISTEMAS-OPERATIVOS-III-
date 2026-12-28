# Práctica 2: Administración de contenedores con Portainer

![Estudiante](https://img.shields.io/badge/Estudiante-Miguel%20Ram%C3%ADrez%20Meli-blue?style=flat-square&labelColor=gray)
![Matrícula](https://img.shields.io/badge/Matr%C3%ADcula-2025--1367-blue?style=flat-square&labelColor=gray)
![Materia](https://img.shields.io/badge/Materia-Sistemas%20Operativos%20III-orangered?style=flat-square&labelColor=gray)
![Profesor](https://img.shields.io/badge/Profesor-Adrian%20Alcantara-orangered?style=flat-square&labelColor=gray)
![Institución](https://img.shields.io/badge/Instituci%C3%B3n-ITLA-lightgrey?style=flat-square&labelColor=gray)
![Estado](https://img.shields.io/badge/Estado-Completada-brightgreen?style=flat-square&labelColor=gray)

## Objetivo

Instalar Portainer, conectar el servidor por medio del agente, detener NGINX desde la interfaz y publicar la misma página con Apache.

## Topología

![Topología](topologia.png)

| Contenedor en dc01 (10.13.67.11) | Puertos | Función |
|---|---|---|
| portainer | 9443, 8000 | Interfaz web |
| portainer_agent | 9001 | Entorno dc01 |
| nginx | 8888 a 80 | Detenido desde Portainer |
| apache | 8889 a 80 | Sirve /home/website |

Usuario de Portainer: admin.

## Parte 1: Portainer

### 1. Instalar Portainer

```bash
sudo docker pull portainer/portainer-ce:lts
sudo docker volume create portainer_data
sudo docker run -d -p 8000:8000 -p 9443:9443 --name portainer --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer-ce:lts
sudo docker ps
```
![01_pull](capturas/01_pull.png)

Se descargó Portainer CE, versión lts.  
La imagen quedó disponible.

![02_volumen](capturas/02_volumen.png)

Se creó el volumen de datos.  
portainer_data conserva la configuración.

![03_crear](capturas/03_crear.png)

Se creó el contenedor con reinicio automático.  
Docker devolvió su identificador.

![04_en_ejecucion](capturas/04_en_ejecucion.png)

Se listaron los contenedores.  
portainer está Up en 8000 y 9443.

### 2. Crear el administrador

```bash
sudo docker logs portainer 2>&1 | grep setup_token
```
Se abre https://10.13.67.11:9443, se pega el token y se crea admin.

Sin captura del token ni de la contraseña porque son secretos.

![05_primer_acceso](capturas/05_primer_acceso.png)

Se entró con el usuario admin.  
Portainer detectó el Docker local.

### 3. Elegir el tipo de entorno

Add Environments, Docker Standalone, Start Wizard.

![06_tipo_entorno](capturas/06_tipo_entorno.png)

Se seleccionó Docker Standalone.  
Es el tipo de Docker de este servidor.

![07_comando_agente](capturas/07_comando_agente.png)

Se eligió la opción Agent.  
La pantalla entrega el comando para Linux.

### 4. Instalar el agente

```bash
sudo docker run -d -p 9001:9001 --name portainer_agent --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v /var/lib/docker/volumes:/var/lib/docker/volumes -v /:/host portainer/agent:2.45.6
sudo docker ps
```
![08_agente](capturas/08_agente.png)

Se ejecutó el comando del agente.  
La imagen se descargó y el contenedor se creó.

![09_agente_activo](capturas/09_agente_activo.png)

Se revisaron los contenedores.  
portainer_agent está Up en 9001.

### 5. Conectar el entorno

Name dc01, Environment URL 10.13.67.11:9001, Connect.

![10_entornos](capturas/10_entornos.png)

Se conectó el entorno dc01.  
local y dc01 aparecen Up.

## Parte 2: Detener NGINX

### 6. Iniciar NGINX

```bash
sudo docker start nginx
sudo docker ps -a
```
![11_iniciar_nginx](capturas/11_iniciar_nginx.png)

Se inició el contenedor de la práctica anterior.  
Docker confirmó el nombre.

![12_nginx_activo](capturas/12_nginx_activo.png)

Se comprobó su estado.  
nginx está Up en 8888.

### 7. Detenerlo desde Portainer

Entorno dc01, Containers, marcar nginx y pulsar Stop.

![13_nginx_seleccionado](capturas/13_nginx_seleccionado.png)

Se seleccionó nginx en la lista.  
Todavía está running.

![14_nginx_detenido](capturas/14_nginx_detenido.png)

Se pulsó Stop.  
El estado cambió a exited, código 0.

### 8. Verificar en la consola

```bash
sudo docker ps -a
```
![15_verificar](capturas/15_verificar.png)

Se listaron todos los contenedores.  
nginx aparece Exited (0).

## Parte 3: Apache desde Portainer

### 9. Configurar el contenedor

Containers, Add container.

| Campo | Valor |
|---|---|
| Name | apache |
| Image | httpd:latest |
| Port mapping | host 8889, contenedor 80, TCP |
| Volumes, container | /usr/local/apache2/htdocs |
| Volumes, tipo | Bind |
| Volumes, host | /home/website |

![16_puerto](capturas/16_puerto.png)

Se publicó el puerto de Apache.  
El 8889 del servidor va al 80 del contenedor.

![17_volumen_apache](capturas/17_volumen_apache.png)

Se enlazó la carpeta de la página.  
/home/website queda montada en htdocs.

### 10. Desplegar

Deploy the container.

![18_apache_activo](capturas/18_apache_activo.png)

Se creó el contenedor apache.  
Está running en 8889 y nginx sigue detenido.

### 11. Probar la página

```text
http://10.13.67.11:8889
```
![19_pagina](capturas/19_pagina.png)

Se abrió la página servida por Apache.  
Muestra el nombre y la matrícula.

## Problemas encontrados

### Problema encontrado: nombre de contenedor inválido

![20_error_nombre](capturas/20_error_nombre.png)

Portainer rechazó la creación.  
El campo Name incluía también el texto de la imagen.

Causa: en Name se escribió el nombre junto con la imagen. Solución: dejar apache en Name y httpd:latest en Image (paso 10).

### Ajustes al enunciado

Se usó la etiqueta lts en la descarga y en la ejecución, se corrigió httpd:lastet, se publicó Apache en 8889 y se agregó el token que piden las versiones actuales.

Nota: el agente monta todo el disco del servidor y publica el puerto 9001. Junto con Portainer queda activo y conviene detenerlo al terminar.

## Conclusión

Portainer permitió conectar el servidor, detener un contenedor y crear otro sin usar la consola. Apache sirvió la misma carpeta que NGINX, lo que muestra que los datos están fuera del contenedor.

## Estructura de la entrega

```text
practica2-portainer/
├── readme.md
├── guia.md
├── topologia.png
└── capturas/
```
