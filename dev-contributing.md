## Development environment (dev-env)
To run tests and development site the project uses "Woodby"
([repo](https://github.com/wodby/docker4wordpress),
[docs](https://wodby.com/docs/1.0/stacks/wordpress/local/))
 with some adjustments.

```shell
# Run from scratch (up)
# To start
# To stop
# To delete (down)
# run tests
```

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
