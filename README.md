# ATRA Basement — Owner-Controlled Configuration Repository

Basement is the official static owner-control repository for
ATRA Antivirus (`ir.atra.security`).

It distributes signed configuration files. It is not an API server
and does not execute remote commands.

## Repository Information

- Repository: https://github.com/mehrdaddjavadi/basement
- Default branch: master
- Application ID: ir.atra.security
- Configuration schema: v1
- Current configuration revision: 2

## Official Files

| File | Purpose |
|---|---|
| control/v1/app-control.json | Owner configuration |
| control/v1/app-control.json.asc | Detached OpenPGP signature |
| control/v1/app-control.schema.json | JSON Schema |

## Raw URLs

Configuration:
https://raw.githubusercontent.com/mehrdaddjavadi/basement/master/control/v1/app-control.json

Detached signature:
https://raw.githubusercontent.com/mehrdaddjavadi/basement/master/control/v1/app-control.json.asc

Schema:
https://raw.githubusercontent.com/mehrdaddjavadi/basement/master/control/v1/app-control.schema.json

## Cryptographic Trust

ATRA verifies the exact downloaded configuration bytes
using its pinned Control OpenPGP public key.

Expected fingerprint:

899A42EBC1F4C4454BB99E6B24F9ACFD0921BD0F

The private key must remain exclusively in the owner's
local GPG keyring or protected offline key storage.

Never publish private keys, passwords, credentials,
user information, device identifiers, purchase data,
or telemetry in this repository.

## Configuration Policy

- Configuration revisions must increase monotonically.
- Only supported and compiled ATRA features may be authorized.
- Protected offline core functionality cannot be disabled remotely.
- User preferences and Android permissions remain independent.
- Premium features require separately verified Cafe Bazaar entitlement.
- Unimplemented roadmap features must remain disabled.
- Unsigned or invalid configurations must never be activated.

## Remote Data Policy

ATRA uses anonymous HTTPS GET requests to retrieve static files.

Automatic background refresh is governed by the signed
remote_data_policy and local user consent.

The default policy requires explicit user opt-in.

## Security

Basement does not distribute executable plugins,
remote shell commands, scripts, APK installations,
or arbitrary code.

All configuration updates must be validated and signed
with the dedicated Control key before publication.
