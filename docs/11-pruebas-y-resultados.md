# Pruebas y resultados

**Fecha de referencia:** 16 de diciembre de 2026. Los resultados proceden de consultas y validaciones realizadas durante el proyecto.

| Prueba | Evidencia observada | Interpretación |
|---|---|---|
| Dispositivos | 14 registros, `status=1` | Dispositivos registrados como activos en la consulta |
| Polling | `last_polled` pasó de 19:45 a 20:30 UTC | Actualización recurrente confirmada |
| Duración | 1,25–12,27 s por dispositivo | Tiempos individuales registrados |
| Cron | `poller-wrapper.py 16` cada 5 minutos | Ejecución tradicional confirmada |
| Scheduler | `schedule:run` activo | Scheduler en funcionamiento |
| Cola Laravel | `QUEUE_CONNECTION=database`, `jobs=0` | Sin trabajos pendientes al consultar |
| Validación | Poller Python, SNMP, BD y RRD OK | Componentes funcionales en la fecha indicada |

Capturas relacionadas:

- [Resultado del validador](../assets/evidencias/10-validacion.png)
- [Scheduler y cron](../assets/evidencias/12-cron-scheduler.png)
- [Gráficas RRD](../assets/evidencias/13-rrd-graficas.png)

## Advertencias pendientes

- PHP 8.3.6, inferior al mínimo 8.4 señalado por el validador.
- Rama Git `php82`, distinta de `master`.
- Archivos `.gitignore` modificados.
- Algunos archivos con propietario diferente de `librenms`.

No se afirma que estos problemas estén resueltos. Las capturas del validador deben mostrar los resultados reales, sin ocultar advertencias para aparentar un estado perfecto.