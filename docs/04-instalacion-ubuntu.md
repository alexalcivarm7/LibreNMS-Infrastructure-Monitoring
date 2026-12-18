# Instalación de Ubuntu

## Base del servidor

Ubuntu Server 24.04.5 LTS fue el sistema operativo observado en el entorno. La captura documenta la edición y kernel utilizados durante la validación.

![Versión de Ubuntu](../assets/evidencias/02-ubuntu-version.png)

## Servicios del sistema

La VM quedó habilitada para ejecutar los componentes web y de base de datos del proyecto:

- Nginx.
- MariaDB.
- PHP-FPM.
- SNMP.
- RRDTool.
- Herramientas de automatización y red.

El estado final de estos componentes debe revisarse junto con la [evidencia de servicios](../assets/evidencias/03-servicios-linux.png).