# Exponential Platform on eZ Platform 2.5 (metapackage, 2.5 line)

`se7enxweb/exponential-platform-dxp` is the Composer metapackage of the platforms maintained by [7x](https://se7enx.com). This branch, `2.5`, installs the **eZ Platform 2.5 generation** (kernel 7.5) from 7x packages only, at matching versions: the content repository, the Admin UI, REST and GraphQL, Solr search, the RichText and Matrix field types, HTTP cache, cron, user management and the installer.

- Versions are `2.5.32.N`: the last upstream eZ Platform 2.5 release, v2.5.32, plus a fourth position that counts the 7x releases on top of it.
- Every package is a se7enxweb package. Forks that are required by upstream names elsewhere replace those names (`ezsystems/*`, `netgen/*`, `ibexa/*`), so bundles written for them keep working and the upstream package is never installed next to its fork.
- Runs on the 7x Synergy 3.4 line ([`se7enxweb/synergy`](https://packagist.org/packages/se7enxweb/synergy) `~3.4.62`), a drop-in for Symfony 3.4 with the security fixes backported, and the 7x Twig 2 line.
- PHP 7.4 and 8.x.
- Twig comes from the 7x Twig 2 fork, `se7enxweb/twig` `^2.16.7`, which backports the security fixes of upstream Twig up to 3.32.1. Because it replaces `twig/twig` at its own version, Composer still reports the upstream Twig advisories for it, so a project lists them with the fork evidence in its own `config.policy.advisories.ignore-id` (ignores in a dependency have no effect), as Exponential Platform Legacy 2.5 and Nexus 1.0 do. For the advisories of 2026-12-21 these are PKSA-f86z-x44d-xqqr (CVE-2026-156285), PKSA-z3tt-2wwq-j9dq (CVE-2026-156286), PKSA-rgff-47cp-r7qy (CVE-2026-156287) and PKSA-hw1r-dr9r-zdcm (CVE-2026-156288), fixed in se7enxweb/twig 2.16.7.

## Installation

Projects require the platform only through this metapackage, one line per platform version:

```json
"require": {
    "se7enxweb/exponential-platform-dxp": "~2.5.32.1"
}
```

[Exponential Platform Nexus](https://github.com/se7enxweb/exponential-platform-nexus) 1.0 is the ready-made project on this line.

Composer's security blocking stays on. Advisories that are filed against the upstream names a 7x fork replaces (for example `symfony/*` 3.4, fixed in Synergy 3.4) are ignored in the project's `config.policy.advisories.ignore-id` only with an entry naming the fork release that carries the fix.

## COPYRIGHT
Copyright (C) 1998 - 2026 Exponential Foundation and 7x; All rights reserved.

Copyright (C) 1999-2026 7x (se7enx.com), and Ibexa AS (formerly eZ Systems AS) for the original eZ Platform code. All rights reserved.

## LICENSE
This metapackage and the eZ Platform 2.5 packages it installs are available under the GNU General Public License, version 2 (GPL-2.0-only). See the LICENSE file.

## Custom tags

Rich text custom tags come from the Exponential Platform custom tag library
([`se7enxweb/exponential-platform-custom-tags-bundle`](https://github.com/se7enxweb/exponential-platform-custom-tags-bundle), branch 2.x): ready-made tags with typed
attributes, nesting rules, English and German labels and accessible templates. See
[doc/custom-tags.md](doc/custom-tags.md) (Deutsch: [doc/ger-de/custom-tags.md](doc/ger-de/custom-tags.md)).
