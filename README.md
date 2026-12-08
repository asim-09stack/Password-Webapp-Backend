# FortLock API

Backend for **FortLock**, a multi-tenant secrets manager — the service behind
the mobile and desktop clients. It stores encrypted secrets for individual
users and for organisations, handles team invitations and role-based access,
and supports sharing a secret with another user or through an expiring
one-time link.

ASP.NET Core 8 · PostgreSQL · EF Core · AWS Cognito · AWS SES

## Architecture

Four projects, dependencies pointing inward:

```
Saas.Api         controllers, DI wiring, auth, AutoMapper profiles, helpers
   │
Saas.Repository  repository interfaces + implementations (data access)
   │
Saas.Data        ApplicationDbContext, EF Core migrations
   │
Saas.Entities    domain entities and enums (no dependencies)
```

Data access goes through a generic `IRepository<T>` with per-entity
specialisations (`ISecretRepository`, `IOrganizationRepository`, …), resolved
by DI in `Saas.Api/Extensions`. Controllers map between entities and
request/response models with AutoMapper rather than exposing entities
directly.

## Domain model

| Entity | Purpose |
|--------|---------|
| `User` | Account record, holding a wrapped symmetric `Key` plus an RSA `PublicKey`/`PrivateKey` pair. |
| `Organization` | A tenant. Owns its own secrets and collections, and carries a payment plan and expiry. |
| `OrganizationUser` | Membership: role (`owner`/`admin`/`staff`), invitation status, inviting user, and a per-member wrapped key. |
| `Secret` | A stored secret — typed (`password`, `payment_card`, `environment_variables`, …), owned by a user *or* an organisation. |
| `Collection` | A folder grouping secrets, scoped to a user or an organisation; many-to-many via `CollectionSecret`. |
| `SharedSecret` | A secret shared to a specific email, with an access level and an edit flag. |
| `OneTimeShare` | Self-expiring share holding ciphertext, IV, expiry, and an access counter. |
| `PaymentPlan` / `Payment` | Plan definitions and payment records (separately tracking the initiating and verifying user). |

### How encryption is split

Secret payloads arrive **already encrypted by the client** — the API stores
and returns ciphertext in `Secret.Content` and never sees the plaintext or the
user's unwrapped key. Each user holds an RSA key pair and a wrapped symmetric
key, and organisation members each get their own wrapped copy of the org key,
so membership can be granted and revoked without re-encrypting every secret.

One-time shares are the exception: `EncryptionHelper` performs AES encryption
server-side, keyed by a caller-supplied salt that is never persisted, so the
stored record alone is not sufficient to recover the content.

## Authentication

Identity is delegated to **AWS Cognito**. The API validates Cognito-issued JWT
bearer tokens and maps the `cognito:groups` claim onto roles
(`SUPER_ADMIN`, `USER`). Controllers are `[Authorize]` by default.
Transactional email (invitations, share notifications) goes out through
**AWS SES**.

## Running locally

**Prerequisites:** .NET 8 SDK, PostgreSQL 14+, and an AWS account with a
Cognito user pool and SES configured.

```bash
dotnet restore
```

Configuration lives in `Saas.Api/appsettings.json`, which is committed with
placeholders. Supply real values with
[user secrets](https://learn.microsoft.com/aspnet/core/security/app-secrets)
so they stay out of git:

```bash
cd Saas.Api
dotnet user-secrets init
dotnet user-secrets set "ConnectionStrings:DefaultConnection" \
  "Server=localhost;Port=5432;Database=fortlock;User Id=postgres;Password=...;"
dotnet user-secrets set "Cognito:ClientId" "your-client-id"
dotnet user-secrets set "Cognito:Authority" \
  "https://cognito-idp.<region>.amazonaws.com/<pool-id>"
```

Apply migrations and start the API:

```bash
dotnet ef database update --project ../Saas.Data --startup-project .
dotnet run
```

Swagger UI is served at `/swagger`, with a **Bearer** auth button for pasting
a Cognito token.

## API surface

Controllers are conventionally routed at `api/[controller]`:

| Route | Covers |
|-------|--------|
| `api/cognito` | Sign-up, confirmation, and token exchange against Cognito. |
| `api/user` | Current-user profile and key material. |
| `api/secret` | CRUD, bulk delete, and paginated listing by type, collection, or organisation. |
| `api/collection` | Collection CRUD. |
| `api/organization` | Organisation CRUD and plan state. |
| `api/organizationuser` | Invite, accept, change role, remove members. |
| `api/sharedsecret` | Share a secret with a user and manage access. |
| `api/onetimeshare` | Create and redeem expiring one-time links. |

List endpoints take `{currentPage}/{pageSize}` and return paginated results.

## Migrations

EF Core migrations live in `Saas.Data/Migrations` and are the source of truth
for the schema. Add one with:

```bash
dotnet ef migrations add <Name> --project Saas.Data --startup-project Saas.Api
```

## Known gaps

- No automated tests.
- `WeatherForecast.cs` / `WeatherForecastController.cs` are leftovers from the
  project template and should be deleted.
- CORS is configured with `AllowAnyOrigin` rather than the `AllowedOrigins`
  setting the config file defines.
- `UseSwagger` is unconditional — it was uncommented out of the
  `IsDevelopment()` guard and should be put back behind one before deploying.
