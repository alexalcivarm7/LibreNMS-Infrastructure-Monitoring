# LibreNMS | Implementación de monitoreo de infraestructura en VMware Workstation

**Proyecto práctico de infraestructura, Linux y ciberseguridad**  
**Autor:** Ing. Alex Alcivar Moya  
**Profesión:** Ingeniero en Tecnologías de la Información  
**Área:** Infraestructura y Ciberseguridad

> Laboratorio implementado en VMware Workstation sobre Ubuntu Server 24.04 LTS, con LibreNMS, Nginx, MariaDB, PHP-FPM, SNMP y plugins Nagios. Este repositorio presenta el alcance realizado, las evidencias visuales sanitizadas, los resultados observados y las limitaciones identificadas. No pretende ser una guía de despliegue ni contiene configuraciones reales del entorno.

## Objetivo

Centralizar la supervisión de dispositivos de red y servicios críticos, con descubrimiento, polling periódico, gráficas de interfaces y comprobaciones de disponibilidad.

## Arquitectura

- **Hipervisor:** VMware Workstation.
- **Servidor:** Ubuntu Server 24.04.5 LTS, LibreNMS, MariaDB, Nginx y PHP-FPM.
- **Recolección:** SNMP para dispositivos y plugins Nagios para servicios TCP/DNS.
- **Automatización:** cron y Laravel Scheduler.
- **Integraciones documentadas:** FortiGate y Windows Server/Active Directory.

[Diagrama conceptual sanitizado](assets/arquitectura/librenms-architecture.svg)

## Resultados comprobados (16 de diciembre de 2026)

| Indicador | Resultado |
|---|---|
| Dispositivos registrados | 14 |
| Estado registrado | 14 con `status=1` |
| Polling | Actualizaciones recurrentes aproximadamente cada 5 minutos |
| Tiempo individual de polling observado | 1,25 a 12,27 segundos |
| Servicios monitorizados | 5 según auditoría |
| MariaDB y Nginx | Activos durante la validación |

**Limitaciones honestas:** el validador detectó PHP 8.3 por debajo del mínimo soportado, rama Git `php82`, archivos modificados y problemas de propiedad. No se presentan como incidencias corregidas. El estado anterior es una observación histórica, no una medición en tiempo real.

## Evidencias visuales

La colección publicada incluye capturas reales obtenidas durante el laboratorio y revisadas para exposición. Los nombres corporativos, direcciones internas y detalles sensibles visibles en la interfaz original no deben interpretarse como parte de la arquitectura pública.

![Vista general de LibreNMS](assets/evidencias/04-dashboard-librenms.png)

![Inventario registrado en LibreNMS](assets/evidencias/05-inventario-dispositivos.png)

![Resultado del validador oficial](assets/evidencias/10-validacion.png)

La relación completa de evidencias y su alcance está documentada en [la guía de evidencias](docs/14-guia-de-evidencias.md).

## Documentación

1. [Introducción](docs/01-introduccion.md)
2. [Arquitectura de la solución](docs/02-arquitectura.md)
3. [Entorno virtualizado](docs/03-entorno-virtualizado.md)
4. [Instalación de Ubuntu](docs/04-instalacion-ubuntu.md)
5. [Instalación de LibreNMS](docs/05-instalacion-librenms.md)
6. [Configuración de servicios](docs/06-configuracion-servicios.md)
7. [Monitoreo SNMP](docs/07-monitoreo-snmp.md)
8. [Integración de FortiGate](docs/08-integracion-fortigate.md)
9. [Monitoreo de Active Directory](docs/09-monitoreo-active-directory.md)
10. [Alertas y notificaciones](docs/10-alertas-y-notificaciones.md)
11. [Pruebas y resultados](docs/11-pruebas-y-resultados.md)
12. [Troubleshooting](docs/12-troubleshooting.md)
13. [Conclusiones](docs/13-conclusiones.md)
14. [Guía de evidencias](docs/14-guia-de-evidencias.md)
15. [Seguridad de publicación](docs/15-seguridad-de-publicacion.md)

## Alcance del repositorio

Este proyecto documenta una implementación ya realizada. Los datos originales de instalación, configuraciones internas, credenciales, comandos con secretos y topología privada no forman parte del repositorio público.

## Fuentes

- [Documentación oficial de LibreNMS](https://docs.librenms.org/)
- [Instalación oficial de LibreNMS](https://docs.librenms.org/Installation/Install-LibreNMS/)

---

## Redes Sociales

[![LinkedIn](https://img.shields.io/badge/Linkedin-000000?style=for-the-badge&logo=linkedin&logoColor=00ff41)](https://www.linkedin.com/in/alexalcivarm7) [![GitHub](https://img.shields.io/badge/GitHub-000000?style=for-the-badge&logo=github&logoColor=00ff41)](https://github.com/alexalcivarm7) [![TryHackMe](https://img.shields.io/badge/Tryhackme-000000?style=for-the-badge&logo=tryhackme&logoColor=00ff41)](https://tryhackme.com/p/alexalcivarm7)

## Licencia

© 2026 Alex Vicente Alcivar Moya. Todos los derechos reservados.

Este proyecto se publica únicamente con fines demostrativos y de portafolio profesional.

No se autoriza la copia, redistribución, modificación, comercialización o reutilización total o parcial del código fuente, documentación o diseños sin autorización expresa y por escrito del autor.

---

<div align="center">
<a href="https://github.com/alexalcivarm7/LibreNMS-Infrastructure-Monitoring">
  <img src="https://komarev.com/ghpvc/?username=alexalcivarm7-LibreNMS&label=REPO+VIEWS&color=1F6FEB&style=for-the-badge" alt="Repo Views"/>
</a>
</div>
