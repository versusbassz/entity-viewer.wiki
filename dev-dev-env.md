## Development environment (dev-env)
To run tests and development site the project uses "Woodby"
([repo](https://github.com/wodby/docker4wordpress),
[docs](https://wodby.com/docs/1.0/stacks/wordpress/local/))
with some adjustments.

See `Makefile` in the project root for shell commands.

### /etc/hosts
`127.0.0.1 ev.docker.local pma.ev.docker.local webgrind.ev.docker.local test.ev.docker.local`

### Links
- http://ev.docker.local:8000/ --- WordPress
- http://pma.ev.docker.local:8000/ --- PHPMyAdmin
- http://webgrind.ev.docker.local:8000/ --- WebGrind (XDebug profiles viewer)
- http://test.ev.docker.local:8000/ --- WP installation for tests (e2e)

### Credentials
- wp-admin: login: `admin`, password: `admin`

### Xdebug setup
To enable uncomment these lines:
```text
PHP_XDEBUG: 1
PHP_XDEBUG_MODE: debug
PHP_IDE_CONFIG: serverName=default
```

Mappings (in IDE) for mode=debug
- `{project root}` -> `/var/www/html/wp-content/plugins/entity-viewer/`
- `{project root}/custom/wp-core/` -> `/var/www/html/`
- `{project root}/tools/mu-plugins/` -> `/var/www/html/wp-content/mu-plugins/`

### VNC
```shell
sudo apt-get install tigervnc-common # for vncpasswd
sudo apt-get install tigervnc-viewer # for vncviewer
```

### Troubleshooting
Error `could not find an available, non-overlapping IPv4 address pool among the defaults to assign to the network`
- [SO answer](https://stackoverflow.com/questions/43720339/docker-error-could-not-find-an-available-non-overlapping-ipv4-address-pool-am) Try to disable VPN

### TODO
- wp-cli.phar + параметры запуска `PHP_IDE_CONFIG="serverName=default" XDEBUG_CONFIG="idekey=PHPSTORM" wp`
