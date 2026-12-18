# Arquitectura de la solución

## Componentes

| Capa | Tecnología | Función |
|---|---|---|
| Hipervisor | VMware Workstation | Ejecuta la VM de laboratorio |
| Sistema operativo | Ubuntu Server 24.04 LTS | Base del servidor de monitoreo |
| Aplicación | LibreNMS | Inventario, polling, salud y alertas |
| Datos | MariaDB | Estado de dispositivos, usuarios y reglas |
| Serie temporal | RRDTool | Almacena y representa métricas históricas |
| Servicios web | Nginx y PHP-FPM | Publican la interfaz web |
| Recolección | SNMP | Métricas de red y equipos administrados |
| Comprobaciones | Plugins Nagios | Disponibilidad de servicios críticos |
| Automatización | cron y Laravel Scheduler | Ejecuta tareas periódicas |

## Flujo de monitoreo

1. VMware hospeda Ubuntu Server y conecta la VM con la red de laboratorio.
2. LibreNMS registra y clasifica los dispositivos accesibles.
3. El poller consulta dispositivos mediante SNMP y ejecuta comprobaciones configuradas.
4. MariaDB guarda estado e inventario; RRDTool conserva series de rendimiento.
5. Nginx entrega la interfaz y PHP-FPM ejecuta la aplicación.
6. Las reglas generan eventos visibles en la consola de LibreNMS.

## Diagrama conceptual

![Arquitectura conceptual sanitizada de LibreNMS](../assets/arquitectura/librenms-architecture.svg)

El diagrama original no se publica: esta versión conceptual omite direcciones, nombres, credenciales y topología sensible. Véase [el recurso de arquitectura](../assets/arquitectura/README.md).