# Configuración de servicios

## Servicios comprobados

La observación registró actividad de Nginx, MariaDB y PHP-FPM. La evidencia publicada corresponde al estado del sistema durante la validación y no garantiza disponibilidad continua.

![Estado de servicios Linux](../assets/evidencias/03-servicios-linux.png)

## Automatización

La ejecución recurrente quedó confirmada mediante:

- `poller-wrapper.py`.
- El cron de LibreNMS.
- `librenms-scheduler.timer`.
- Laravel Scheduler mediante `schedule:run`.

![Scheduler y cron](../assets/evidencias/12-cron-scheduler.png)

Las frecuencias, propietarios y rutas reales no se publican; el repositorio conserva únicamente el resultado técnico demostrado.