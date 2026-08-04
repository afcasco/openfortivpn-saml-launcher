# OpenFortiVPN SAML Launcher

OpenFortiVPN SAML Launcher provides a simple desktop workflow for connecting to Fortinet VPNs using SAML authentication on Linux.

It builds on top of the official OpenFortiVPN client and adds desktop integration without modifying or replacing the original application.

## Screenshot

The image below shows the VPN toggle integrated into the GNOME Quick Settings menu using the Custom Command Toggle extension.

![GNOME Quick Settings VPN Toggle](docs/images/vpn-toggle.png)

## Features

- Automatic browser opening for SAML authentication
- Passwordless execution through a restricted `sudoers` rule
- User `systemd` service for managing the VPN
- `vpn-toggle` helper command for starting, stopping and checking the VPN status
- Integration with the GNOME Custom Command Toggle extension
- Automatic detection of the installed `openfortivpn` binary
- Support for both common installation paths:
  - `/usr/local/bin/openfortivpn`
  - `/usr/bin/openfortivpn`

## Requirements

- Ubuntu 24.04 or newer
- OpenFortiVPN with `--saml-login` support
- Bash
- `sudo`
- `systemd`
- `xdg-utils`

The launcher automatically detects the installed `openfortivpn` executable from the current `PATH`.

## OpenFortiVPN configuration

The launcher expects the standard OpenFortiVPN configuration file:

```text
~/.config/openfortivpn/config
```

At minimum it must contain:

```ini
host = vpn.company.com
```

If your VPN deployment requires it, you can also specify:

```ini
username = myuser
```

Some SAML environments authenticate entirely through the identity provider and do not require a username in the configuration file.

## Installation

Install the Debian package:

```bash
sudo apt install ./openfortivpn-saml-launcher_1.0.0-1_all.deb
```

Run the setup command as your normal user:

```bash
openfortivpn-saml-setup
```

If your user is added to the `openfortivpn-saml` group, log out and log back in.

Reload the user systemd manager:

```bash
systemctl --user daemon-reload
```

## Usage

Connect directly:

```bash
openfortivpn-saml
```

Start the VPN service:

```bash
vpn-toggle start
```

Stop the VPN service:

```bash
vpn-toggle stop
```

Check the current status:

```bash
vpn-toggle status
```

Toggle between connected and disconnected:

```bash
vpn-toggle toggle
```

View the service status:

```bash
systemctl --user status openfortivpn.service
```

## GNOME Quick Settings

Install Extension Manager:

```bash
sudo apt install gnome-shell-extension-manager
```

Install the **Custom Command Toggle** extension.

Create a new toggle with the following configuration.

### Label

```text
SAML VPN
```

### Turn On Command

```text
/usr/bin/vpn-toggle start
```

### Turn Off Command

```text
/usr/bin/vpn-toggle stop
```

### Check Status Command

```text
/usr/bin/vpn-toggle status
```

### Check Status Search Term

Leave this field empty.

### Icon

```text
network-vpn-symbolic
```

### Result

Replace the image below with a screenshot of the finished toggle.

```text
docs/images/quick-settings-toggle.png
```

![GNOME Quick Settings Toggle](docs/images/quick-settings-toggle.png)

## Architecture

```
GNOME Quick Settings
        │
        ▼
   vpn-toggle
        │
        ▼
systemd --user
        │
        ▼
openfortivpn-saml
        │
        ▼
openfortivpn --saml-login
        │
        ▼
 Default web browser
        │
        ▼
Fortinet SAML login
        │
        ▼
    VPN connected
```

## Security

The package creates a dedicated `openfortivpn-saml` group.

Members of this group are allowed to execute only the supported `openfortivpn` executable through `sudo` without entering a password.

The launcher accepts only the following executable locations:

```text
/usr/local/bin/openfortivpn
/usr/bin/openfortivpn
```

It does not grant unrestricted root access.

## Troubleshooting

Verify that OpenFortiVPN is installed:

```bash
command -v openfortivpn
openfortivpn --version
```

Check the user service:

```bash
systemctl --user status openfortivpn.service
```

View the service logs:

```bash
journalctl --user -u openfortivpn.service -n 100 --no-pager
```

Validate the OpenFortiVPN configuration:

```bash
grep -E '^[[:space:]]*(host|username)[[:space:]]*=' \
    ~/.config/openfortivpn/config
```

## Uninstallation

Remove the package:

```bash
sudo apt remove openfortivpn-saml-launcher
```

Remove the package together with its configuration:

```bash
sudo apt purge openfortivpn-saml-launcher
```

The user's OpenFortiVPN configuration under `~/.config/openfortivpn` is not removed.

## License

MIT License