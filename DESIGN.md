# openfin8 - Detailed Design Document

> Autonomous, Quantum-Safe, Ultra-Low-Latency Open Finance

> The open-finance vertical: architecture, boundaries, and the
> composition contract. Per-service wire-level design lives in each
> repository's `DESIGN.md`; this document is the
> vertical rollup.

## 1. Scope & Context

**What this vertical is.** The consent and data-sharing layer of the
Sentin8 platform, split out of bank8 (OBVERT-1,
`design/sentin8-openfin8-vertical-split-design.md`) because the
standards it serves moved from open banking to open finance: the
layer's data sources are cross-sector and banking is its first
sector, not its container. One kernel (`openfin8-core`) + thin
per-jurisdiction adapters.

**What it owns**: the consent ledger (provider grant ledger), the
recipient registry (two-ledger model), CSDF data minimization, the
notification delivery worker, the per-jurisdiction provider wires,
the provider catalog, and the certification-evidence surfaces.

**What it does NOT own** (the OBVERT boundary): any other vertical's
database or schemas - bank8's Ledger/Payments are consumed via their
public APIs and the `bank8::` SDK contracts (accounts, statements via
signed URLs, money-movement initiation); statement bytes
(Sentin8:Storage); the OAuth ceremony hosting (Sentin8:Auth - OpenFin8
drives it per jurisdiction profile); identity, events, workflows,
scheduling (the platform).

```mermaid
graph TD
    subgraph openfin8["openfin8 vertical"]
        CORE["openfin8-core<br/>(library: ledger, registry, csdf, notify)"]
        CA["openfin8:ca"]
        US["openfin8:us"]
        UK["openfin8:uk (the OBL R/W wire)"]
        EU["openfin8:eu (the XS2A wire)"]
    end
    subgraph bank8["bank8 vertical (first customer)"]
        LEDGER["Bank8:Ledger"]
        PAY["Bank8:Payments"]
    end
    subgraph platform["Sentin8 platform"]
        AUTH["Sentin8:Auth"]
        BUS["Sentin8:Bus"]
        SECRETS["Sentin8:Secrets"]
        SYS["Sentin8:Sys"]
        STOR["Sentin8:Storage"]
    end
    RECIP["Data recipient (AISP/fintech)"]
    CORE --- CA & US & UK & EU
    CA & US -->|"public API + bank8:: contracts"| LEDGER & PAY
    CA & US & UK & EU -->|"ceremony + grant seed"| AUTH
    CORE -->|"events: openfin8:{xx}:*"| BUS
    CA -->|"tokens/refs"| SECRETS
    SYS -->|"service:updated (env-init)"| CORE
    CA -->|"statement signed URLs"| STOR
    RECIP -->|"/fdx/v6/* + delegated tokens"| CA
```

## 2. The Vertical Identity

| Aspect | Value |
|---|---|
| Vertical / org | `openfin8` / [OpenFin8](https://github.com/OpenFin8) |
| Service types | `openfin8:ca`, `openfin8:us`, `openfin8:uk`, `openfin8:eu`, `openfin8:au` (+ designed `br`) |
| Database (DBX §6.6) | `openfin8` (database-per-vertical) |
| Schemas (schema-per-service) | `openfin8_ca`, `openfin8_us`, `openfin8_uk`, `openfin8_eu`, `openfin8_au` |
| Env prefixes | `OPENFIN8_CA_*`, `OPENFIN8_US_*`, `OPENFIN8_UK_*`, `OPENFIN8_EU_*`, `OPENFIN8_AU_*` |
| Event families | `openfin8:ca:*` etc. (grammar `openfin8:{xx}:{resource}:{operation}`) |
| OAuth scopes | `openfin8:{xx}:consents:read`, `openfin8:{xx}:accountbasic:read`, ... |
| Stream families / workloads | `openfin8-ca` etc. |
| PG roles | `openfin8_{xx}_service` (bypass_rls=false) |
| Kernel pin tags | `openfin8-v*` |
| Admin flag / service flags | `openfin8-ca` etc. (`sys.services` enablement) |

**Runtime identity derives from one `Profile` per jurisdiction**
(`openfin8-core/src/profile.rs`): every env var, scope, event, schema,
workload, and UI string routes through it - adding a market is a
constructor + an adapter binary, not a code fork.

## 3. The Two-Ledger Model (unchanged from the original design)

The provider's grant ledger (`openfin8_{xx}.consents`, seeded from
`sentin8:auth:grant:created`) and the recipient's consent registry
(`openfin8_{xx}.recipient_consents`, written by the recipient-side
consent-start/callback) live in DIFFERENT tenants. No SQL spans them.
Either institution may run any technology - the only contract is
standards-based OAuth at the provider's AS.

