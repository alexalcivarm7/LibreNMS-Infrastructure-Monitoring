# Conclusiones

## Logros demostrados

El proyecto logró centralizar 14 dispositivos en LibreNMS y presentar disponibilidad, interfaces, gráficas y servicios críticos en una plataforma de laboratorio.

También confirmó la importancia de validar el estado real de un sistema: una aplicación accesible no implica automáticamente que todos los requisitos de soporte estén cubiertos.

## Aprendizajes

- Separar la comprobación funcional de la compatibilidad soportada.
- Verificar permisos y propietarios después de cambios en Laravel y Nginx.
- Confirmar SNMP además de disponibilidad ICMP.
- Medir el polling antes de modificar cron o Scheduler.
- No presentar una regla habilitada como una notificación entregada.

## Pendientes

- Regularizar PHP y Git con una ventana de mantenimiento.
- Corregir propietarios identificados y ejecutar una nueva validación.
- Probar la entrega real de alertas.
- Mantener las evidencias visuales sanitizadas frente a futuras versiones.