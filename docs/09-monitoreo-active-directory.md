# Monitoreo de Active Directory

## Comprobaciones registradas

La implementación incluyó 5 servicios asociados a Windows Server y Active Directory mediante plugins Nagios:

- DNS.
- LDAP.
- Kerberos.
- Global Catalog.
- Disponible según la configuración observada en el dashboard.

![Servicios críticos de Windows Server](../assets/evidencias/08-servicios-ad.png)

Esta evidencia demuestra que las comprobaciones aparecieron en LibreNMS. No prueba por sí sola que el dominio completo, todas las cuentas o todas las políticas estén operativas.