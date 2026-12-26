# Exponential Platform DXP (Open Source) Symfony Flex metapackage

This is a metapackage for Symfony Flex-based Eponential Platform DXP (Stable; Open Source) installation.

## Requirements

PHP 8.3 to 8.7 (tested to 8.6), on the 7x Synergy 7.4 line ([`se7enxweb/synergy`](https://packagist.org/packages/se7enxweb/synergy)
`~7.4.28`), a drop-in for Symfony 7.4 LTS that the metapackage requires instead of the `symfony/*` packages it replaces.
Every change is installed and checked in CI on PHP 8.3, 8.4, 8.5 and 8.6 on SQLite, and on MySQL 8.4 and PostgreSQL 17
on PHP 8.3 and 8.6 (a real project from the skeleton: install, database install, front page and admin login).

## Installation

To install the latest version of 7x Eponential Platform DXP (Stable; Open Source), create a new project from [se7enxweb/exponential-platform-dxp-skeleton](https://github.com/se7enxweb/exponential-platform-dxp-skeleton):

```
composer create-project se7enxweb/exponential-platform-dxp-skeleton
```

Learn more about our commercial product - [7x Eponential DXP](https://www.ibexa.co/products).

## COPYRIGHT
Copyright (C) 1998 - 2026 Exponential Foundation and 7x. All rights reserved.

Copyright (C) 1999-2025 Ibexa AS (formerly eZ Systems AS). All rights reserved.

## LICENSE
This source code is available separately under the following licenses:

A - Ibexa Business Use License Agreement (Ibexa BUL),
version 2.4 or later versions (as license terms may be updated from time to time)
Ibexa BUL is granted by having a valid Ibexa DXP (formerly eZ Platform Enterprise) subscription,
as described at: https://www.ibexa.co/product
For the full Ibexa BUL license text, please see:
https://www.ibexa.co/software-information/licenses-and-agreements (latest version applies)

AND

B - GNU General Public License, version 2
Grants an copyleft open source license with ABSOLUTELY NO WARRANTY. For the full GPL license text, please see:
https://www.gnu.org/licenses/old-licenses/gpl-2.0.html

## Custom tags

Rich text custom tags come from the Exponential Platform custom tag library
([`se7enxweb/exponential-platform-custom-tags-bundle`](https://github.com/se7enxweb/exponential-platform-custom-tags-bundle), branch 5.x): ready-made tags with typed
attributes, nesting rules, English and German labels and accessible templates. See
[doc/custom-tags.md](doc/custom-tags.md) (Deutsch: [doc/ger-de/custom-tags.md](doc/ger-de/custom-tags.md)).
