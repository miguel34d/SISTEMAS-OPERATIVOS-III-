# Práctica 3: Controlador de dominio con Samba

![Estudiante](https://img.shields.io/badge/Estudiante-Miguel%20Ram%C3%ADrez%20Meli-blue?style=flat-square&labelColor=gray)
![Matrícula](https://img.shields.io/badge/Matr%C3%ADcula-2025--1367-blue?style=flat-square&labelColor=gray)
![Materia](https://img.shields.io/badge/Materia-Sistemas%20Operativos%20III-orangered?style=flat-square&labelColor=gray)
![Profesor](https://img.shields.io/badge/Profesor-Adrian%20Alcantara-orangered?style=flat-square&labelColor=gray)
![Institución](https://img.shields.io/badge/Instituci%C3%B3n-ITLA-lightgrey?style=flat-square&labelColor=gray)
![Estado](https://img.shields.io/badge/Estado-Completada-brightgreen?style=flat-square&labelColor=gray)

## Objetivo

Convertir Ubuntu en controlador del dominio miguel.local con Samba y unir un equipo Windows que inicie sesión con un usuario del dominio.

## Topología

![Topología](topologia.png)

| Equipo | IP o usuario | Función |
|---|---|---|
| dc01 (Ubuntu 22.04) | 10.13.67.11, puerta 10.13.67.2 | Controlador de dominio, DNS y Kerberos |
| Windows-Cliente (VM) | DNS 10.13.67.11 | Equipo unido al dominio |
| Dominio | miguel.local (MIGUEL) | Usuarios Administrator y mramirez |

## Parte 1: Preparar el servidor

### 1. Revisar la red

```bash
ip route
ls /etc/netplan
sudo cat /etc/netplan/*.yaml
```
![01_red_inicial](capturas/01_red_inicial.png)

Se revisó la red antes de cambiarla.  
ens33 usaba DHCP y la puerta de enlace es 10.13.67.2.

### 2. Nombre y servicios que chocan

```bash
sudo hostnamectl set-hostname dc01.miguel.local
sudo systemctl disable --now smbd nmbd winbind keepalived pacemaker corosync
```
![02_hostname](capturas/02_hostname.png)

Se cambió el nombre del servidor.  
El nombre completo es dc01.miguel.local.

![03_servicios_apagados](capturas/03_servicios_apagados.png)

Se desactivaron los servicios de otras prácticas.  
winbind aún no estaba cargado, por eso su aviso.

### 3. IP fija

```bash
sudo nano /etc/netplan/50-cloud-init.yaml
```
```text
network:
  version: 2
  ethernets:
    ens33:
      dhcp4: false
      addresses: [10.13.67.11/24]
      routes:
        - to: default
          via: 10.13.67.2
      nameservers:
        addresses: [8.8.8.8]
        search: [miguel.local]
```
![04_netplan](capturas/04_netplan.png)

Se configuró la IP fija de ens33.  
La dirección, la puerta y el DNS quedan definidos a mano.

```bash
sudo nano /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg
```
```text
network: {config: disabled}
```
```bash
sudo netplan try
```
![05_netplan_try](capturas/05_netplan_try.png)

Se evitó que cloud-init reescriba la red y se probó el cambio.  
La configuración fue aceptada.

### 4. Archivo hosts

```bash
sudo nano /etc/hosts
```
```text
127.0.0.1 localhost
10.13.67.11 dc01.miguel.local dc01
```
![06_hosts](capturas/06_hosts.png)

Se quitó la línea 127.0.1.1 y se agregó el servidor.  
dc01 resuelve a la IP fija.

### 5. DNS temporal

```bash
sudo systemctl disable --now systemd-resolved
sudo rm /etc/resolv.conf
sudo nano /etc/resolv.conf
```
```text
nameserver 8.8.8.8
```
![07_resolved](capturas/07_resolved.png)

Se desactivó systemd-resolved y se creó resolv.conf.  
Los servicios quedaron deshabilitados.

## Parte 2: Crear el dominio

### 6. Instalar los paquetes

```bash
sudo apt update
sudo apt install samba winbind samba-dsdb-modules samba-vfs-modules krb5-user dnsutils
```
![08_paquetes](capturas/08_paquetes.png)

Se comprobaron los paquetes necesarios.  
Todos estaban instalados.

### 7. Liberar el puerto 53

```bash
sudo ss -tulpn | grep :53
```
![09_puerto53_ocupado](capturas/09_puerto53_ocupado.png)

Se revisó quién usaba el puerto 53.  
named (BIND) lo ocupaba.

```bash
sudo systemctl disable --now named
```
![10_named_apagado](capturas/10_named_apagado.png)

Se desactivó BIND.  
El servicio named quedó deshabilitado.

### 8. Provisionar el dominio

```bash
sudo mv /etc/samba/smb.conf /etc/samba/smb.conf.antes-dc
sudo samba-tool domain provision --interactive
```
| Pregunta | Respuesta |
|---|---|
| Realm | MIGUEL.LOCAL |
| Domain | MIGUEL |
| Server Role | dc |
| DNS backend | SAMBA_INTERNAL |
| DNS forwarder | 8.8.8.8 |
| Administrator password | CONTRASEÑA_ADMIN |

![11_provision_inicio](capturas/11_provision_inicio.png)

Se apartó la configuración anterior de Samba.  
Se inició el asistente del dominio.

![12_provision_respuestas](capturas/12_provision_respuestas.png)

Se respondieron las preguntas.  
La contraseña no se muestra.

![13_provision_fin](capturas/13_provision_fin.png)

Samba creó el dominio miguel.local.  
Al final genera el archivo de Kerberos.

### 9. Ajustar Samba, Kerberos y DNS

```bash
sudo nano /etc/samba/smb.conf
```
Dentro de [global]:

```text
interfaces = lo ens33
bind interfaces only = yes
```
![14_smb_conf](capturas/14_smb_conf.png)

Se limitó Samba a lo y ens33.  
El rol es controlador de dominio de Active Directory.

```bash
sudo cp /var/lib/samba/private/krb5.conf /etc/krb5.conf
sudo nano /etc/resolv.conf
```
```text
nameserver 127.0.0.1
search miguel.local
```
![15_krb5](capturas/15_krb5.png)

Se copió la configuración de Kerberos.  
Después se editó resolv.conf.

![16_resolv_final](capturas/16_resolv_final.png)

El servidor se usa a sí mismo como DNS.  
La búsqueda queda en miguel.local.

### 10. Iniciar el servicio

```bash
sudo systemctl unmask samba-ad-dc
sudo systemctl enable --now samba-ad-dc
sudo reboot
```
![17_habilitar](capturas/17_habilitar.png)

Se desbloqueó y habilitó samba-ad-dc.  
Arrancará con el sistema.

## Parte 3: Verificación

### 11. Servicio y DNS

```bash
sudo systemctl status samba-ad-dc
nslookup dc01.miguel.local
```
![18_servicio_activo](capturas/18_servicio_activo.png)

Se revisó el servicio tras reiniciar.  
Está active (running).

![19_dns](capturas/19_dns.png)

Se consultó el nombre del servidor.  
Resuelve a 10.13.67.11.

### 12. Kerberos

```bash
kinit Administrator@MIGUEL.LOCAL
klist
```
![20_kinit](capturas/20_kinit.png)

Se pidió un ticket con Administrator.  
Kerberos aceptó la contraseña.

![21_klist](capturas/21_klist.png)

Se listaron los tickets.  
Aparece el krbtgt de MIGUEL.LOCAL.

### 13. Usuario del dominio

```bash
sudo samba-tool user create mramirez
sudo samba-tool user list
```
![22_crear_usuario](capturas/22_crear_usuario.png)

Se creó mramirez.  
El usuario se agregó correctamente.

![23_lista_usuarios](capturas/23_lista_usuarios.png)

Se listaron los usuarios.  
mramirez aparece en el dominio.

## Parte 4: Unir Windows

### 14. Comprobar el DNS

El adaptador de Windows usa 10.13.67.11 como DNS.

```bash
nslookup miguel.local
```
![24_windows_dns](capturas/24_windows_dns.png)

Se consultó el dominio desde Windows.  
Resuelve a la IP del controlador.

### 15. Unir al dominio

```bash
sysdm.cpl
```
Cambiar, Dominio miguel.local, con Administrator.

![25_union](capturas/25_union.png)

Se unió Windows-Cliente al dominio.  
Windows confirmó la unión.

### 16. Iniciar sesión

![26_inicio_sesion](capturas/26_inicio_sesion.png)

Se entró como mramirez en el dominio MIGUEL.  
El campo de contraseña se ocultó.

```bash
whoami
echo %logonserver%
```
![27_whoami](capturas/27_whoami.png)

Se comprobó la sesión.  
El usuario es miguel\mramirez, autenticado por DC01.

## Problemas encontrados

### Problema encontrado: el servicio falló al primer arranque

![28_servicio_fallido](capturas/28_servicio_fallido.png)

samba-ad-dc quedó en failed.  
El registro indica que winbindd terminó con error.

Causa: no se determinó. Solución: al reiniciar el servidor el servicio arrancó correctamente (paso 11).

### Problema encontrado: kinit rechazó la contraseña

![29_kinit_error](capturas/29_kinit_error.png)

El primer kinit indicó contraseña incorrecta.  
No se generó ticket.

Causa probable: error al escribirla. Solución: repetir kinit (paso 12).

### Ajustes al enunciado

Se usó la IP 10.13.67.11 en lugar de 192.168.100.10. El paquete samba-ad-dc no se instala en Ubuntu 22.04, así que se usaron sus componentes. Los usuarios se crean con samba-tool y se mantuvo la complejidad de contraseñas. No se hizo apt upgrade.

## Conclusión

Ubuntu quedó como controlador de miguel.local, con DNS y Kerberos, y Windows se unió e inició sesión con un usuario del dominio. No se probaron directivas de grupo.

## Estructura de la entrega

```text
practica3-dc/
├── readme.md
├── guia.md
├── topologia.png
└── capturas/
```
