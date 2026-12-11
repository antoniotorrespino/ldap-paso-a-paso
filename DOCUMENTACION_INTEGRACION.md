# Configuración de un servidor LDAP paso a paso

**Alumno:** Antonio Torres Pino — 2º DAW (IES Zaidín Vergeles)
**Dominio:** `antoniotorres.test`
**Base del directorio:** `dc=antoniotorres,dc=test`

Esta práctica despliega con Vagrant una infraestructura con tres máquinas (DNS, servidor de negocio y servidor LDAP). En ella se instala y configura **OpenLDAP**, se organiza el directorio en unidades organizativas, grupos y usuarios mediante archivos **LDIF**, y por último se integra **Apache** para que autentique a los usuarios de la web contra LDAP y limite el acceso por grupo.

> 🔒 Este documento **no incluye ninguna contraseña en texto claro**. Las contraseñas que aparecen en los LDIF están cifradas con `{SSHA}`, y en la configuración de Apache la contraseña de la cuenta de consulta se ha sustituido por `********`.

---

## 1. Infraestructura

| Máquina | FQDN | IP | Función |
|---|---|---|---|
| dns | `dns.antoniotorres.test` | 192.168.57.5/24 | Servidor DNS (Bind9) con la zona `antoniotorres.test` |
| negocio | `negocio.antoniotorres.test` | 192.168.57.7/24 | Servidor web Apache |
| ldap | `ldap.antoniotorres.test` | 192.168.57.8/24 | Servidor de directorio OpenLDAP (`slapd`) |

Las tres máquinas usan la box `debian/bookworm64` y se definen en el `Vagrantfile`:

- **dns**: se aprovisiona con Bind9 y una zona maestra con los registros A de las tres máquinas.
- **negocio**: se aprovisiona con `apache2`, `ldap-utils` y `curl`.
- **ldap**: solo se actualizan los repositorios. OpenLDAP se instala y configura a mano para documentar cada paso.

```bash
vagrant up        # levanta las tres máquinas
vagrant status    # dns, negocio y ldap en estado "running"
```

---

## 2. Instalación de OpenLDAP

En la máquina `ldap`:

```bash
sudo apt update
sudo apt install -y slapd ldap-utils
sudo dpkg-reconfigure slapd
```

Respuestas de la reconfiguración:

| Pregunta | Valor |
|---|---|
| Omitir configuración | No |
| Dominio DNS | `antoniotorres.test` → base `dc=antoniotorres,dc=test` |
| Organización | `Empresa S.A.` |
| Contraseña del administrador | *(no se documenta)* |
| Eliminar la BD al purgar | No |
| Mover la BD antigua | Sí |

El dominio DNS `antoniotorres.test` se convierte en el sufijo del directorio `dc=antoniotorres,dc=test`, y el administrador queda como `cn=admin,dc=antoniotorres,dc=test`.

**Verificación del árbol base:**

```bash
sudo ldapsearch -Q -LLL -Y EXTERNAL -H ldapi:/// -b "dc=antoniotorres,dc=test"
```

![ldapsearch de la estructura base](capturas/01-ldapsearch-base.jpeg)

---

## 3. Estructura del directorio (DIT)

```
dc=antoniotorres,dc=test                      (organización: Empresa S.A.)
├── cn=admin                                  (administrador del directorio)
├── cn=ldap-reader                            (cuenta de consulta para Apache)
├── ou=Usuarios
│   └── uid=jdoe                              (John Doe, uidNumber 1001)
└── ou=Grupos
    └── cn=webusers                           (posixGroup, gidNumber 2000, memberUid: jdoe)
```

Todos los datos se han cargado con archivos LDIF guardados en `files/ldif/`:

| Archivo | Contenido |
|---|---|
| `unidades_organizativas.ldif` | OUs `Usuarios` y `Grupos` (`objectClass: organizationalUnit`) |
| `grupos.ldif` | Grupo `webusers` (`objectClass: posixGroup`, `gidNumber: 2000`, `memberUid: jdoe`) |
| `usuarios.ldif` | Usuario `jdoe` (`inetOrgPerson`, `posixAccount`, `shadowAccount`) |
| `ldap-reader.ldif` | Cuenta de servicio `ldap-reader` (`organizationalRole`, `simpleSecurityObject`) |

Los archivos se cargan desde la carpeta compartida de Vagrant `/vagrant`:

```bash
ldapadd -x -D "cn=admin,dc=antoniotorres,dc=test" -W -f /vagrant/files/ldif/unidades_organizativas.ldif
ldapadd -x -D "cn=admin,dc=antoniotorres,dc=test" -W -f /vagrant/files/ldif/grupos.ldif
```

![Alta de las unidades organizativas](capturas/02-ldapadd-ous.jpg)

![Alta del grupo webusers](capturas/03-ldapadd-grupo.jpg)

> ℹ️ `memberUid` guarda el **nombre de usuario como texto** (`jdoe`), no un DN. Por eso el grupo se puede cargar antes de que exista el usuario.

