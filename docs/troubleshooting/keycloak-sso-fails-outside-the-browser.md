# Keycloak SSO works in the browser, fails everywhere else

| | |
|---|---|
| **Area** | Security / Identity / Networking |
| **Severity** | Blocking: SSO couldn't be rolled out or tested in CI |
| **Environment** | kind, Keycloak 26 (keycloakx chart), ArgoCD, Grafana, oauth2-proxy, Traefik, `*.localhost` hostnames over HTTP |
| **Fixed in** | [k8s-platform-bootstrap PR 11](https://github.com/charlmex/k8s-platform-bootstrap/pull/11) |

## Symptom

Adding Keycloak single sign-on to the local platform hit three different failures. Each one appeared only outside a normal browser session:

1. **Pods couldn't reach the identity provider.** ArgoCD and Grafana failed to complete a login with `failed to get token` or connection refused to `keycloak.localhost`.
2. **oauth2-proxy logins were rejected by Keycloak** with an invalid scope error, before the login form was even shown.
3. **The scripted login in CI lost its session.** A `curl` script that filled in Keycloak's login form landed back on the login page or an error page, even with the right password. The same user could log in from a browser.

## Impact

SSO worked when I clicked through it, but CI couldn't prove it, and the UIs behind oauth2-proxy were unusable until the scope issue was fixed.

## Investigation and root causes

### 1. One issuer URL has to work for browsers and pods

OIDC requires the issuer URL to be identical everywhere. The browser is redirected to the issuer to log in, and the app (ArgoCD, Grafana, oauth2-proxy) calls the same issuer to fetch keys and exchange the code. The `iss` claim in the token has to match too.

On the laptop, `keycloak.localhost` resolves to 127.0.0.1, which on kind is Traefik through the mapped NodePort. Inside a pod, `localhost` is the pod itself. The issuer URL worked for the browser and pointed nowhere for the apps.

Using two URLs (an internal Service name for pods, `keycloak.localhost` for browsers) doesn't work either, because the issuer in the token then never matches what one side expects.

**Fix:** make the browser's URL work inside the cluster. `kind-up.sh` adds one line to CoreDNS:

```
rewrite name exact keycloak.localhost traefik.traefik.svc.cluster.local
```

Now `http://keycloak.localhost/realms/platform` reaches Keycloak through Traefik from both sides. CoreDNS reloads within a minute, so the first login right after cluster creation can still fail. On a real cluster this problem doesn't exist: `keycloak.<domain>` is in public DNS for everyone.

### 2. oauth2-proxy asks for a scope the realm doesn't have

oauth2-proxy's `keycloak-oidc` provider requests a `groups` scope by default. The realm doesn't define a `groups` client scope, so Keycloak rejected the request. The groups claim was already there: each client has a group mapper that adds it to the token.

**Fix:** ask only for scopes Keycloak knows:

```yaml
- --provider=keycloak-oidc
- --scope=openid email profile
```

### 3. Secure cookies over plain HTTP

Keycloak marks its session cookies `Secure`. Browsers treat `http://*.localhost` as a secure context, so they send those cookies over plain HTTP. curl (and Python's cookie jar) send `Secure` cookies only over HTTPS. The script got the cookies with the login form, then dropped them on submit, so Keycloak saw a brand new session with no login in progress.

This was hard to see because the first version of the CI check didn't show the page the login ended on.

**Fix:** `scripts/sso-login.py`, a small login client that behaves like a browser for `*.localhost` only:

```python
class LocalhostIsSecure(http.cookiejar.DefaultCookiePolicy):
    def return_ok_secure(self, cookie, request):
        host = urllib.parse.urlsplit(request.get_full_url()).hostname or ""
        if host == "localhost" or host.endswith(".localhost"):
            return True
        return super().return_ok_secure(cookie, request)
```

It logs in once and fetches more URLs with the same session, so CI can check single sign-on across several UIs. When a login fails, it now prints the page it ended on instead of failing silently.

## Prevention

- CI now does real logins on every PR: unauthenticated requests to Prometheus, Alertmanager, Traefik and SeaweedFS redirect to Keycloak; one login gets into all four; Grafana gives `platform-admin` the Admin role and `developer` Viewer; ArgoCD receives the `platform-admins` group.
- The checks print the page they ended on when they fail.
- `docs/accessing-the-platform.md` in the bootstrap repo has a troubleshooting table for each of these symptoms.

## What I learned

- **The issuer is an identity, not just an address.** Design DNS so the same name works from every place that needs it, rather than giving each side its own URL.
- **Local setups hide security defaults.** Browsers make special exceptions for `localhost` that no other HTTP client makes. A test that only passes in a browser is testing the browser.
- **Make failing tests show what they saw.** A check that only reports pass or fail sends you guessing. Printing the page the login ended on turns a failure into a diagnosis.
