# Práctica 1: Cifrado de archivos con GnuPG

![Estudiante](https://img.shields.io/badge/Estudiante-Miguel%20Ram%C3%ADrez%20Meli-blue?style=flat-square&labelColor=gray)
![Matrícula](https://img.shields.io/badge/Matr%C3%ADcula-2025--1367-blue?style=flat-square&labelColor=gray)
![Materia](https://img.shields.io/badge/Materia-Sistemas%20Operativos%20III-orangered?style=flat-square&labelColor=gray)
![Profesor](https://img.shields.io/badge/Profesor-Adrian%20Alcantara-orangered?style=flat-square&labelColor=gray)
![Institución](https://img.shields.io/badge/Instituci%C3%B3n-ITLA-lightgrey?style=flat-square&labelColor=gray)
![Estado](https://img.shields.io/badge/Estado-Completada-brightgreen?style=flat-square&labelColor=gray)

## Objetivo

Generar un par de claves GPG, cifrar un archivo, borrar el original y recuperarlo descifrando.

## Topología

![Topología](topologia.png)

| Dato | Valor |
|---|---|
| Equipo | nodo2 (Ubuntu), usuario miguel |
| GnuPG | 2.2.27 |
| Clave | RSA 3072, vence el 2027-12-26 |
| Identidad | Miguel Ramirez Meli <TU_CORREO@gmail.com> |
| Carpeta | ~/cifrado |

## Parte 1: Claves

### 1. Instalar GnuPG

```bash
sudo apt install gnupg2 -y
gpg --version
```
![01_instalacion](capturas/01_instalacion.png)

Se pidió instalar gnupg2.  
Ya estaba instalado en la versión 2.2.27.

![02_version](capturas/02_version.png)

Se consultó la versión de gpg.  
Muestra GnuPG 2.2.27 y la carpeta de claves del usuario miguel.

### 2. Generar la clave

```bash
gpg --full-generate-key
```
![03_generar_clave](capturas/03_generar_clave.png)

Se eligió RSA y RSA, 3072 bits, validez de 1 año y los datos de identidad.  
El correo está tapado.

![04_clave_creada](capturas/04_clave_creada.png)

Se confirmó la identidad con O.  
La clave pública y secreta se crearon y firmaron.

La frase de paso no se muestra porque es secreta.

### 3. Listar las claves

```bash
gpg --list-keys
```
![05_listar_claves](capturas/05_listar_claves.png)

Se listaron las claves.  
Aparece la clave a nombre de Miguel con su subclave de cifrado [E].

## Parte 2: Cifrar

### 4. Crear la carpeta y el archivo

```bash
mkdir cifrado
ls
cd cifrado
nano archivo.txt
```
![06_carpeta](capturas/06_carpeta.png)

Se creó la carpeta cifrado y se entró en ella.  
ls muestra la carpeta nueva junto a otros archivos del usuario.

![07_archivo_original](capturas/07_archivo_original.png)

Se creó archivo.txt con nano y se mostró su contenido.  
Contiene la línea de prueba con nombre y matrícula.

### 5. Cifrar

```bash
gpg -e -r "miguel" archivo.txt
ls
cat archivo.txt
cat archivo.txt.gpg
```
![08_cifrado](capturas/08_cifrado.png)

Se cifró el archivo y se compararon ambos contenidos.  
Existe archivo.txt.gpg y su contenido no es legible.

## Parte 3: Descifrar

### 6. Mostrar en pantalla

```bash
gpgconf --kill gpg-agent
export GPG_TTY=$(tty)
gpg -d archivo.txt.gpg
```
![09_descifrar_pantalla](capturas/09_descifrar_pantalla.png)

Se descifró el archivo en pantalla.  
Se recupera el texto original; el correo está tapado.

### 7. Borrar el original y recuperarlo

```bash
rm archivo.txt
ls
gpg -d archivo.txt.gpg > descifrado_CORREGIDO.txt
cat descifrado_CORREGIDO.txt
ls
```
![10_borrar_y_recuperar](capturas/10_borrar_y_recuperar.png)

Se borró el original y se descifró a un archivo nuevo.  
Antes de recuperarlo solo quedaba archivo.txt.gpg.

![11_resultado](capturas/11_resultado.png)

Se mostró el archivo recuperado y el contenido de la carpeta.  
El texto coincide con el original y están el .gpg y el descifrado.

## Seguridad extra (recomendaciones)

Estas medidas son adicionales al enunciado. No se ejecutaron en la práctica; los comandos se probaron aparte con una clave temporal en GnuPG 2.4.4 (la práctica usó 2.2.27).

### Permisos

```bash
chmod 700 ~/.gnupg ~/cifrado
chmod 600 ~/cifrado/*
```

Solo tu usuario podrá entrar a las carpetas y leer los archivos.

### Firmar y cifrar

```bash
cd ~/cifrado
gpg -s -e -a -r "miguel" -o firmado.asc descifrado_CORREGIDO.txt
gpg -d firmado.asc
```

Resultado esperado: el texto y el mensaje Good signature. La firma permite detectar cambios y saber quién lo creó.

### Comprobar integridad

```bash
sha256sum descifrado_CORREGIDO.txt > descifrado.sha256
sha256sum -c descifrado.sha256
```

### Respaldo de claves

```bash
gpg --armor --export miguel > publica.asc
gpg --armor -o privada.asc --export-secret-keys miguel
```

AVISO: privada.asc permite descifrar tus archivos. Guárdala fuera del equipo (por ejemplo en una USB), no la subas a GitHub ni la compartas. Haz lo mismo con el certificado de revocación de ~/.gnupg/openpgp-revocs.d/.

### Olvidar la frase de paso

```bash
gpgconf --kill gpg-agent
```

Úsalo al terminar para que GPG vuelva a pedir la frase.

### Borrado del texto en claro

AVISO: no se puede deshacer. Comprueba antes que puedes descifrar.

```bash
shred -u descifrado_CORREGIDO.txt
```

En discos SSD y sistemas de archivos con journaling, shred no garantiza el borrado.

## Problemas encontrados

No hubo errores que impidieran la práctica. En el enunciado, el nombre desifrado_CORREGIDO.txt tenía una errata y se usó descifrado_CORREGIDO.txt.

## Conclusión

El archivo se cifró con la clave pública, no era legible cifrado y se recuperó completo después de borrar el original. La seguridad depende de proteger la clave privada y la frase de paso.

## Estructura de la entrega

```text
practica1/
├── readme.md
├── guia.md
├── topologia.png
└── capturas/
```
