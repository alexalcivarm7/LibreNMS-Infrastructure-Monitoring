# Instalación de LibreNMS

## Resultado implementado

LibreNMS quedó instalado y accesible desde el servidor de laboratorio. La interfaz mostró 14 dispositivos registrados y métricas históricas durante la observación.

![Panel principal de LibreNMS](../assets/evidencias/04-dashboard-librenms.png)

## Componentes confirmados

- LibreNMS instalado en `/opt/librenms`.
- MariaDB utilizado como base de datos de aplicación.
- Nginx y PHP-FPM sirviendo la interfaz.
- RRDTool almacenando series temporales.
- Poller periódico ejecutándose sobre los dispositivos registrados.

## Estado conocido

La documentación no convierte una instalación operativa en una instalación totalmente soportada. El validador informó limitaciones y pendientes que se detallan en [Pruebas y resultados](11-pruebas-y-resultados.md).