# 14. Guía de evidencias

<!--## Instrucciones generales

Las imágenes deben ser **capturas reales** de la VM, de LibreNMS y de las consolas de administración, no ilustraciones generadas. Capturar a 1920×1080 cuando sea posible; recortar para destacar la prueba y guardar en PNG. Antes de publicar, revisar texto visible, URL, barras de tareas, notificaciones, nombres corporativos, credenciales, IP internas sensibles y datos personales. Nunca editar números o estados para mejorar resultados.

## Capturas prioritarias

| Orden | Archivo propuesto | Dónde capturar | Qué debe verse |
|---|---|---|---|
| 01 | `01-vmware-configuracion.png` | VMware Workstation → VM Settings | SO invitado, CPU, RAM, disco y red, sin rutas personales |
| 02 | `02-ubuntu-version.png` | Terminal Ubuntu | `hostnamectl`, `cat /etc/os-release`, sin datos sensibles |
| 03 | `03-servicios-linux.png` | Terminal Ubuntu | Estado de Nginx, MariaDB y PHP-FPM |
| 04 | `04-dashboard-librenms.png` | LibreNMS → Overview/Dashboard | Vista principal y widgets reales |
| 05 | `05-inventario-dispositivos.png` | LibreNMS → Devices | Total de equipos y estado; anonimizar nombres |
| 06 | `06-detalle-firewall.png` | LibreNMS → Device Overview | Identificación técnica y métricas SNMP, sin hostname corporativo |
| 07 | `07-trafico-wan.png` | LibreNMS → Ports → WAN → Graphs | Gráficas de tráfico IN/OUT y rango temporal |
| 08 | `08-servicios-ad.png` | LibreNMS → Services | DNS, LDAP, Kerberos y Global Catalog, con estados |
| 09 | `09-alertas.png` | LibreNMS → Alerts | Regla configurada y, si existe, prueba de notificación |
| 10 | `10-validacion.png` | Terminal `./validate.php` | OK y WARN/FAIL reales, sin ocultar resultados |-->

## Evidencias verificadas

Todas las imágenes 01–13 están presentes en `assets/evidencias/`.

| Archivo | Uso recomendado |
|---|---|
| [01-vmware-configuracion.png](../assets/evidencias/01-vmware-configuracion.png) | Entorno virtualizado |
| [02-ubuntu-version.png](../assets/evidencias/02-ubuntu-version.png) | Sistema operativo |
| [03-servicios-linux.png](../assets/evidencias/03-servicios-linux.png) | Estado de servicios del servidor |
| [04-dashboard-librenms.png](../assets/evidencias/04-dashboard-librenms.png) | Vista general del proyecto |
| [05-inventario-dispositivos.png](../assets/evidencias/05-inventario-dispositivos.png) | Inventario observado |
| [06-detalle-firewall.png](../assets/evidencias/06-detalle-firewall.png) | Integración FortiGate |
| [07-trafico-wan.png](../assets/evidencias/07-trafico-wan.png) | Métricas de tráfico |
| [08-servicios-ad.png](../assets/evidencias/08-servicios-ad.png) | Servicios críticos |
| [09-alertas.png](../assets/evidencias/09-alertas.png) | Reglas habilitadas |
| [10-validacion.png](../assets/evidencias/10-validacion.png) | Resultado de validación y pendientes |
| [11-snmp-prueba.png](../assets/evidencias/11-snmp-prueba.png) | Comunicación SNMP |
| [12-cron-scheduler.png](../assets/evidencias/12-cron-scheduler.png) | Automatización |
| [13-rrd-graficas.png](../assets/evidencias/13-rrd-graficas.png) | Series históricas |

<!--## Cómo incorporar imágenes al Markdown

Después de guardar una captura en `assets/evidencias/`, añada en el documento correspondiente:

```markdown
![Panel principal de LibreNMS con métricas reales](../assets/evidencias/04-dashboard-librenms.png)

*Figura 4. Panel de monitoreo de LibreNMS. Fuente: elaboración propia, captura del laboratorio.*
```

En `README.md` la ruta cambia a `assets/evidencias/04-dashboard-librenms.png`.

## Orden sugerido de presentación

**Entorno creado → servicios instalados → plataforma web → dispositivos → tráfico WAN → servicios críticos → alertas → validación.**

Para el README use solo 3 o 4 imágenes destacadas; el resto debe ir en los capítulos técnicos para evitar una página demasiado larga. -->