> ℹ️ Como los LDIF se editaron en Windows, antes de cargarlos se pasaron los saltos de línea a formato Unix con `sed -i 's/\r$//' /vagrant/files/ldif/*.ldif`.

---

## 4. Usuario de prueba y autenticación

La contraseña de `jdoe` se ha cifrado con `slappasswd`, que genera un hash **SSHA** (SHA-1 con *salt*). En `usuarios.ldif` solo se guarda el hash:

```bash
sudo slappasswd
```

![Generación del hash SSHA](capturas/04-slappasswd-jdoe.jpg)

```bash
ldapadd -x -D "cn=admin,dc=antoniotorres,dc=test" -W -f /vagrant/files/ldif/usuarios.ldif
```

![Alta del usuario jdoe](capturas/05-ldapadd-jdoe.jpg)

**Prueba de autenticación (LDAP Bind)** con `ldapwhoami`:

```bash
ldapwhoami -x -D "uid=jdoe,ou=Usuarios,dc=antoniotorres,dc=test" -W
```

- Con la contraseña correcta, el servidor devuelve la identidad autenticada `dn:uid=jdoe,ou=Usuarios,dc=antoniotorres,dc=test`:

![ldapwhoami correcto](capturas/06-ldapwhoami-ok.jpg)

- Con una contraseña incorrecta, el servidor rechaza el bind con `ldap_bind: Invalid credentials (49)`:

![ldapwhoami con contraseña incorrecta](capturas/07-ldapwhoami-error.jpg)

---

## 5. Cuenta de consulta `ldap-reader`

Apache **no usa la cuenta de administrador**. Para buscar usuarios utiliza una cuenta de servicio propia, `cn=ldap-reader,dc=antoniotorres,dc=test`, que no tiene permisos de escritura. Su contraseña también se guarda en el LDIF como hash SSHA.

Apache necesita que esta cuenta pueda:

- buscar y leer `objectClass` y `uid` dentro de `ou=Usuarios`, y
- leer `memberUid` dentro de `ou=Grupos`.

Para ello se usan las ACL que trae Debian por defecto, que permiten la lectura. **Comprobación:**

```bash
ldapsearch -x -D "cn=ldap-reader,dc=antoniotorres,dc=test" -W \
  -b "ou=Usuarios,dc=antoniotorres,dc=test" \
  "(&(objectClass=inetOrgPerson)(uid=jdoe))" dn uid
```

![ldap-reader encuentra a jdoe](capturas/08-reader-busca-jdoe.jpg)

```bash
ldapsearch -x -D "cn=ldap-reader,dc=antoniotorres,dc=test" -W \
  -b "cn=webusers,ou=Grupos,dc=antoniotorres,dc=test" \
  "(objectClass=posixGroup)" cn memberUid
```

![ldap-reader lee el grupo webusers](capturas/09-reader-lee-grupo.jpg)

Las dos búsquedas terminan con `result: 0 Success`.

> ⚠️ Las ACL por defecto de Debian dejan leer el directorio a cualquier cliente autenticado, no solo a `ldap-reader`. Para esta práctica son suficientes, pero **en producción no serían de mínimo privilegio**. Lo correcto sería una ACL que limite la lectura de esos atributos a esta cuenta.

---

## 6. Integración de Apache con LDAP

### 6.1. Recurso protegido

En la máquina `negocio`:

```bash
sudo install -d /var/www/html/privado
echo 'Acceso validado mediante LDAP.' | sudo tee /var/www/html/privado/index.html
```

### 6.2. Configuración `/etc/apache2/conf-available/ldap-auth.conf`

```apache
# Solo para pruebas
<Location "/privado">
  AuthType Basic
  AuthName "Acceso LDAP"
  AuthBasicProvider ldap
  AuthLDAPURL "ldap://192.168.57.8:389/ou=Usuarios,dc=antoniotorres,dc=test?uid?sub?(objectClass=inetOrgPerson)"
  AuthLDAPBindDN "cn=ldap-reader,dc=antoniotorres,dc=test"
  AuthLDAPBindPassword "********"
  AuthLDAPGroupAttribute memberUid
  AuthLDAPGroupAttributeIsDN off
  Require ldap-group cn=webusers,ou=Grupos,dc=antoniotorres,dc=test
</Location>
```

> 🔒 En el servidor, este archivo contiene la contraseña real de `ldap-reader` en texto claro. Por eso **no se sube al repositorio** (está en el `.gitignore`), tiene permisos `600` y aquí se muestra con la contraseña oculta.

### 6.3. Explicación de las directivas

