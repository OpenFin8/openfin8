# AGENTS.md - OpenFin8 Operating Rules

> Binding for all AI agent work opened in the `openfin8/` repo. Inherits the
> platform rules from the aggregation root `../AGENTS.md` (the canonical
> file); this file carries the shared digest below plus the openfin8-specific
> facts and invariants. Nothing here loosens a platform rule.


## Identity and kind

- Domain unit: **vertical**. GitHub org: `OpenFin8`.
- Group version: **no VERSION file, by intent** (state recorded here; do
  not add one without an owner decision).
- Facades: platform `sentin8` git tag `sdk-v1.0.6`; the kernel crate
  `openfin8-core` (its own repo, lib-only); country services link the
  **bank8 facade** (`bank8 = { git = "https://github.com/Bank8-dev/bank8-sdk",
  tag = "bank8-v1.0.1" }`) - there is no `openfin8-sdk` facade yet.
- Registry: `catalog.json` + `site-openfin8.json` (group root).

## Repository map

| Repo | Role |
|---|---|
| `openfin8-core/` | Kernel crate (lib): CSDF consent contracts, data minimization, provider-profile types shared by every country adapter |
| Country adapters: `openfin8-ca/` `openfin8-us/` `openfin8-uk/` `openfin8-eu/` `openfin8-ksa/` `openfin8-au/` `openfin8-br/` | One repo per jurisdiction (registered `openfin8:{country}`); `openfin8-br` is designed-only (empty services list) |
| `openfin8-eopenca/` | Flutter app for the Canada journey (`apps` fragment) |
| `openfin8-site/` | Public site (`site-openfin8.json`) |
| `openfin8-e2e/` | Playwright suite (Canada recipient journey) |

Note: the app `openfin8-eopenca` enrolls under the vertical's fleet per its
registration; the group Makefile's enroll covers repo dirs.

## Build, run, and enroll

- Group make targets: `build` (= `build-core` -> `build-services`),
  `build-core`, `build-services`, `test`, `clean`, `status`, `enroll`,
  `start`. **No `stop` target exists** - stopping rides the platform/platf
orm-group wrapper (`make stop` at the tree root or the platform group).
- Compile only via make targets; stamped builds; no direct `cargo` calls.
- Dependency direction: country adapters depend on `openfin8-core` +
  `sentin8` + `bank8` facades, all by git tag. No path deps, no `[patch]`
  overrides anywhere in this group.

## Registration contract

- `catalog.json` entries per country service (`openfin8:{country}`).
- `site-openfin8.json` registers the site surface.
- Per-service scopes/triggers/SQL/roles from the adapters'
  `--print-registration`, applied by `vertical init` + `vertical enroll`.

## Testing

- `openfin8/openfin8-e2e/` (Playwright, headed, failfast): `make install`
  (pnpm frozen + Chromium), `make lint`, `make test` (the Canada recipient
  journey; server up first via the tree root `make start`), `make report`,
  `make clean`.
- Consent enforcement is part of the e2e contract: a provider request
  without consent must fail in the journey specs.

## Group invariants

1. **Consent checks on every provider request; CSDF data minimization.**
   Never store raw access tokens or private keys in DB rows
   (`design/sentin8-openfin8-vertical-split-design.md` at the tree root).
2. The country-adapter split is jurisdiction-scoped: an adapter owns only
   its jurisdiction's regulator/CA/provider profiles; shared behavior lives
   in `openfin8-core`, never copy-pasted per country.
3. `openfin8-br` stays designed-only until its implementation story lands -
   do not bootstrap it as a "stub service".
4. The bank8-facade link is a deliberate dependency (open banking rides the
   bank8 contracts); changing it is an owner decision, not a refactor.

## Documentation map

- Group level: `README.md`, `DESIGN.md`, `BUSINESS.md`, `catalog.json`,
  `site-openfin8.json`; the split design is the tree-root
  `design/sentin8-openfin8-vertical-split-design.md`; per-country DESIGN.md
  docs are delta docs over the US design - keep that convention.
- Per repo: `README.md` + `DESIGN.md` + `BUSINESS.md` (+ `PRODUCT.md`,
  `SECURITY.md` where carried), per `documents.md`.