## 4. Per-Environment Configuration

Two layers, per the platform's model:

1. **Service enablement** - `sys.services` rows (`openfin8:{xx}`,
   `enabled`, `config` JSONB) per (org, env); the
   `sentin8:sys:service:updated` consumer reacts per adapter
   (provider-profile seed, per-env policy-set seed).
2. **Version selection** - `OPENFIN8_{XX}_VERSION` (default 6.5)
   drives the `/fdx/v{major}` mounts, capability announcements, admin
   selectors, and the provider-profile seed. Precedence:
   `sys.services.config` → env var → profile default.

## 5. Spec Publication

| Adapter | Policy | Effect |
|---|---|---|
| `openfin8-ca`, `openfin8-us` | CustomerSupplied | published spec = OpenFin8-owned routes only (drift guard asserts zero `/fdx/` paths); the licensed FDX spec is supplied by the customer under gitignored `specs/` |
| `openfin8-uk` | Vendored-MIT-OBL | OB paths may publish with the OBL notice |

## 6. Failure Modes & Invariants

Carried from the adapter set unchanged: the consent middleware
chokepoint; terminal revocation; secret references only;
same-transaction tenant discipline; no cross-tenant SQL; profile
isolation (an adapter cannot mount another jurisdiction's routes).
**New (OBVERT)**: OpenFin8 never imports another vertical's database
or internal schemas - public API + SDK contracts only; conversely
bank8 reaches OpenFin8 via BFF service calls only.

## 7. Roadmap

- **`openfin8:uk` - serving**: the OB R/W surface over the kernel - the
  intent-based consent model (client-credentials staging + the OB
  four-state machine + the 24h staged-intent expiry sweep), the FAPI 1
  Advanced ceremony + detached JWS signing (fail-closed; the OB
  Directory JOSE claims), the `{Data, Links, Meta}` envelope codec +
  the OBL error rules, the aisp/pisp/cbpii resource surfaces, domestic
  payments + VRP (the control parameters enforced at initiation), and
  the OBL event-notification API. Remaining: the browser FAPI PSU page
  (the recipient-app story) + the resolved signing-key material and
  the real Directory JWKS (the production trust halves).
- **`openfin8:eu` - serving**: the XS2A surface - the consent +
  authorisation model (the four-state machine + the pre-step), the
  three SCA approach ceremonies over Flow, the eIDAS secret-reference
  trust path + bank-by-bank DCR, PIS + signing baskets through
  Payments, the AIS/PIIS reads behind the chokepoint, the honest
  extended services, the e2e journey, the published spec + the site
  unit. Remaining: the browser SCA page + the resolved-QSEALC-material
  verification.
- **`openfin8:au` - serving**: the CDR banking data-holder surface -
  the sharing-arrangement consent model with the 90-day
  reauthorisation rule (never a silent extension), the `POST
  /cdrArrangement` revocation endpoint plus the consumer dashboard
  revocation (two doors, one terminal record), the CDR
  Register-mediated ceremony (PAR + PKCE + mTLS, Levels of Assurance,
  the pairwise pseudonymous identifiers), the `{data, links, meta}`
  envelope + the CDR error/versioning rules, the banking + common
  data planes behind the arrangement chokepoint, the mandated
  consumer consent dashboard (view/revoke + the CX wording) with the
  90-day notices, discovery, the published spec + the site unit.
  Remaining: the e2e journey, and the live CDR Register sandbox
  credentials (a fixture Register stands in for dev/e2e).
- **`openfin8:br`**: lands as a thin profile + wire family per the
  same contract (the UK and EU shape).

---

**Architecture & Design:** openfin8 and its underlying concepts were
designed by [Hamid Jahanzad](https://www.linkedin.com/in/hamidjahanzad/).