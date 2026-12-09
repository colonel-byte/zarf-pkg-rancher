# app-rancher-auth-activedirectory

Active Directory as a Rancher auth provider, as two manifests, with the bind password out of the manifest.

`AuthConfig` has no `secretKeyRef` - `serviceAccountPassword` is a plain string - which reads like the plaintext has to live in git. It does not. Rancher has its own secret-reference form, and this package writes it:

```yaml
serviceAccountPassword: cattle-global-data:activedirectoryconfig-serviceaccountpassword
```

The long explanation is in [`docs/rancher-auth-secret-references.md`](../docs/rancher-auth-secret-references.md). The short one: `common.ReadFromSecret` sees the `cattle-global-data` prefix, splits on the colon, and reads the `serviceaccountpassword` key out of that Secret. It is also the state Rancher's own secretmigrator converges on after a UI save, so **nothing rewrites this field** and there is no drift for Zarf or Flux to fight.

## Two components

| Component    | Required | What it is                                                                 |
| ------------ | -------- | -------------------------------------------------------------------------- |
| `secret`     | no       | `cattle-global-data/activedirectoryconfig-serviceaccountpassword`, one key |
| `authconfig` | yes      | the `activedirectory` AuthConfig, enabled, carrying the reference          |

Deselect `secret` and the bind password comes from wherever you want - `kubectl create secret`, SOPS, sealed-secrets, Ansible. The AuthConfig is byte-identical either way, because the reference it carries is a constant rather than a variable.

## Deploy

```bash
zarf package deploy zarf-package-app-rancher-auth-activedirectory-amd64-1.0.0.tar.zst \
  --set-values serviceAccountPassword=<bind password>
```

| Value                    | Required | Meaning                                                   |
| ------------------------ | -------- | --------------------------------------------------------- |
| `servers`                | yes      | domain controller hostname or IP                          |
| `serviceAccountUsername` | yes      | UPN or DN of the bind user, e.g. `bind@example.com`       |
| `userSearchBase`         | yes      | base DN to search users under                             |
| `port`                   | no       | default `389`                                             |
| `tls`                    | no       | `true` for LDAPS on that port; default `false`            |
| `starttls`               | no       | `true` to upgrade the plain port instead; default `false` |
| `connectionTimeout`      | no       | dial and operation timeout in ms; default `5000`          |
| `groupSearchBase`        | no       | Rancher falls back to the user search base when empty     |
| `defaultLoginDomain`     | no       | NetBIOS domain prepended to bare usernames at login       |
| `serviceAccountPassword` | no       | `secret` component only; pass with `--set-values`         |

Nothing is prompted; the required values default to empty in [`values.yaml`](values.yaml), so pass them with `--set-values` or a `--values` file. `serviceAccountPassword` stays empty on purpose: an out-of-band deploy that deselects `secret` does not need a password. `port`, `tls`, `starttls` and `connectionTimeout` are typed in [`values.schema.json`](values.schema.json), so a value that would store the wrong type in the AuthConfig fails at deploy rather than at login.

Everything else is a literal in `manifests/authconfig.yaml` set to Rancher's Active Directory defaults - `sAMAccountName` as the login attribute, `userAccountControl` with `disabledStatusBitmask: 2`, which is how AD marks an account disabled. Edit the file for a forest that differs; the [Active Directory config reference](https://ranchermanager.docs.rancher.com/how-to-guides/new-user-guides/authentication-permissions-and-global-configuration/configure-active-directory) is the field-by-field source.

`servers` holds one entry. It templates a single string, not a YAML list, so more than one domain controller means adding entries by hand - marked with a `shortcut:` comment in the manifest.

## A directory behind an internal CA

Two routes, and they are additive rather than either-or. `NewCAPool` starts from the pod's system cert pool and appends the AuthConfig's `certificate` field:

```go
pool, err := x509.SystemCertPool()
pool.AppendCertsFromPEM([]byte(cert))
```

So with `tls: true` you can either

- put the PEM chain of the CA that issued the domain controller's certificate in the AuthConfig's `certificate` field, as a block scalar in `manifests/authconfig.yaml`, or
- add it to the Rancher pod's own trust store once, with `additionalTrustedCAs: true` in `app-rancher` and a `tls-ca-additional` secret in `cattle-system` keyed `ca-additional.pem`.

The second is the better default if the same internal CA also signs your OIDC provider, your registry and everything else - it is one place instead of one per AuthConfig, and it is the only route that works for Keycloak OIDC at all. The first keeps the trust next to the thing that needs it.

Three ways this goes wrong:

**A malformed PEM is silent.** `AppendCertsFromPEM` returns a bool saying whether it parsed anything, and Rancher ignores it. A truncated chain, a DER file, or a PEM pasted with broken indentation appends nothing and you get a generic `x509: certificate signed by unknown authority` - identical to having configured no CA at all.

**The certificate's SAN must match ``servers`` exactly.** The dialer sets `ServerName` to the string from ``servers``, so an IP address there needs an IP SAN on the domain controller's certificate, and a short hostname needs that short hostname. `InsecureSkipVerify` is hardcoded `false`, so there is no escape hatch.

**`starttls` upgrades a connection that started in the clear.** It dials plaintext on the same port and then negotiates, using the same `ServerName`. `tls` wins if both are true - the dialer checks `TLS` first and never reaches the `startTLS` branch. With both false there is no TLS at all and the bind password crosses the network in the clear - which is the default this package ships, so set one of them.

## After deploying

```bash
kubectl get authconfig activedirectory -o yaml | grep serviceAccountPassword
#   serviceAccountPassword: cattle-global-data:activedirectoryconfig-serviceaccountpassword
```

Then log in with a domain account in the Rancher UI, and run that `grep` again. Unchanged is the proof the object is stable under GitOps.

`accessMode` ships as `unrestricted`. For `restricted`, add `allowedPrincipalIds` entries shaped `activedirectory_group://<dn>` or `activedirectory_user://<dn>` - and add at least one before you switch, or nobody can log in.

## Gotchas

**The data key spelling is exact.** `ReadFromSecret` looks up `serviceaccountpassword`, all lowercase. `serviceAccountPassword` is read as absent, and the bind then fails with an empty password. `hack/check-auth-secret-refs.py` asserts this.

**Do not set `enabled: false` in git to turn the provider off.** The AuthConfig carries `management.cattle.io/auth-provider-cleanup: unlocked` - pre-set so the controller does not write it and cause drift - and disabling while unlocked makes Rancher reset the config and clean up this provider's users and tokens. Set the annotation to `user-locked` first.

**If Active Directory was already configured through the UI**, the AuthConfig exists and Helm will not adopt it. Deploy with `--adopt-existing-resources`.
