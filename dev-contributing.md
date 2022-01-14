## Development environment (dev-env)
To run tests and development site the project uses "Woodby"
([repo](https://github.com/wodby/docker4wordpress),
[docs](https://wodby.com/docs/1.0/stacks/wordpress/local/))
 with some adjustments.

See `Makefile` in the project root for shell commands.

### /etc/hosts
`127.0.0.1 ev.docker.localhost pma.ev.docker.localhost webgrind.ev.docker.localhost`

### Links
- http://ev.docker.localhost:8000/ --- WordPress
- http://pma.docker.localhost:8000/ --- PHPMyAdmin
- http://webgrind.ev.docker.localhost:8000/ --- WebGrind (XDebug profiles viewer)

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

### Troubleshooting
Error `could not find an available, non-overlapping IPv4 address pool among the defaults to assign to the network`
- [SO answer](https://stackoverflow.com/questions/43720339/docker-error-could-not-find-an-available-non-overlapping-ipv4-address-pool-am) Try to disable VPN

### TODO
- wp-cli.phar + параметры запуска `PHP_IDE_CONFIG="serverName=default" XDEBUG_CONFIG="idekey=PHPSTORM" wp`

## How to release
A version looks like `1.2.3` (semver).

- change version in the entry PHP-file, `readme.txt`
- add change-notes of a new version to `CHANGELOG.md` and `readme.txt`
- commit
- `git checkout {release-branch/commit}`
- `git tag -a {version} -m "{version}"`
- `git push origin {version}`
- make release on Github
    - `make release`
    - rename a result zip-file to the template `wp-meta-viewer.{version}.zip`
    - attach a result zip-file to a release on Github
    - add a link to a milestone's issues to a release on Github

Changelog tags: `New`, `Enhancement`, `Tweak`, `Fix`, `Dev`, `i18n`, `Maintenance`, 
`Security`, `Critical`, `Requirements`
