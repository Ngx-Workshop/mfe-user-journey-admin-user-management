# User management development

Use Node compatible with Angular 21 (the deployment workflow uses Node 22),
`npm ci`, the checked-in lockfile and a local Chrome installation for Karma.

| Command | Purpose |
| --- | --- |
| `npm run build` | Production bundle with same-origin metadata API |
| `npm run watch` | Development watch with localhost:3004 metadata API |
| `npm run serve:bundle` | Serve the built remote on port 4201 with CORS |
| `npm run dev:bundle` | Development watch and bundle server |
| `npm run watch:hosted-api` | Development watch using current same-origin host APIs |
| `npm run test:ci` | Discover and run real specs under testing in ChromeHeadless |
| `npm run check:layout` | Check feature organization and mirrored test folders |

The shell owns routing and authentication; root App is intentionally empty.
Use the shell's existing browser-local remote override for port 4201 when already
configured. A static bundle server cannot proxy requests sent to the hosted shell.

## Environment selection

`environment.ts` keeps `/api/user-metadata`. Angular's development replacement uses
`http://localhost:3004/user-metadata`, analogous to the document editor's local API.
Assessment history continues to use the authenticated hosted service in both modes.
`--configuration development,hosted-api` clears the replacement for development
against the existing host backend; it does not enable production optimizations.

The local backend setup is now implemented in service-user-metadata. With MongoDB
on 127.0.0.1:27017, run `npm run seed:local` then `npm run start:local` in that service.
It binds to 127.0.0.1:3004, uses only user_metadata_local, permits the shell origin,
and supplies a synthetic local admin. Local role changes never sync to hosted auth.
No production records are copied. Three synthetic users are provided for development.
The served dist bundle now uses the normal development environment (local API).

The shell still needs its browser-local remote override set to port 4201. Once
selected, use `npm run dev:bundle` for local API development. The `hosted-api` overlay
remains available for deliberately working with the existing host API. See the
service's docs/local-development.md for isolation rules and verification commands.

Build checks should use isolated output paths while a watch/server is active:
`npm run build -- --output-path /tmp/user-management-production-check`.
Tests use isolated HTTP responses, not production mutations. No lint command is
configured. Angular 21 with federation/build tooling 20 is an inherited constraint.

## Production bundle verification

The build pins `@angular/build` and `@angular-devkit/build-angular` to 21.2.27
and uses one Webpack version (5.105.2) for Angular and module federation.
Webpack 5.107.0 changed shared-module identifiers, which makes
`license-webpack-plugin` 4.0.2 crash when extracting production licenses.
Upgrade the builders and remove the Webpack override together once the license
extractor supports the new format. Verify that the production build still emits
`3rdpartylicenses.txt` and that `npm run test:bundle` passes.

`npm run test:bundle` evaluates the built Component and Routes exposures before deployment.
`npm run test:bundle-watch` checks an initial production compilation and two incremental
compilations with isolated temporary output. These checks validate emitted code loading;
they do not replace authenticated shell/browser integration. See
[the investigation](../specs/002-production-federation/handoff.md) for the older
MatButtonBase export failure and current bundle hashes.

## Account provisioning and migration verification

The declared design-system 21.0.10 dependency is now installed and locked. User-owned
manifest/federation edits are preserved. Shared shell runtime must provide the same
compatible package; its root theme emits overlay policy. No local overlay fixes or
private Material selectors are added.

Keep the two existing local processes running, plus service-auth's
npm run start:admin-local on loopback:3005. This creates real local identities in
an isolated auth_users_local database. Hosted production auth is never called by
metadata local mode. Production requires the additive auth+metadata endpoints and
indexes described in the service provisioning guides before deploying this remote.

New create UI tests cover password mismatch/weak credentials, early-submit rejection,
step retention, exact payload, stable retry ID, duplicate/pending navigation guards
and host-relative UUID completion. Details tests cover role failure/draft retention,
confirmation/cancel, deletion locking/navigation and assessment independence.
The watch regression now touches the active action component instead of the removed
particle hero, ensuring all three builds exercise actual graph changes.
