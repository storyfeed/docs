# Versioning and Support

From 1.0.0, Storyfeed follows [Semantic Versioning](https://semver.org). This page says what semver covers here, what counts as a breaking change, and how long each release line is supported.

## What the Version Number Covers

Three surfaces are versioned. A breaking change to any of them needs a new major version.

1. **The payload contract.** The JSON a feed read returns, documented in the [payload contract](/reference/payload-contract). Within payload major 1, changes are additive only.
2. **The public PHP API.** The `Storyfeed` and `Story` facades, the feed builder, pending activities, story classes, the `Feedable` contract and its context objects, the published config keys and the Artisan commands.
3. **The database schema.** The tables, columns and indexes the published migrations create.

Anything marked `@internal`, and anything under `Storyfeed\Support` not documented as public, isn't covered and may change in any release.

## What Counts as a Breaking Change

**Payload:**

- Removing or renaming a key, or changing its type or meaning, is breaking.
- Adding a key, or a new value where the reference says renderers must tolerate unknown values, isn't.
- Cursors stay opaque: their encoding may change in any release, and a cursor from one release may be rejected by another.
- The shape of a group node is contract. Which activities curation groups together is policy, not contract, and may change in minor releases.

**PHP API:**

- Removing or renaming a public method, class or config key, or changing a signature in a way existing callers break on, is breaking.
- Adding methods, optional parameters or config keys isn't.
- Unknown methods stay errors. Nothing new hides behind `__call`.

**Schema:**

- Dropping or renaming a column or table, or changing a column's type, is breaking.
- Adding columns, tables or indexes isn't. An existing install gets them through a new idempotent upgrade migration, and the release notes say to publish and run it.

**Wording:** core writes no headline wording, so a change to wording an app wrote is never core's. A change to how core resolves headlines that changes an app's existing output is listed under **Changed** in the release notes. A change that removes wording an app relied on is breaking.

**Behaviour:** fixing a bug may change output that relied on the bug. Such fixes ship in patch or minor releases and are listed under **Fixed**.

## Release Types

- **Patch (1.0.x):** fixes and performance work. No new public API. May add an upgrade migration that only adds an index or column.
- **Minor (1.x.0):** new, additive public API and payload keys.
- **Major (x.0.0):** breaking changes, with an upgrade guide.

Every release has a changelog entry. Releases that add migrations say so at the top of the notes.

## Platform Support

- **Laravel:** the current major and the previous one.
- **PHP:** the versions the supported Laravel majors require, from PHP 8.4.
- **Databases:** SQLite, MySQL 8, MariaDB and PostgreSQL, each tested in CI on every pull request.

Dropping a Laravel or PHP version happens in a minor release, announced one minor release ahead.

## Release Line Support

- The latest minor of the current major gets fixes.
- When the next major ships, the previous major gets bug fixes for 6 months and security fixes for 12 months.

## Renderers

`storyfeed/ui` and `storyfeed/filament` version separately. Each states which core range it supports. A core minor that a renderer must widen its constraint for gets a renderer patch the same day.

## Deprecations

A public API is deprecated in a minor release, with a notice in the changelog and the docs. It's removed no earlier than the next major.