| Directiva | Qué hace |
|---|---|
| `AuthType Basic` | Usa autenticación HTTP básica: el navegador pide usuario y contraseña. |
| `AuthName "Acceso LDAP"` | Nombre del *realm* que aparece en la ventana de login. |
| `AuthBasicProvider ldap` | Las credenciales se validan contra LDAP (módulo `mod_authnz_ldap`). |
| `AuthLDAPURL` | Indica a qué servidor preguntar y cómo buscar al usuario (se desglosa abajo). |
| `AuthLDAPBindDN` | Cuenta con la que Apache se conecta para **buscar** al usuario: `ldap-reader`, nunca el admin. |
| `AuthLDAPBindPassword` | Contraseña de `ldap-reader` (oculta en este documento). |
| `AuthLDAPGroupAttribute memberUid` | Atributo del grupo donde se comprueba si el usuario es miembro. |
| `AuthLDAPGroupAttributeIsDN off` | `memberUid` contiene el **nombre de usuario** (`jdoe`), no un DN completo. |
| `Require ldap-group ...` | **Autorización:** solo entran los miembros de `webusers`. |

#### Desglose de la URL LDAP

```
ldap://192.168.57.8:389/ou=Usuarios,dc=antoniotorres,dc=test?uid?sub?(objectClass=inetOrgPerson)
└─┬──┘ └────┬─────┘└┬┘ └───────────────┬──────────────────┘ └┬┘ └┬┘ └──────────┬───────────────┘
protocolo servidor puerto       base de búsqueda          atributo alcance      filtro
```

- **Protocolo `ldap://`**: LDAP sin cifrar (para cifrar se usaría StartTLS o `ldaps://`, puerto 636).
- **Servidor y puerto `192.168.57.8:389`**: la máquina `ldap` en el puerto estándar. También valdría `ldap.antoniotorres.test` si el cliente resuelve con nuestro DNS.
- **Base `ou=Usuarios,dc=antoniotorres,dc=test`**: solo se buscan usuarios dentro de esta OU.
- **Atributo `uid`**: el nombre que escribe el usuario se compara con `uid`.
- **Alcance `sub`**: busca en la OU y en todas sus sub-ramas.
- **Filtro `(objectClass=inetOrgPerson)`**: solo tiene en cuenta entradas que sean personas.

### 6.4. Flujo de autenticación

1. El cliente pide `/privado/` y Apache responde `401` pidiendo credenciales.
2. El cliente envía `jdoe` y su contraseña.
3. Apache se conecta a LDAP como **`ldap-reader`** y busca `(&(objectClass=inetOrgPerson)(uid=jdoe))` dentro de `ou=Usuarios`.
4. Obtiene el DN `uid=jdoe,ou=Usuarios,dc=antoniotorres,dc=test` y hace un **bind con ese DN y la contraseña que ha enviado el usuario**. Si el bind funciona, la contraseña es correcta (**autenticación**).
5. Comprueba que `cn=webusers,ou=Grupos,...` tiene `memberUid: jdoe` (**autorización**).
6. Si las dos comprobaciones salen bien, responde `200 OK`. Si falla cualquiera, responde `401 Unauthorized`.

### 6.5. Activación

```bash
sudo chmod 600 /etc/apache2/conf-available/ldap-auth.conf
sudo a2enmod ldap authnz_ldap
sudo a2enconf ldap-auth
sudo apache2ctl configtest      # Syntax OK
sudo systemctl reload apache2
```

---

## 7. Pruebas de acceso

Las pruebas se han hecho desde el equipo anfitrión (Windows) con `curl`.

**Acceso autorizado** (jdoe con su contraseña correcta) → `HTTP/1.1 200 OK`:

```bash
curl -i -u jdoe http://192.168.57.7/privado/
```

![Acceso correcto 200 OK](capturas/10-curl-200-ok.jpg)

**Credenciales incorrectas** → `HTTP/1.1 401 Unauthorized`:

![Acceso rechazado 401](capturas/11-curl-401.jpg)

**Acceso desde el navegador:**

![Acceso desde el navegador](capturas/12-navegador-ok.jpg)

Un usuario LDAP válido que **no** pertenezca a `webusers` también recibiría `401`, porque no cumple `Require ldap-group`.

---

## 8. Consideraciones de seguridad

- La práctica usa **HTTP y LDAP sin TLS** a propósito, para centrarse en la integración. En producción haría falta HTTPS en Apache y StartTLS o LDAPS hacia el servidor LDAP, porque con autenticación básica la contraseña viaja codificada en Base64, no cifrada.
- La contraseña de `ldap-reader` está en texto claro en `ldap-auth.conf`. El archivo está protegido con `chmod 600`, excluido del repositorio con `.gitignore` y no aparece en esta documentación.
- Apache usa una **cuenta de consulta sin permisos de escritura** en lugar de `cn=admin`.
- Las ACL por defecto no son de mínimo privilegio (ver apartado 5).

---

## 9. Estructura del repositorio

```
ldap-paso-a-paso/
├── Vagrantfile
├── .gitignore
├── README.md
├── DOCUMENTACION_INTEGRACION.md
├── capturas/
└── files/
    └── ldif/
        ├── unidades_organizativas.ldif
        ├── grupos.ldif
        ├── usuarios.ldif
        └── ldap-reader.ldif
```
