# Exponential Platform DXP 5 (metapackage, 5.x line)

`se7enxweb/exponential-platform-dxp` is the Composer metapackage of **Exponential Platform DXP**, the open source Digital Experience Platform maintained by [7x](https://se7enx.com). Requiring it installs the whole platform at matching versions: the content repository and its persistence, the Admin UI, REST and GraphQL APIs, search, field types, HTTP cache, user management and the installer.

This branch, `5.x`, is **Exponential Platform DXP 5**. Its releases are v0.0.0.x; the newest is v0.0.0.6.

- Based on the Ibexa Open Source 5.0 code base. Every platform package is the se7enxweb version (the 5.0.11.1 forks and `se7enxweb/exponential-platform-dxp-core` 5.1), on 7x Synergy 7.4; no upstream `ibexa/*` package is installed.
- Runs on the 7x Synergy 7.4 line ([`se7enxweb/synergy`](https://packagist.org/packages/se7enxweb/synergy) `~7.4.28`), a drop-in for Symfony 7.4 LTS under the same `Symfony\` namespaces. The metapackage requires it instead of the `symfony/*` packages it replaces.
- PHP 8.3 to 8.7 (tested to 8.6). Every change is installed and checked in CI on PHP 8.3, 8.4, 8.5 and 8.6 on SQLite, and on MySQL 8.4 and PostgreSQL 17 on PHP 8.3 and 8.6: a real project from the skeleton, the database install, the front page and the admin login.

## Installation

Create a project from the skeleton (v2.0.0.7 or later):

```bash
composer create-project se7enxweb/exponential-platform-dxp-skeleton my-project
```

Or start from the [ready-to-run starter](https://github.com/se7enxweb/exponential-platform-dxp-starter), a built project that runs with PHP alone.

To add the platform to an existing Symfony 7.4 or Synergy 7.4 project, require a release or the development version of this branch:

```bash
composer require se7enxweb/exponential-platform-dxp:~0.0.0.6
composer require se7enxweb/exponential-platform-dxp:5.x-dev
```

Symfony Flex configures the project from the recipes in [se7enxweb/sevenx-recipes](https://github.com/se7enxweb/sevenx-recipes). Add its endpoint to `extra.symfony.endpoint` in `composer.json`, as the skeleton does.

## Packages

| se7enxweb package | Version |
|-------------------|---------|
| `se7enxweb/system-info` | `~5.0.x-dev` |
| `se7enxweb/admin-ui` | `^5.0.5.0` |
| `se7enxweb/admin-ui-assets` | `5.0.0.x-dev` |
| `se7enxweb/exponential-platform-dxp-core` | `^5.0.1.0` |
| `se7enxweb/fieldtype-richtext` | `5.0.x-dev` |
| `se7enxweb/rest` | `^5.0.11.0` |

The other packages come from Ibexa Open Source 5.0: `ibexa/doctrine-schema`, `ibexa/content-forms`, `ibexa/core-persistence`, `ibexa/core-search`, `ibexa/cron`, `ibexa/design-engine`, `ibexa/fieldtype-matrix`, `ibexa/fieldtype-query`, `ibexa/graphql`, `ibexa/http-cache`, `ibexa/i18n`, `ibexa/messenger`, `ibexa/notifications`, `ibexa/post-install`, `ibexa/search`, `ibexa/solr`, `ibexa/standard-design`, `ibexa/twig-components`, `ibexa/user`.

## Branches and release lines

| Branch | Line | Project skeleton | Starter | Stack |
|--------|------|------------------|---------|-------|
| [`5.x`](https://github.com/se7enxweb/exponential-platform-dxp/tree/5.x) | Exponential Platform DXP 5 (releases v0.0.0.x) | skeleton 2.x ([`5.x`](https://github.com/se7enxweb/exponential-platform-dxp-skeleton/tree/5.x)) | 1.x (`main`) | 7x Synergy 7.4 (Symfony 7.4 LTS), PHP 8.3 to 8.7 (tested to 8.6) |
| [`6.0`](https://github.com/se7enxweb/exponential-platform-dxp/tree/6.0) | Exponential Platform DXP v3.0 | skeleton 3.x ([`6.x`](https://github.com/se7enxweb/exponential-platform-dxp-skeleton/tree/6.x)) | [`2.x`](https://github.com/se7enxweb/exponential-platform-dxp-starter/tree/2.x) | 7x Synergy 8.2 (Symfony 8), PHP 8.4 to 8.7 (tested to 8.6) |
| [`5.x-LB`](https://github.com/se7enxweb/exponential-platform-dxp/tree/5.x-LB) | DXP 5 with the Legacy Bridge | | | the Exponential legacy kernel next to the platform |
| `6.x-LB` | DXP v3.0 with the Legacy Bridge | | | the Exponential legacy kernel next to the platform |
| `4.6`, `4.6.x-LB` | Exponential Platform DXP 4.6 lines | [v4x skeleton](https://github.com/se7enxweb/exponential-platform-v4x-dxp-skeleton) | | 7x Synergy 5.4 (Symfony 5.4), PHP 7.4 to 8.7 (tested to 8.6) |

The Legacy Bridge (`-LB`) branches add `se7enxweb/legacy-bridge` and the Exponential legacy kernel, so both kernels serve one database. The `master` branch was renamed to `5.x` in December 2026; skeleton v2.0.0.7 and later require `5.x-dev` or a release.

## Documentation and support

- Documentation: [doc.exponential.earth](https://doc.exponential.earth)
- 7x: [se7enx.com](https://se7enx.com)
- Issues: [GitHub issues](https://github.com/se7enxweb/exponential-platform-dxp/issues)

## Credits and license

Copyright (C) 1998 - 2026 Exponential Foundation and 7x. All rights reserved.

Exponential Platform DXP 5 builds on Ibexa Open Source 5.0 by Ibexa AS, used under the GNU General Public License, version 2. The 7x changes are released under the GNU General Public License, version 2 or (at your option) any later version. See [LICENSE](LICENSE) and [COPYRIGHT](COPYRIGHT).

## Custom tags

Rich text custom tags come from the Exponential Platform custom tag library
([`se7enxweb/exponential-platform-custom-tags-bundle`](https://github.com/se7enxweb/exponential-platform-custom-tags-bundle), branch 5.x): ready-made tags with typed
attributes, nesting rules, English and German labels and accessible templates. See
[doc/custom-tags.md](doc/custom-tags.md) (Deutsch: [doc/ger-de/custom-tags.md](doc/ger-de/custom-tags.md)).
