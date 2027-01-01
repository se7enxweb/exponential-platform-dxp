# Exponential Platform DXP v3.0 (metapackage, 6.0 line)

`se7enxweb/exponential-platform-dxp` is the Composer metapackage of **Exponential Platform DXP**, the open source Digital Experience Platform maintained by [7x](https://se7enx.com). Requiring it installs the whole platform at matching versions: the content repository and its persistence, the Admin UI, REST and GraphQL APIs, search, field types, HTTP cache, user management and the installer.

This branch, `6.0`, is **Exponential Platform DXP v3.0**:

- Based on the Ibexa Open Source 6.0 code base, with every package published under its se7enxweb name. Each package replaces its upstream `ibexa/*` (and older `ezsystems/*`) name, so bundles and code written for those names keep working.
- Runs on the 7x Synergy 8.2 line ([`se7enxweb/synergy`](https://packagist.org/packages/se7enxweb/synergy) `~8.2.4`), a drop-in for Symfony 8 under the same `Symfony\` namespaces. The metapackage requires it instead of the `symfony/*` packages it replaces, so every installation gets it automatically.
- PHP 8.4 to 8.7 (tested to 8.6; 8.4.1 or later). Every change is installed in CI on PHP 8.4, 8.5 and 8.6 on SQLite, and on MySQL 8.4 and PostgreSQL 17 on PHP 8.4 and 8.6. The asset build needs Node.js 24.11 or later.

## Installation

Create a project from the skeleton's 6.x line:

```bash
composer create-project se7enxweb/exponential-platform-dxp-skeleton my-project 6.x-dev
```

Or start from the 2.x line of the [ready-to-run starter](https://github.com/se7enxweb/exponential-platform-dxp-starter/tree/2.x), a built project that runs with PHP alone.

To add the platform to an existing Symfony 8 or Synergy 8 project, require the metapackage. Until 3.0.0.0 is tagged, use the development version of this branch:

```bash
composer require se7enxweb/exponential-platform-dxp:6.0.x-dev
```

Symfony Flex configures the project from the recipes in [se7enxweb/sevenx-recipes](https://github.com/se7enxweb/sevenx-recipes). Add its endpoint to `extra.symfony.endpoint` in `composer.json`, as the skeleton does.

## Packages

The metapackage requires the 6.x line of every one of these packages directly, so each upstream name resolves to its se7enxweb package.

| Package | Replaces |
|---------|----------|
| [`se7enxweb/admin-ui`](https://github.com/se7enxweb/admin-ui) | `ibexa/admin-ui` |
| [`se7enxweb/admin-ui-assets`](https://github.com/se7enxweb/admin-ui-assets) | `ibexa/admin-ui-assets` |
| [`se7enxweb/content-forms`](https://github.com/se7enxweb/content-forms) | `ibexa/content-forms` |
| [`se7enxweb/exponential-platform-dxp-core`](https://github.com/se7enxweb/core) | `ibexa/core` |
| [`se7enxweb/core-persistence`](https://github.com/se7enxweb/core-persistence) | `ibexa/core-persistence` |
| [`se7enxweb/core-search`](https://github.com/se7enxweb/core-search) | `ibexa/core-search` |
| [`se7enxweb/cron`](https://github.com/se7enxweb/cron) | `ibexa/cron` |
| [`se7enxweb/design-engine`](https://github.com/se7enxweb/design-engine) | `ibexa/design-engine` |
| [`se7enxweb/design-system-twig`](https://github.com/se7enxweb/design-system-twig) | `ibexa/design-system-twig` |
| [`se7enxweb/doctrine-schema`](https://github.com/se7enxweb/doctrine-schema) | `ibexa/doctrine-schema` |
| [`se7enxweb/doctrine-migrations`](https://github.com/se7enxweb/doctrine-migrations) | `ibexa/doctrine-migrations` |
| [`se7enxweb/fieldtype-matrix`](https://github.com/se7enxweb/fieldtype-matrix) | `ibexa/fieldtype-matrix` |
| [`se7enxweb/fieldtype-query`](https://github.com/se7enxweb/fieldtype-query) | `ibexa/fieldtype-query` |
| [`se7enxweb/fieldtype-richtext`](https://github.com/se7enxweb/fieldtype-richtext) | `ibexa/fieldtype-richtext` |
| [`se7enxweb/graphql`](https://github.com/se7enxweb/graphql) | `ibexa/graphql` |
| [`se7enxweb/http-cache`](https://github.com/se7enxweb/http-cache) | `ibexa/http-cache` |
| [`se7enxweb/i18n`](https://github.com/se7enxweb/i18n) | `ibexa/i18n` |
| [`se7enxweb/messenger`](https://github.com/se7enxweb/messenger) | `ibexa/messenger` |
| [`se7enxweb/notifications`](https://github.com/se7enxweb/notifications) | `ibexa/notifications` |
| [`se7enxweb/post-install`](https://github.com/se7enxweb/post-install) | `ibexa/post-install` |
| [`se7enxweb/rest`](https://github.com/se7enxweb/rest) | `ibexa/rest` |
| [`se7enxweb/search`](https://github.com/se7enxweb/search) | `ibexa/search` |
| [`se7enxweb/solr`](https://github.com/se7enxweb/solr) | `ibexa/solr` |
| [`se7enxweb/standard-design`](https://github.com/se7enxweb/standard-design) | `ibexa/standard-design` |
| [`se7enxweb/system-info`](https://github.com/se7enxweb/system-info) | `ibexa/system-info` |
| [`se7enxweb/translations`](https://github.com/se7enxweb/translations) | `ibexa/translations` |
| [`se7enxweb/twig-components`](https://github.com/se7enxweb/twig-components) | `ibexa/twig-components` |
| [`se7enxweb/user`](https://github.com/se7enxweb/user) | `ibexa/user` |

## Branches and release lines

| Branch | Line | Project skeleton | Starter | Stack |
|--------|------|------------------|---------|-------|
| [`5.x`](https://github.com/se7enxweb/exponential-platform-dxp/tree/5.x) | Exponential Platform DXP 5 (releases v0.0.0.x) | skeleton 2.x ([`5.x`](https://github.com/se7enxweb/exponential-platform-dxp-skeleton/tree/5.x)) | 1.x (`main`) | 7x Synergy 7.4 (Symfony 7.4 LTS), PHP 8.3 to 8.7 (tested to 8.6) |
| [`6.0`](https://github.com/se7enxweb/exponential-platform-dxp/tree/6.0) | Exponential Platform DXP v3.0 | skeleton 3.x ([`6.x`](https://github.com/se7enxweb/exponential-platform-dxp-skeleton/tree/6.x)) | [`2.x`](https://github.com/se7enxweb/exponential-platform-dxp-starter/tree/2.x) | 7x Synergy 8.2 (Symfony 8), PHP 8.4 to 8.7 (tested to 8.6) |
| [`5.x-LB`](https://github.com/se7enxweb/exponential-platform-dxp/tree/5.x-LB) | DXP 5 with the Legacy Bridge | | | the Exponential legacy kernel next to the platform |
| `6.x-LB` | DXP v3.0 with the Legacy Bridge | | | the Exponential legacy kernel next to the platform |
| `4.6`, `4.6.x-LB` | Exponential Platform DXP 4.6 lines | [v4x skeleton](https://github.com/se7enxweb/exponential-platform-v4x-dxp-skeleton) | | 7x Synergy 5.4 (Symfony 5.4), PHP 7.4 to 8.7 (tested to 8.6) |

The Legacy Bridge (`-LB`) branches add `se7enxweb/legacy-bridge` and the Exponential legacy kernel, so both kernels serve one database.

## Language bitmask

**How many content languages?** Core 6.0.0.9 and later have no fixed maximum number of content languages. 62 of them can
be the main language of content, because each of these is one bit of the mask; further ones are for translations. Core
4.6.33.10 and later, and core 5.1.7 and later in Exponential Platform Legacy 5, can do this too. Older versions and all
other lines have at most 62 content languages. The further ones need an Exponential on the same database: they are
switched on there, in its development version (main branch), and only when every platform on this database has one of
the versions named here. Do not switch them on yet for a public site on Oracle, SQL Server or MongoDB. The guide of the
core: [More than 62 content languages](https://github.com/se7enxweb/core/blob/6.x/doc/content-languages.md).

`se7enxweb/exponential-platform-dxp-core` 6.x keeps the language bitmask that upstream 6.0 removed: the `language_mask` columns, the always-available bit in `language_id`, the mask generator and power-of-two language ids. The Exponential legacy kernel and Netgen TagsBundle share the database with the platform and read those bitmasks, so the 6.x line stores languages the way they expect. The upstream migrations that remove the bitmask (the translation tables and foreign keys, dropping the mask columns and renumbering the language ids) are not part of the 6.x line, and a database that has already run them is not supported. See the core's [UPGRADE.md](https://github.com/se7enxweb/core/blob/6.x/UPGRADE.md) and [CHANGELOG.md](https://github.com/se7enxweb/core/blob/6.x/CHANGELOG.md).

## Documentation and support

- Documentation: [doc.exponential.earth](https://doc.exponential.earth)
- 7x: [se7enx.com](https://se7enx.com)
- Issues: [GitHub issues](https://github.com/se7enxweb/exponential-platform-dxp/issues)

## Credits and license

Copyright (C) 1998 - 2026 Exponential Foundation and 7x; All rights reserved.

Exponential Platform DXP v3.0 builds on Ibexa Open Source 6.0 by Ibexa AS, used under the GNU General Public License, version 2. The 7x changes are released under the GNU General Public License, version 2 or (at your option) any later version. See [LICENSE](LICENSE) and [COPYRIGHT](COPYRIGHT).

## Custom tags

Rich text custom tags come from the Exponential Platform custom tag library
([`se7enxweb/exponential-platform-custom-tags-bundle`](https://github.com/se7enxweb/exponential-platform-custom-tags-bundle), branch 6.x): ready-made tags with typed
attributes, nesting rules, English and German labels and accessible templates. See
[doc/custom-tags.md](doc/custom-tags.md) (Deutsch: [doc/ger-de/custom-tags.md](doc/ger-de/custom-tags.md)).
