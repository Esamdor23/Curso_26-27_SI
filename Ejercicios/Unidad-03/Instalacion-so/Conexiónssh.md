
Conexion ssh
 · MD
# Conexión SSH entre dos máquinas virtuales Debian 13
 
**Fecha:** 16/12/2026
 
## Escenario
 
| Máquina | Descripción | Rol |
|---|---|---|
| `Debian13_con-entorno` | Debian 13 con entorno gráfico | Cliente (genera la clave y se conecta) |
| `Debian13_sin-entorno` | Debian 13 sin entorno gráfico (solo terminal) | Servidor (ejecuta `sshd`) |
 
Usuario en ambas máquinas: `eamafer2305`.
 
---
 
## 1. Generar el par de claves SSH (máquina cliente)
 
Desde el terminal de la máquina con entorno gráfico se genera una clave de tipo **ed25519**:
 
```bash
ssh-keygen -t ed25519
```
 
![Comando ssh-keygen](img/Captura_de_pantalla_2026-12-16_115926.png)
 
---
 
## 2. Aceptar los valores por defecto
 
Se pulsa **Enter** para aceptar la ruta por defecto (`/home/eamafer2305/.ssh/id_ed25519`) y, opcionalmente, se define una frase de paso (passphrase). Al terminar se muestran:
 
- La clave privada: `~/.ssh/id_ed25519`
- La clave pública: `~/.ssh/id_ed25519.pub`
- La huella (fingerprint) y la imagen *randomart*.
 
![Generación de la clave](img/Captura_de_pantalla_2026-12-16_120055.png)
 
---
 
## 3. Comprobar las claves generadas
 
Se accede al directorio `.ssh` y se listan los ficheros:
 
```bash
cd .ssh
ls -la
cat id_ed25519.pub
```
 
- `id_ed25519` → clave **privada** (permisos `-rw-------`, no se comparte nunca).
- `id_ed25519.pub` → clave **pública** (permisos `-rw-r--r--`, es la que se copia al servidor).
 
![Contenido del directorio .ssh](img/Captura_de_pantalla_2026-12-16_120647.png)
 
---
 
## 4. Comprobar el servicio SSH (máquina servidor)
 
En la máquina sin entorno gráfico se comprueba que el servidor SSH está activo:
 
```bash
sudo systemctl status sshd
```
 
Resultado: `ssh.service` aparece **enabled** y **active (running)**, escuchando en el puerto **22** (`0.0.0.0` y `::`).
 
> Nota: en esta máquina `cd .ssh` falla con *"No existe el fichero o el directorio"* porque el usuario aún no ha creado su carpeta `~/.ssh` (se crea automáticamente al copiar la clave pública o al ejecutar `ssh-keygen`).
 
![Estado del servicio sshd](img/Captura_de_pantalla_2026-12-16_120919.png)
 
---
 
## 5. Copiar la clave pública al servidor
 
Desde el cliente se intenta copiar la clave pública al servidor con `ssh-copy-id`:
 
```bash
ssh-copy-id eamfer2305@172.20.1.23
```
 
En la captura se obtiene el error:
 
```
ssh: connect to host 172.20.1.23 port 22: Network is unreachable
```
 
Esto indica que el cliente **no tiene ruta de red** hacia esa IP.
 
![Error en ssh-copy-id](img/Captura_de_pantalla_2026-12-16_121540.png
 
---


## 6. Conexión 

Faltaría poner ssh eamafer2305@172.20.1.23 en el cliente para conectarnos al servidor. Pero al no haber red en la maquina virtual no pude echar una captura.
