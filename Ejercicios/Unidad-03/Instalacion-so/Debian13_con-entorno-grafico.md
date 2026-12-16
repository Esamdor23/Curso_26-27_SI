# Instalación Debian13 con Entorno Gráfico 

> @autor Esteban Amador Fernández

## Introdución 

En este documento se encontrará el proceso de instalación de un sistema Operativo Debian 13, con entorno gráfico, en una máquina virtual con determinadas características. Dentro de este documento podremos encontrar capturas del proceso de instalación.

## 1. Menú inicial
 
Se arranca la VM desde la ISO y se elige el idioma **Español** en el menú inicial.

![Inicio](./img/captura1.png)
 
## 2. Idioma, país y teclado
 
Idioma **Español**, país **España** y teclado **Español**.
 
![Idioma](./img/captura2.png)
 
## 3. Configuración de la red
 
El sistema detecta dos interfaces (`ens18` y `ens19`). Se mantiene como interfaz primaria la preseleccionada, **`ens18`**.
 
![Selección de la interfaz de red](img/captura3.png)
 
## 4. Nombre de la máquina y dominio
 
Nombre de la máquina: **`inst-eamafer2305`**. El dominio se deja vacío.
 
![Nombre de la máquina](img/capturared.png)
 
## 5. Contraseña de root
 
Se establece una contraseña para la cuenta de superusuario (root).
 Aunque lo recomendable es dejarlo sin contraseña.
 
## 6. Creación del usuario
 
Nombre completo: **Esteban**. Nombre de usuario: **`eamafer2305`**.
 
![Nombre completo del nuevo usuario](img/Captura5Usuario.png)
 
## 7. Contraseña del usuario
 
Se elige la contraseña del usuario y se repite para verificarla.
 
![Contraseña del nuevo usuario](img/captura5.1Contraseña.png)
 
## 8. Particionado manual: disco sin particiones
 
Se elige el particionado manual. El disco `SCSI1 (0,0,0) (sda)` de 25,8 GB aparece con todo el espacio libre, ya que es el disco que tenemos.
 
![Disco con espacio libre](img/CAPTURA6inicio.png)
 
## 9. Tipo de partición
 
Sobre el espacio libre se crea una nueva partición de tipo **Primaria**.
 
![Tipo de la nueva partición](img/capturaparticionado.png)
 
## 10. Tamaño de la partición
 
Para la partición raíz (`/`) se introducen **12 GB**, ya que se recomienda que tenga espacio suficiente el para actualizaciones. 
Se repite el proceso para el swap (3 GB), se usa 3GB porque tiene 2GB de ram y lo óptimo es x1,5 la ram.
Y para `/home` el resto del disco.
 
![Tamaño de la partición](img/Captura6.1.png)
 
## 11. Resumen final del particionado
 
| # | Tipo | Tamaño | Sistema de ficheros | Punto de montaje |
|---|---|---|---|---|
| 1 | primaria | 12,0 GB | ext4 | `/` |
| 2 | primaria | 3,0 GB | intercambio (swap) | — |
| 3 | primaria | 10,8 GB | ext4 | `/home` |
 
![Resumen final del particionado](img/Captura6particionadoFin.png)
 
Se selecciona *Finalizar el particionado y escribir los cambios en el disco*.

 
## 12. Réplica de Debian
 
Se deja la réplica por defecto, **`deb.debian.org`**.
 
![Selección de la réplica](img/Capturapaquetes.png)
 
## 13. Encuesta de uso de paquetes (popularity-contest)
 
Se responde **No** para no enviar estadísticas anónimas.
 
 
## 14. Selección de programas (tasksel)
 
Se marcan únicamente:
 
- [x] Entorno de escritorio **GNOME**
- [x] **SSH server**
- [x] **Utilidades estándar del sistema**
 
![Selección de programas](img/paquetes.png)
 
## 15. Cargador de arranque (GRUB)
 
Se acepta instalar **GRUB** en el disco principal (`/dev/sda`).
 
![GRUB](./img/grub.png)
 
## 16. Finalización de la instalación
 
El instalador termina de configurar los últimos paquetes y nos aparece que la instalación se ha terminado.
 
![Pantalla de inicio de sesión](img/fin.png)
 
---
 
## Resumen de decisiones
 
| Fase | Opción elegida |
|---|---|
| Menú inicial | Español |
| Idioma / país / teclado | Español / España / Español |
| Red | Interfaz primaria `ens18` |
| Nombre / dominio | `inst-eamafer2305` / vacío |
| Root / usuario | Root con contraseña / `eamafer2305` |
| Particionado | `/` 12 GB, swap 3 GB, `/home` 10,8 GB |
| Réplica | `deb.debian.org` |
| tasksel | GNOME, SSH server, utilidades estándar |
| GRUB | Sí, en `/dev/sda` |

