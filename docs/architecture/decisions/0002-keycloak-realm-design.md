# ADR-0002: One Keycloak realm with a client per tool

| | |
|---|---|
| **Status** | Accepted (for the platform bootstrap) |
| **Date** | 2026-12-06 |
| **Area** | Security / Identity |
| **Related code** | [k8s-platform-bootstrap](https://github.com/charlmex/k8s-platform-bootstrap): `base/identity/realm/platform-realm.json`, `docs/accessing-the-platform.md` |

## Context

Every UI on the platform sits behind Keycloak: ArgoCD, Grafana, and, through oauth2-proxy, Prometheus, Alertmanager, the Traefik dashboard and SeaweedFS. There are two kinds of users: platform admins and developers on tenant teams.

At work we run it differently. Each tool has its own realm and its own client, and every realm is federated to the company LDAP. That setup works there, and it was my first instinct here. I wrote this ADR to check whether it actually fits this platform or whether I was just copying what I know.

## Problem

How should Keycloak be organised so each tool gets single sign-on with the right permissions, without making identity harder to run than the tools it protects?

## Options considered

### Option A: One realm per tool, each federated to LDAP (what we do at work)

- How it works: realms `argocd`, `grafana`, and so on, each with its own client, sessions and settings. Users come from the same LDAP through user federation in every realm.
- Pros: strong isolation. A misconfiguration or a compromised admin in one realm doesn't reach the others. Each tool's team can own its realm. Suits compliance boundaries and separate teams.
- Cons: a Keycloak session belongs to one realm, so users log in again for each tool. Federation, group mappers, password policy and MFA have to be set up and kept the same in every realm. Without LDAP behind them, users would also exist several times over.

### Option B: One realm, one client per tool

- How it works: a single `platform` realm. Each tool is a separate OIDC client (`argocd`, `grafana`, `oauth2-proxy`). Groups (`platform-admins`, `developers`) are mapped into each client's token, and each tool maps groups to its own roles.
- Pros: real single sign-on. Log in once, reach every tool. Users, groups, MFA and policies are defined once. Permissions still differ per tool, because each client gets its own mappers and roles.
- Cons: less isolation. A realm admin can change every tool's client. One realm is a shared failure domain for configuration mistakes.

### Option C: One realm, one shared client for all tools

- Pros: the least configuration.
- Cons: every tool accepts tokens issued for every other tool, and you can't scope redirect URIs, secrets or roles per tool. Rejected straight away.

## Decision

Option B: one `platform` realm with a separate client per tool. `platform-admin` and developer accounts log in once and reach every tool, and their group decides what they can do in each.

## Why

The isolation of Option A pays for itself when different teams own different tools, or when there's a compliance reason to keep identities apart. Neither applies here: one platform team runs all the tools, and the users are the same people everywhere. On this platform, a realm per tool would mean several logins a day and several copies of the same configuration, in exchange for isolation nobody needs.

Option B keeps the parts that matter. Each tool has its own client secret, redirect URIs and role mapping, so a token issued for Grafana isn't accepted by ArgoCD, and a developer can be a Viewer in Grafana while syncing and promoting their own team's apps in ArgoCD.

The reasons we use realms per tool at work are real ones: separate owners, and LDAP already doing the heavy lifting on users. They don't carry over to a single-team platform.

## Consequences

- **Easier:** one login, one place to manage users and groups, one MFA and password policy, simpler onboarding for a new tenant team (add them to a group).
- **Harder:** access to the realm admin role has to be tight, because it controls every tool. Break-glass local admin accounts for ArgoCD and Grafana stay enabled for when Keycloak is down.
- **To maintain:** one client per new tool, with its own group mapper.
- **Revisit when:** a tool gets a different owner or audience (for example, a customer-facing app), compliance requires separate identity domains, or users move to a central directory. The planned next step is to federate the `platform` realm to OpenLDAP, which brings the user source closer to the work setup while keeping single sign-on.

## Outcome

_To be filled in after the LDAP federation work._