<!-- AGENTS-DIGEST-START -->
## Platform Rules Digest

The binding rule set, restated compactly. This block is the embeddable
source of truth: every domain-unit group (`{group}/AGENTS.md` in each
vertical and extension repo) carries it verbatim - verified by
`scripts/check-agents-md.sh`. The sections below the digest expand these
rules; when the digest and a long section disagree, the long section wins
and the digest is repaired.

- **English only** in all communication and all written artifacts.
- **No em/en-dash** (U+2014/U+2013) in any repo artifact - use a spaced
  plain hyphen. Range and compound hyphens keep plain `-`.
- **No machine-absolute paths** (`/home/...`, `/Users/...`, drive letters)
  in any artifact - repo-relative or runtime-resolved references only;
  dependency pins by git tag, never local path deps or `[patch]` shims.
- **Scratch files only under `/tmp/`** (system temp, never tracked); never
  pipe raw output into the transcript - redirect to a `/tmp/` file, then
  read a small window.
- **Terminal discipline**: no `!` inside double quotes; check every
  command's result before continuing; chain defensively.
- **Design-first**: no implementation without a design-doc update + a
  `backlog.md` story + the service `README.md`/`DESIGN.md`/`BUSINESS.md`
  refresh, in the same change as the code. Comments reference `DESIGN.md`.
- **Documentation follows `documents.md`**: greenfield, reality over plans,
  no migrations/history/dates in docs, rustdoc standard for public items.
- **No service counts and no implementation-language names** in doc/site
  prose ("eleven services", "Rust service", "Built with Rust" badges are
  banned); literal make targets, file names, and code-fence hints are fine.
- **Target state only** - no phases, waves, transitional defaults, or
  partial ships.
- **SDK version discipline**: platform SDK is `1.0.x`; only the patch
  component changes without owner approval; pins propagate by git tag.
- **Event names**: `vertical:service:resource:operation`, colon-separated,
  no dots. Scope names follow the same shape.
- **Zero vertical references in the platform group**; verticals never touch
  the platform database; every cross-service edge rides one of the four
  planes (`acme`/`auth`/`sys`/`bus`), one-way, never on the request path.
- **Restarts/deploys only via the group Makefile wrappers** (Sentin8:Captain
  under the hood); no `pkill`/`kill`/direct CLI when a make target exists.
- **Compile only via make targets** (`make build` at group root, the
  service repo's `make build`); never run `cargo build/check/clippy`
  directly; a warning-emitting build is not acceptable.
- **No migration code** - greenfield; change the `CREATE TABLE` schema and
  structs, re-run init; `sqlx::query!` caches are committed per repo.
- **E2E is UI-only** through the browser + BFF proxy; no direct SQL, no
  direct backend calls, no auth bypass in tests.
- **Tenant isolation is mandatory**: RLS + `FORCE ROW LEVEL SECURITY` on
  every tenant table, `set_tenant_context` awaited on the same connection,
  explicit `env_id` filters, Shield (`sentin8-policy`) decides authorization
  from live-resolved roles, `scope` only pre-filters.
- **Persistence via Sentin8:DB / Sentin8:Storage only**; secrets as
  references; capped connection pools; each service its own schema, its own
  PostgreSQL role - cross-schema reads declared `cross_schema_grants`,
  never blanket.
- **Service data access order**: membus refresh → Bus event → owner HTTP
  API; never another service's tables; events self-contained in payload;
  triggers declared in `vertical-registry.json`, registered at enroll.
- **Domains derive from `SENTIN8_DOMAIN`** - nothing hardcoded; Sentin8:Proxy
  is the single ingress; post-quantum TLS exclusive via `sentin8-tls`.
- **Flutter**: one shared package (`sentin8/sentin8-flutter`); apps never
  call backends directly - always `Bff8ApiClient` through Sentin8:BFF.
- **Group repos**: services/apps are sibling child repos, facade SDKs are
  separate tag-pinned git repos; registration via `catalog.json` +
  `service-registration.json` + the binary's `--print-registration`, applied
  by `sentin8-cli vertical init` / `vertical enroll`.
<!-- AGENTS-DIGEST-END -->
