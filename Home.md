## Other plugins
- https://wordpress.org/plugins/custom-field-finder/
- https://wordpress.org/plugins/post-meta-inspector/

## Related plugins
- https://wordpress.org/plugins/show-hidden-post-meta/
- Query monitor & extensions
- Debug bar & extensions

## Dependencies
- https://github.com/js-cookie/js-cookie
- https://github.com/joequery/Stupid-Table-Plugin
- https://github.com/lucatume/wp-browser

## Requirements
- PHP 7.3. The idea is to follow PHP's schedule:
    - https://www.php.net/supported-versions.php
    - https://www.php.net/eol.php
    - https://make.wordpress.org/core/handbook/references/php-compatibility-and-wordpress-versions/
    - https://wordpress.org/about/requirements/
    - https://wordpress.org/about/stats/
- Current or previous versions of WordPress core

## Search specification
- [x] search by fields: id, key, value
- [x] a query and a row content are matched in lower case
- [x] rows without pattern are hidden
- [ ] highlight found patterns in rows
- [ ] don't send form on Enter
- [x] don't break sorting, "pretty values"
- probably in the future:
    - fuzzy search
