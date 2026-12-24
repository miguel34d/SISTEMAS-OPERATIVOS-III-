# Práctica 3: Instalación y configuración de Keepalived

![Estudiante](https://img.shields.io/badge/Estudiante-Miguel%20Ram%C3%ADrez%20Meli-blue?style=flat-square&labelColor=gray)
![Matrícula](https://img.shields.io/badge/Matr%C3%ADcula-2025--1367-blue?style=flat-square&labelColor=gray)
![Materia](https://img.shields.io/badge/Materia-Sistemas%20Operativos%20III-orangered?style=flat-square&labelColor=gray)
![Profesor](https://img.shields.io/badge/Profesor-Adrian%20Alcantara-orangered?style=flat-square&labelColor=gray)
![Institución](https://img.shields.io/badge/Instituci%C3%B3n-ITLA-lightgrey?style=flat-square&labelColor=gray)
![Estado](https://img.shields.io/badge/Estado-Failover%20verificado-brightgreen?style=flat-square&labelColor=gray)

## Objetivo

Publicar una IP flotante con Keepalived (VRRP) entre un servidor MASTER (Ubuntu) y uno BACKUP (Kali), y demostrar con una página web que el servicio pasa de uno a otro.

## Topología

![Topología](topologia.png)

| Equipo | IP | Interfaz | Rol | Prioridad | Keepalived | Apache |
|---|---|---|---|---|---|---|
| nodo2 (Ubuntu Server) | 10.13.67.11 | ens33 | MASTER | 150 | 2.2.4 | 2.4.52 |
| kali (Kali Linux) | 10.13.67.10 | eth0 | BACKUP | 100 | 2.4.3 | 2.4.72 |
| IP flotante | 10.13.67.200/24 | Según el nodo activo | No aplica | No aplica | VRID 51 | Puerto 80/tcp |

## Parte 1: Preparación

### 1. Instalar Keepalived y Apache

```bash
sudo apt install keepalived apache2 -y
```
![01_paquetes_kali](capturas/01_paquetes_kali.png)

Se pidió instalar los paquetes en Kali.  
Ya estaban instalados: keepalived 2.4.3 y apache2 2.4.72.

![02_paquetes_ubuntu](capturas/02_paquetes_ubuntu.png)

Se repitió en Ubuntu.  
Ya estaban instalados: keepalived 2.2.4 y apache2 2.4.52.

### 2. Comprobar la IP libre y abrir el firewall (Ubuntu)

```bash
ping -c 3 10.13.67.200
sudo ufw allow 80/tcp
sudo ufw allow from 10.13.67.10
sudo ufw show added
```
![03_ip_libre](capturas/03_ip_libre.png)

Se hizo ping a la IP antes de usarla y se abrió el puerto 80.  
Nadie respondía en la .200 y la regla se agregó.

![04_reglas_ufw](capturas/04_reglas_ufw.png)

Se listaron las reglas agregadas.  
Aparecen 80/tcp y el permiso desde 10.13.67.10; no se comprobó si ufw está activo.

## Parte 2: Página de demostración

### 3. Crear la página en ambos nodos

El contenido de cada página está en la carpeta pagina/.

```bash
sudo cp /var/www/html/index.html /var/www/html/index.original.html
sudo nano /var/www/html/index.html
```
![05_pagina_ubuntu](capturas/05_pagina_ubuntu.png)

Se respaldó la página original y se abrió el archivo en Ubuntu.  
Muestra los comandos; el resultado se ve en el navegador del paso 7.

![06_pagina_kali](capturas/06_pagina_kali.png)

Se hizo lo mismo en Kali.  
Muestra el respaldo y la apertura del archivo.

## Parte 3: Keepalived

### 4. Configurar

```bash
sudo nano /etc/keepalived/keepalived.conf
```
Ubuntu:

```text
vrrp_instance VI_1 {
    state MASTER
    interface ens33
    virtual_router_id 51
    priority 150
    advert_int 1
    authentication {
        auth_type PASS
        auth_pass CONTRASEÑA_VRRP
    }
    virtual_ipaddress {
        10.13.67.200/24
    }
}
```
![07_conf_master](capturas/07_conf_master.png)

Configuración del MASTER en Ubuntu, con la clave tapada.  
Usa ens33, prioridad 150 y la IP 10.13.67.200.

Kali:

```text
vrrp_instance VI_1 {
    state BACKUP
    interface eth0
    virtual_router_id 51
    priority 100
    advert_int 1
    authentication {
        auth_type PASS
        auth_pass CONTRASEÑA_VRRP
    }
    virtual_ipaddress {
        10.13.67.200/24
    }
}
```
![08_conf_backup](capturas/08_conf_backup.png)

Configuración del BACKUP en Kali, con la clave tapada.  
Usa eth0, prioridad 100 y el mismo virtual_router_id 51.

### 5. Habilitar, reiniciar y verificar

```bash
sudo systemctl enable keepalived
sudo systemctl restart keepalived
sudo systemctl status keepalived
```
![09_status_ubuntu](capturas/09_status_ubuntu.png)

Se revisó el servicio en Ubuntu recién reiniciado.  
Está active (running); el BACKUP STATE (init) es el estado inicial antes de elegir MASTER.

![10_status_kali](capturas/10_status_kali.png)

Se revisó el servicio en Kali.  
Está habilitado y en active (running).

### 6. Ver dónde está la IP

```bash
ip -br a
```
![11_vip_en_ubuntu](capturas/11_vip_en_ubuntu.png)

IPs de Ubuntu en funcionamiento normal.  
ens33 tiene la .200; la .161 pertenece al clúster de la práctica 2.

![12_kali_sin_vip](capturas/12_kali_sin_vip.png)

IPs de Kali en el mismo momento.  
eth0 no tiene la .200.

## Parte 4: Demostración

### 7. Funcionamiento normal

```text
http://10.13.67.200
```
![13_web_ubuntu](capturas/13_web_ubuntu.png)

Se abrió la IP flotante en el navegador.  
Responde UBUNTU como MASTER.

### 8. Failover

```bash
sudo systemctl stop keepalived     # en Ubuntu
ip -br a                           # en Kali
```
![14_vip_en_kali](capturas/14_vip_en_kali.png)

Se revisó Kali con Keepalived detenido en Ubuntu.  
eth0 tomó la IP 10.13.67.200.

![15_web_kali](capturas/15_web_kali.png)

Se recargó la misma dirección en el navegador.  
Ahora responde KALI como BACKUP.

### 9. Recuperación del MASTER

```bash
sudo systemctl start keepalived    # en Ubuntu
```
![16_start_master](capturas/16_start_master.png)

Se volvió a iniciar Keepalived en Ubuntu.  
El comando terminó sin errores.

![17_web_vuelve_ubuntu](capturas/17_web_vuelve_ubuntu.png)

Se recargó el navegador.  
Vuelve a responder UBUNTU.

## Problema encontrado: la página de Kali no aparecía

![18_apache_inactivo](capturas/18_apache_inactivo.png)

Se revisó Apache en Kali y se habilitó.  
El servicio estaba inactive y enable --now creó su enlace de arranque.

Causa: en Kali, Apache no viene iniciado. Solución:

```bash
sudo systemctl enable --now apache2
```

Nota: la actualización automática de la página no quedó demostrada, porque el texto "Última respuesta" no aparece en las capturas. La prueba se hizo recargando el navegador.

## Conclusión

La IP flotante 10.13.67.200 pasó de Ubuntu a Kali al detener Keepalived en el MASTER y volvió al iniciarlo. Keepalived no vigila Apache en esta configuración: si solo falla la web, la IP no se mueve. No se probó un reinicio de las máquinas.

## Estructura de la entrega

```text
practica3/
├── readme.md
├── guia.md
├── topologia.png
├── capturas/
└── pagina/
```
