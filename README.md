# ATRA Basement — Owner Control Repository

This repository contains public, static owner-controlled configuration for ATRA.
It is not an API server and must never contain secrets, private keys, credentials,
user data, device identifiers, private messages, or telemetry.

## First publication

The repository root must contain this layout:

```text
README.md
control/
  v1/
    app-control.json
    app-control.schema.json
    app-control.json.asc   # create only after provisioning the real signing key
```

The initial `app-control.json` uses the currently observed ATRA `versionCode` 1.
Before changing application release information, verify the actual release build.

## Trust requirement

ATRA must fetch the JSON bytes for connectivity diagnostics, but it must NOT apply
an unsigned configuration. Create `app-control.json.asc` with the dedicated ATRA
Remote Control OpenPGP signing key after the public key has been provisioned into
an ATRA release. Never upload the private key.

## Exact raw file URL

https://raw.githubusercontent.com/mehrdaddjavadi/basement/main/control/v1/app-control.json

The `raw.githubusercontent.com` host serves individual files, not directory listings.
