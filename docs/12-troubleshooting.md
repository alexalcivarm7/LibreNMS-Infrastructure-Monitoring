# Troubleshooting

## Compatibilidad PHP

Se investigaron versiones PHP y versiones de LibreNMS. La instalación auditada terminó con PHP 8.3.6, mientras que el validador posterior indicó PHP 8.4 mínimo. **Lección:** comprobar requisitos de la versión objetivo antes de instalar dependencias y no confundir una instalación operativa con una instalación soportada.

## Permisos de Laravel

Se realizaron pruebas de escritura con `www-data` en logs y sesiones, ajustes de grupos y ACL. El validador posterior detectó archivos con propietarios incorrectos. **Lección:** usar permisos mínimos y validar propietarios tras cada cambio, evitando `chown -R` como respuesta automática en producción.

## Red virtual

Se diagnosticó la conectividad de VMware Bridged y DHCP. **Lección:** comprobar adaptador físico vinculado a VMnet0, restricciones NAC y configuración de Netplan antes de asumir una falla del servidor.

## SNMP

Se realizaron pruebas `snmpwalk`/`snmpget` y se verificaron restricciones de origen. **Lección:** una respuesta ICMP no implica que UDP/161 o la comunidad SNMP estén permitidos.

## Polling

Los logs de cron y `last_polled` confirmaron ejecución recurrente. La coexistencia de cron y Scheduler se revisó sin deshabilitar servicios funcionales. **Lección:** medir antes de modificar.

## Pendientes honestos

- Regularizar PHP y Git en ventana de mantenimiento.
- Corregir propietarios concretos y revalidar.
- Confirmar transportes de alertas y prueba de entrega antes de afirmar notificaciones exitosas.