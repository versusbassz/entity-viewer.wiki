## Similar plugins
- https://wordpress.org/plugins/display-metadata/ (github: [old](https://github.com/trasweb/DisplayMetadata/), [new](https://github.com/manuelcanga/DisplayMetadata/))
    - 0 stars, 30+ installs active, 204 installs overall
    - the cool UI idea for displaying of structured (serialized) data
- https://wordpress.org/plugins/custom-field-finder/
    - no github, 1k+ installs active, 7k installs overall
- https://wordpress.org/plugins/post-meta-inspector/ ([github](https://github.com/Automattic/Post-Meta-Inspector))
    - 42 stars, 3k+ installs active, 51k installs overall
- https://wordpress.org/plugins/post-meta-viewer/
    - no github, 40 installs active, 382 installs overall
- JSM plugins
    - https://wordpress.org/plugins/jsm-show-post-meta/ ([github](https://github.com/jsmoriss/jsm-show-post-meta))
        - 1 star, 3k+ installs active, 23k installs overall
    - https://wordpress.org/plugins/jsm-show-user-meta/ ([github](https://github.com/jsmoriss/jsm-show-user-meta))
        - 2 stars, 1k+ installs active, 12k installs overall
    - https://wordpress.org/plugins/jsm-show-term-meta/ ([github](https://github.com/jsmoriss/jsm-show-term-meta))
        - 2 stars, 200+ installs active, 5k installs overall
    - https://wordpress.org/plugins/jsm-show-comment-meta/ ([github](https://github.com/jsmoriss/jsm-show-comment-meta))
        - 0 stars, <10 installs active, 295 installs overall

## Related plugins
- https://wordpress.org/plugins/show-hidden-post-meta/
- Query monitor & extensions
    - [wp.org](https://wordpress.org/plugins/query-monitor/), [github](https://github.com/johnbillion/query-monitor/), [official site](https://querymonitor.com/)
- Debug bar & extensions
- https://wordpress.org/plugins/custom-metadata/ ([github](https://github.com/Automattic/custom-metadata))

## Dependencies
- https://github.com/js-cookie/js-cookie
- https://github.com/lucatume/wp-browser
- React / Babel / Webpack
    - https://www.npmjs.com/package/classnames

Used earlier:
- https://github.com/joequery/Stupid-Table-Plugin (jquery plugin, abaddoned, removed in v0.2.0)

## Requirements
- PHP 7.3. The idea is to follow PHP's schedule:
    - https://www.php.net/supported-versions.php
    - https://www.php.net/eol.php
    - https://make.wordpress.org/core/handbook/references/php-compatibility-and-wordpress-versions/
    - https://wordpress.org/about/requirements/
    - https://wordpress.org/about/stats/
- Current version of WordPress core and the previous one. For example, if for now the current WP version is `5.7`, so the supported versions are `5.6` and `5.7`

## Naming
- WP PHP filters: `vsm/example_of_filter_name/second_level` --- ACF style
- CSS classes: `vsm-name-of-class`

## Search specification
- [x] search by fields: meta_id, key, value
- [x] a query and a row content are matched in lower case
- [x] rows without a query are hidden
- [x] highlight found queries in rows [#23](https://github.com/versusbassz/wp-meta-viewer/issues/23)
- [x] don't send a form on pressed "Enter" key
- [x] don't break sorting, "pretty values"

Probably in the future:
- fuzzy search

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

Changelog tags: `New`, `Enhancement`, `Tweak`, `Fix`, `Dev`, `i18n`, `Maintenance`, `Security`