# Instalación Debian13 con Entorno Gráfico 

> @autor Esteban Amador Fernández

## Introdución 

En este documento se encontrará el proceso de instalación de un sistema Operativo Debian 13, con entorno gráfico, en una máquina virtual con determinadas características. Dentro de este documento podremos encontrar capturas de pantalla detallando el proceso así como el porqué se han elegido distintas características para su instalación.

![Imagen 1 Inicio de Instalación](./imagenes/captura1.png)


## Tabla 1: Decisiones y justificación

| Pregunta | Tu decisión | Justificación |
|---|---|---|
| Distribución y versión | Debian 13 "Trixie" (stable). Réplica de paquetes: `deb.debian.org` | Es la versión estable actual. Elegí la réplica por defecto, que redirige al servidor más cercano y es la recomendada por el instalador. |
| Firmware y tabla de particiones | BIOS (legacy) + MBR (msdos) | Las particiones se crean como primarias y no hay partición ESP, lo que indica arranque BIOS con tabla MBR. Es lo más simple y compatible para una máquina virtual y un disco de 25,8 GB. |
| vCPU / RAM / disco | vCPU: *(pendiente)* / 2 GB de RAM / 25,8 GB de disco | Recursos ajustados para no sobrecargar el equipo anfitrión, suficientes para GNOME con uso básico. Como 2 GB de RAM es poco para un escritorio, añadí 3 GB de swap. El disco cubre el sistema (12 GB) y los datos del usuario (10,8 GB). |
| Esquema de particiones | 3 particiones primarias: `/` 12 GB (ext4), swap 3 GB, `/home` 10,8 GB (ext4) | `/` con 12 GB sobra para el sistema y GNOME. El swap de 3 GB compensa los 2 GB de RAM. `/home` separado permite reinstalar el sistema sin perder los datos del usuario. ext4 es el sistema de ficheros estándar y más estable. |
| Nombre del equipo | `inst-eamafer2305` | Identifica la máquina, no tiene espacios ni caracteres especiales e incluye el nombre de usuario, por lo que es fácil de reconocer. |
| Contraseña de root (sí o vacía) | Sí, con contraseña | Tener una cuenta de administración separada del usuario normal, con la que administrar el sistema mediante `su -`. Al ser una VM de uso local, el riesgo es bajo, y Debian bloquea por defecto el acceso remoto por SSH de root con contraseña. |
| Software a instalar | GNOME, servidor SSH y utilidades estándar del sistema. Sin participar en popularity-contest | GNOME da un escritorio gráfico completo para un usuario local. Las utilidades estándar aportan las herramientas básicas de consola. El servidor SSH permite acceder a la VM desde el anfitrión. Rechacé popularity-contest para no enviar estadísticas de uso. |

## Tabla 2: Fases de la instalación

| Fase | Opción elegida |
|---|---|
| Menú inicial | Español |
| Idioma / país / teclado | Idioma español, país España y teclado Español |
| Red | Dos interfaces detectadas (`ens18` y `ens19`). Interfaz primaria: `ens18`, la preseleccionada. |
| Nombre / dominio | Nombre de la máquina: `inst-eamafer2305`. Dominio: vacío. |
| Root / usuario | Root con contraseña establecida. Usuario: nombre completo "Esteban", login `eamafer2305`, con contraseña. |
| Particionado (resumen final) | Particionado manual en SCSI1 (0,0,0) (sda) de 25,8 GB (QEMU HARDDISK):<br>• #1 primaria, 12,0 GB, ext4, montada en `/`<br>• #2 primaria, 3,0 GB, intercambio (swap)<br>• #3 primaria, 10,8 GB, ext4, montada en `/home` |
| Réplica | `deb.debian.org` |
| tasksel | GNOME, servidor SSH y utilidades estándar del sistema. Sin servidor web ni otros escritorios. Encuesta popularity-contest: No. |
| GRUB | Sí, instalado en el disco principal (`/dev/sda`) | 
