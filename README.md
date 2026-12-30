# Exponential Platform DXP 3.3

`se7enxweb/exponential-platform-dxp` 3.3 is the Composer metapackage of the eZ Platform 3.3 open source stack, built from 7x packages only: the se7enxweb kernel, admin UI, REST, GraphQL, rich text and the other platform packages, on 7x Synergy 5.4. Requiring it installs no upstream `ezsystems/*` or `ibexa/*` package.

## Installation

```
composer require se7enxweb/exponential-platform-dxp:^3.3.44.1
```

Twig and JWT come from the 7x forks on every PHP version: `se7enxweb/twig` 3.19 (Twig 3.x for PHP 8.0, with the security fixes of Twig 3.26 to 3.32.1 backported; 3.19.4 carries those of 3.32.1) and `se7enxweb/jwt` 4.3 (lcobucci/jwt 4.x with the fix of GHSA-g3gx-p6xp-9gxq backported; the fixed upstream 5.6.2 needs PHP 8.2). Both replace the upstream package at their own version, so Composer's security blocking still reports the upstream advisories for them: a project carries the fork evidence in its `config.policy.advisories.ignore-id`, as Exponential Platform Legacy 3.3 and Nexus 1.1 do.

The Twig 3.32.1 advisories need these four entries, with the evidence "Fixed in se7enxweb/twig 3.19.4, which backports the upstream fix of Twig 3.32.1 to the 3.19 line": PKSA-f86z-x44d-xqqr (CVE-2026-156285, blocks of embed tags and the enclosing autoescape strategy), PKSA-z3tt-2wwq-j9dq (CVE-2026-156286, macros and the enclosing autoescape strategy), PKSA-rgff-47cp-r7qy (CVE-2026-156287, interleaved sandboxed renders) and PKSA-hw1r-dr9r-zdcm (CVE-2026-156288, the sandbox `__toString()` check on operator results).

`se7enxweb/oss` 3.3 is kept as the reference copy of the upstream package list; projects require this metapackage.

## COPYRIGHT
Copyright (C) 1998 - 2026 Exponential Foundation and 7x; All rights reserved.

Copyright (C) 1999-2021 Ibexa AS (formerly eZ Systems AS). All rights reserved.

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
([`se7enxweb/exponential-platform-custom-tags-bundle`](https://github.com/se7enxweb/exponential-platform-custom-tags-bundle), branch 3.x): ready-made tags with typed
attributes, nesting rules, English and German labels and accessible templates. See
[doc/custom-tags.md](doc/custom-tags.md) (Deutsch: [doc/ger-de/custom-tags.md](doc/ger-de/custom-tags.md)).
