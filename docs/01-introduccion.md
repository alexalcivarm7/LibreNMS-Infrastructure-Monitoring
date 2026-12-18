# Introducción

## Problema abordado

Se buscó disponer de una plataforma centralizada para observar disponibilidad, interfaces, recursos y servicios críticos, sin depender exclusivamente de comprobaciones manuales por dispositivo.

## Solución implementada

Una máquina virtual Ubuntu Server en VMware Workstation aloja LibreNMS. MariaDB mantiene los datos de aplicación; Nginx y PHP-FPM publican la interfaz; RRDTool almacena series temporales. El polling SNMP recoge métricas de red y plugins Nagios realizan comprobaciones de servicios.

## Recursos de la VM auditada

- Ubuntu Server 24.04.5 LTS.
- 2 vCPU, aproximadamente 3,8 GiB RAM y disco de 70 GB, según auditoría.
- Red virtual configurada para alcanzar los dispositivos de monitoreo.

## Flujo lógico

1. Dispositivo expone SNMP a un origen autorizado.
2. LibreNMS realiza descubrimiento y polling periódico.
3. Se registran métricas en RRD y estado en la base de datos.
4. La interfaz web presenta disponibilidad, puertos y gráficas.
5. Los plugins de servicio comprueban puertos de Windows Server y pueden generar alertas.

**Nota:** las direcciones reales, nombres de sitios, credenciales y topología interna se omiten del repositorio público.