# Instalación de Debian 13 "Trixie" sin entorno gráfico (servidor de desarrollo web)

> @autor Esteban Amador Fernández
Guía paso a paso de la instalación de `web01`, una máquina virtual (QEMU/Proxmox) pensada para desarrollar páginas web.
 
> **Nota sobre las imágenes:** las capturas se cargan desde la carpeta `img/`, que está junto a este archivo en `Ejercicios/Unidad-03/Instalacion-so/`.
 
## Resumen de decisiones
 
| Aspecto | Decisión |
|---|---|
| Distribución | Debian 13 "Trixie" amd64 (DVD) |
| Arranque / tabla de particiones | BIOS (legacy) con MBR; no se necesita partición EFI |
| Recursos de la VM | 2 vCPU / 2 GB RAM / 25,8 GB de disco |
| Nombre del equipo | `web01` |
| Contraseña de root | Vacía (root desactivado, administración con `sudo`) |
| Usuario | `eamafer2305` |
| Software | Servidor web + servidor SSH + utilidades estándar (sin escritorio) |
 
---
 
## 1. Arrancar el instalador
 
1. Apaga la VM y comprueba en *Hardware* que el ISO de Debian 13 está en la unidad CD/DVD.
2. En *Options → Boot Order* pon el CD/DVD antes que el disco.
3. Arranca la VM y, en el menú inicial, elige **Install** (modo texto, no *Graphical install*).
 
*(Este paso no tiene captura.)*
 
## 2. Idioma, país y teclado
 
Selecciona el idioma del proceso de instalación. Elige **Español**, ya que es también el idioma por defecto del sistema instalado.
 
![Selección de idioma](img/captura1.png)
 
> En la captura aparece resaltado *English*. Para seguir esta guía en español, selecciona **Spanish - Español**.
 
Después elige país **España** y distribución de teclado **Español**.
 
## 3. Configurar la red
 
El sistema detecta dos interfaces. Se elige la primera, **`ens18`**, como interfaz primaria. La configuración se obtiene por DHCP.
 
![Interfaz de red primaria](img/capturared2.png)
 
## 4. Nombre de la máquina y dominio
 
**Nombre de la máquina:** `web01`, corto y descriptivo de su función.
 
![Nombre de la máquina](img/captura3.png)
 
**Nombre de dominio:** se deja **vacío**, porque no es una red con dominio propio.
 
![Nombre de dominio](img/captura3dominio.png)
 
## 5. Contraseña de root y usuario
 
*(Sin captura.)*
 
- **Contraseña de root:** dejarla **vacía**. Así se deshabilita la cuenta root y el instalador añade a tu usuario al grupo `sudo`.
- **Nombre completo / usuario:** `eamafer2305`, con su contraseña.
 
## 6. Zona horaria
 
Selecciona **Península**.
 
![Zona horaria](img/capturahora.png)
 
## 7. Particionado de discos
 
### 7.1 Método
 
Elige **Manual**, para controlar el tamaño de cada partición.
 
![Método de particionado](img/capturaParticionado.png)
 
### 7.2 Disco sin particionar
 
Se selecciona el disco `SCSI1 (0,0,0) (sda) - 25,8 GB QEMU HARDDISK` y se crea una tabla de particiones nueva (MBR).
 
![Resumen del disco vacío](img/capturaparticionado1.png)
 
### 7.3 Crear las particiones
 
Se crean cuatro particiones **primarias**. Al crear cada una, el instalador pregunta el tamaño:
 
![Tamaño de la partición](img/capturaparticion2.png)
 
**Partición 1: `/` (raíz), 10 GB.** ext4 transaccional, punto de montaje `/` y **marca de arranque activada**.
 
![Partición raíz](img/Capturaroot.png)
 
**Partición 2: swap, 3 GB.** Se usa como *área de intercambio*.
 
![Partición swap](img/Capturaswap.png)
 
**Partición 3: `/home`, 5 GB.** ext4 transaccional, punto de montaje `/home`.
 
![Partición /home](img/Capturahome.png)
 
**Partición 4: `/var`, 7,8 GB.** ext4 transaccional, punto de montaje `/var`. Aquí viven los logs, las webs (`/var/www`) y las bases de datos.
 
### 7.4 Resumen final
 
```
SCSI1 (0,0,0) (sda) - 25,8 GB QEMU QEMU HARDDISK
  #1  primaria  10,0 GB  B f  ext4         /
  #2  primaria   3,0 GB    f  intercambio  intercambio
  #3  primaria   5,0 GB    f  ext4         /home
  #4  primaria   7,8 GB    f  ext4         /var
```
 
![Resumen final del particionado](img/Capturafinalparticion.png)
 
Selecciona **Finalizar el particionado y escribir los cambios en el disco** y confirma.
 
> No hay partición EFI porque la VM arranca en modo BIOS con tabla MBR.
 
## 8. Gestor de paquetes
 
### 8.1 Medios de instalación adicionales
 
Cuando pregunta si quieres analizar más medios, responde **No**.
 
![Analizar medios adicionales](img/capturaleerextra.png)
 
### 8.2 Réplica de Debian
 
Elige país **España** y la réplica **`deb.debian.org`**.
 
![Réplica de Debian](img/Capturapaquetes.png)
 
## 9. Selección de programas (tasksel)
 
Este es el paso clave para que el sistema **no tenga entorno gráfico**. Con la barra espaciadora:
 
- **Desmarcar** `Entorno de escritorio Debian` y `GNOME`.
- **Marcar** `web server`, `SSH server` y `Utilidades estándar del sistema`.
 
![Selección de programas](img/CapturaProgramas.png)
 
> En la captura original GNOME aparecía marcado `[*]` y *web server* desmarcado. Para el servidor de desarrollo hay que dejarlo al revés, como se indica arriba.
 
## 10. Cargador de arranque GRUB
 
Responde **Sí** a instalar GRUB en el disco principal y selecciona **`/dev/sda`**.
 
![Instalar GRUB](img/CapturaGrubsda.png)
 
## 11. Finalizar la instalación
 
Cuando aparece *Instalación completada*, **expulsa el ISO** de la VM (*Hardware → CD/DVD Drive → Do not use any media*) y pulsa **Continuar** para reiniciar.
 
![Instalación completada](img/Capturafinal.png)
 
## 12. Primer arranque
 
Tras reiniciar, el sistema se ejecuta en modo consola.

