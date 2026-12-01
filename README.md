# EDS Warranty Cards for Motherboard

EDS Warranty Cards is an optional community module for
[Motherboard](https://github.com/michaelstaake/Motherboard). It adds preparation,
preview, issuance, printing, and staff search for customer warranty cards linked
to work orders.

The module is maintained separately from Motherboard and is not bundled with the
core application. It does not depend on Motherboard's official `warranty` module.

## Features

- Revision-safe warranty-card drafts for work orders.
- Inventory positions and manually entered parts.
- Multiple work activities and configurable warranty periods.
- Formatted card numbers that preserve leading zeroes.
- Immutable issued-card snapshots and idempotent issuance.
- Customer-facing preview and A4 printing.
- Staff registry with search and pagination.
- Separate internal supplier information that is never printed for customers.
- Bulgarian and English interface translations.
- Local editor assets with no CDN dependency.

## Requirements

- Motherboard `26.100` or newer.
- PHP `8.4` or newer.
- A Motherboard installation using its supported MySQL or MariaDB database.

The module declares these minimum versions in
`eds-warranty-cards/index.php`. Known future incompatibilities may add an upper
version limit in a later release.

Starting with module version `0.12.2`, the Motherboard requirement uses the
current two-segment version scheme. Installations on an older four-segment
Motherboard release must upgrade Motherboard before updating this module.

## Installation

1. Back up the Motherboard database and application files.
2. Download a release archive from this repository and extract it.
3. Copy the complete `eds-warranty-cards` folder into
   `public_html/modules/` in the Motherboard installation.
4. Confirm that the resulting entry point is
   `public_html/modules/eds-warranty-cards/index.php`.
5. Sign in as an administrator and open **Settings -> Modules**.
6. Enable **Warranty Cards**, then open its settings and configure the issuer,
   warranty terms, and next card number.

The first request after activation runs the module-owned schema migrations. The
module creates and updates only tables prefixed with `eds_warranty_cards_`.

## Updating

Back up the database and the existing module folder before updating. Replace the
module code with the `eds-warranty-cards` folder from the new release while
preserving the folder name. Re-enabling or loading the updated module runs any
pending module schema migration without resetting issued cards, drafts, settings,
or the number counter.

Read the release notes before updating and verify that the installed Motherboard
and PHP versions satisfy the declared requirements.

## Documentation

Detailed behavior, data ownership, validation limits, routes, and test commands
are documented in [`eds-warranty-cards/README.md`](eds-warranty-cards/README.md).

## Development and testing

The complete test suite expects the module to be installed inside a compatible
Motherboard source checkout because it exercises the real core loader, routing,
authentication, CSRF protection, migrations, and layouts. Copy this repository's
`eds-warranty-cards` folder to the checkout's `public_html/modules/` directory,
then follow the test commands in the module's detailed README.

Database tests deliberately require an explicitly marked disposable MariaDB
server under `/tmp`; they refuse to run against an ordinary or production
database connection. The three Chromium layout checks are database-free.

## Support and security

This is a community module. Inclusion in Motherboard's module catalog is not an
endorsement or a security review. Review the source and test the module on a
staging installation before using it with production data.

Report reproducible problems through this repository's GitHub issue tracker. Do
not include customer information, credentials, database dumps, or other private
data in an issue.

## License

The module is distributed under the GNU General Public License version 3. See
[`LICENSE`](LICENSE). The bundled Quill distribution retains its own
BSD-3-Clause license and notices under
`eds-warranty-cards/assets/quill/`.
