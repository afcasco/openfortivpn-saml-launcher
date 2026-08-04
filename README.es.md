# OpenFortiVPN SAML Launcher

OpenFortiVPN SAML Launcher proporciona un flujo de escritorio sencillo para conectarse a VPN de Fortinet mediante autenticación SAML en Linux.

Se basa en el cliente oficial OpenFortiVPN y añade integración con el escritorio sin modificar ni sustituir la aplicación original.

## Captura de pantalla

La siguiente imagen muestra el interruptor VPN integrado en los ajustes rápidos de GNOME mediante la extensión Custom Command Toggle.

![Interruptor VPN en los ajustes rápidos de GNOME](docs/images/vpn-toggle.png)

## Funcionalidades

- Apertura automática del navegador para la autenticación SAML
- Ejecución sin contraseña mediante una regla restringida de `sudoers`
- Servicio de usuario de `systemd` para gestionar la VPN
- Comando auxiliar `vpn-toggle` para iniciar, detener y consultar el estado de la VPN
- Integración con la extensión Custom Command Toggle de GNOME
- Detección automática del binario instalado de `openfortivpn`
- Compatibilidad con las dos rutas de instalación más habituales:
    - `/usr/local/bin/openfortivpn`
    - `/usr/bin/openfortivpn`

## Requisitos

- Ubuntu 24.04 o posterior
- OpenFortiVPN con soporte para `--saml-login`
- Bash
- `sudo`
- `systemd`
- `xdg-utils`

El lanzador detecta automáticamente el ejecutable `openfortivpn` instalado a partir del `PATH` actual.

## Configuración de OpenFortiVPN

El lanzador espera encontrar el fichero de configuración estándar de OpenFortiVPN en:

```text
~/.config/openfortivpn/config
```

Como mínimo debe contener:

```ini
host = vpn.empresa.com
```

Si el despliegue de la VPN lo requiere, también se puede indicar:

```ini
username = miusuario
```

Algunos entornos SAML realizan toda la autenticación mediante el proveedor de identidad y no requieren un nombre de usuario en el fichero de configuración.

## Instalación

Instalar el paquete Debian:

```bash
sudo apt install ./openfortivpn-saml-launcher_1.0.0-1_all.deb
```

Ejecutar el asistente de configuración como usuario normal:

```bash
openfortivpn-saml-setup
```

Si el usuario se añade al grupo `openfortivpn-saml`, se debe cerrar sesión y volver a iniciarla.

Recargar el gestor de usuario de systemd:

```bash
systemctl --user daemon-reload
```

## Uso

Conectar directamente:

```bash
openfortivpn-saml
```

Iniciar el servicio VPN:

```bash
vpn-toggle start
```

Detener el servicio VPN:

```bash
vpn-toggle stop
```

Consultar el estado actual:

```bash
vpn-toggle status
```

Alternar entre conectado y desconectado:

```bash
vpn-toggle toggle
```

Consultar el estado del servicio:

```bash
systemctl --user status openfortivpn.service
```

## Ajustes rápidos de GNOME

Instalar Extension Manager:

```bash
sudo apt install gnome-shell-extension-manager
```

Instalar la extensión **Custom Command Toggle**.

Crear un nuevo interruptor con la siguiente configuración.

### Etiqueta

```text
SAML VPN
```

### Comando de activación

```text
/usr/bin/vpn-toggle start
```

### Comando de desactivación

```text
/usr/bin/vpn-toggle stop
```

### Comando de comprobación de estado

```text
/usr/bin/vpn-toggle status
```

### Texto de búsqueda para comprobar el estado

Dejar este campo vacío.

### Icono

```text
network-vpn-symbolic
```

### Resultado

Sustituir la imagen siguiente por una captura del interruptor ya configurado.

```text
docs/images/quick-settings-toggle.png
```

![Interruptor VPN en los ajustes rápidos de GNOME](docs/images/quick-settings-toggle.png)

## Arquitectura

```text
Ajustes rápidos de GNOME
            |
            v
       vpn-toggle
            |
            v
     systemd --user
            |
            v
   openfortivpn-saml
            |
            v
 openfortivpn --saml-login
            |
            v
 Navegador web predeterminado
            |
            v
 Autenticación SAML de Fortinet
            |
            v
       VPN conectada
```

## Seguridad

El paquete crea un grupo específico llamado `openfortivpn-saml`.

Los miembros de este grupo pueden ejecutar mediante `sudo`, sin introducir contraseña, únicamente el ejecutable permitido de `openfortivpn`.

El lanzador solo acepta las siguientes ubicaciones:

```text
/usr/local/bin/openfortivpn
/usr/bin/openfortivpn
```

El paquete no concede acceso root sin restricciones.

## Resolución de problemas

Comprobar que OpenFortiVPN está instalado:

```bash
command -v openfortivpn
openfortivpn --version
```

Consultar el servicio de usuario:

```bash
systemctl --user status openfortivpn.service
```

Consultar los registros del servicio:

```bash
journalctl --user -u openfortivpn.service -n 100 --no-pager
```

Validar la configuración de OpenFortiVPN:

```bash
grep -E '^[[:space:]]*(host|username)[[:space:]]*=' \
    ~/.config/openfortivpn/config
```

## Desinstalación

Eliminar el paquete:

```bash
sudo apt remove openfortivpn-saml-launcher
```

Eliminar el paquete junto con su configuración:

```bash
sudo apt purge openfortivpn-saml-launcher
```

La configuración de OpenFortiVPN almacenada en `~/.config/openfortivpn` no se elimina automáticamente.

## Licencia

MIT License