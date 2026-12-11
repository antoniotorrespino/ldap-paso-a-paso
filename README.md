# ldap-paso-a-paso

Práctica de **Despliegue de Aplicaciones Web (2º DAW)**: configuración de un servidor **OpenLDAP** y autenticación centralizada de **Apache** contra LDAP.

**Alumno:** Antonio Torres Pino
**Dominio:** `antoniotorres.test` · **Base LDAP:** `dc=antoniotorres,dc=test`

## Infraestructura

| Máquina | IP | Servicio |
|---|---|---|
| dns | 192.168.57.5 | Bind9 (zona `antoniotorres.test`) |
| negocio | 192.168.57.7 | Apache con autenticación LDAP |
| ldap | 192.168.57.8 | OpenLDAP (`slapd`) |

## Cómo levantarla

```bash
vagrant up
vagrant ssh ldap      # servidor LDAP
vagrant ssh negocio   # servidor web
```

## Contenido del repositorio

- `Vagrantfile`: definición de las tres máquinas virtuales.
- `files/ldif/`: archivos LDIF (unidades organizativas, grupo, usuario y cuenta de consulta).
- `capturas/`: evidencias de las pruebas.
- [`DOCUMENTACION_INTEGRACION.md`](DOCUMENTACION_INTEGRACION.md): explicación completa de la configuración de LDAP y Apache.

> 🔒 El repositorio no contiene contraseñas en texto claro.