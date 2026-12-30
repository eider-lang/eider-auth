# eider-auth

**JSON Web Tokens, password hashing and login with OAuth 2.0 and OpenID Connect, for programs written in [Eider](https://github.com/eider-lang/eider-lang).**

[Reference](docs/reference.md) · [Changelog](CHANGELOG.md)

> [!WARNING]
> **Alpha.** The API changes with Eider's minor versions. This library has had **no outside review or audit**, and it has **not been run
> against a real identity provider**: its OAuth and OpenID Connect tests use a provider inside the test. Read [Limits](#limits) before you
> rely on it.

- **Strict about tokens.** You name the algorithms you accept; there is no default, and `none` is never one of them. A key works only with the
  algorithms of its type, so a public key can't be passed off as an HMAC secret.
- **Passwords with current costs.** scrypt or PBKDF2 with the OWASP settings, a check for hashes that need an upgrade, and the same work for a
  user who doesn't exist.
- **The safe login flow only.** The authorization code grant, always with PKCE, `state` and `nonce`. There is no call for the implicit or the
  password grant.
- **Secrets don't print.** Keys, tokens and client secrets show as `<secret>` in logs and errors. `expose()` is the only way to the bytes.
- **No cryptography of its own.** Every primitive comes from the toolchain's `crypto` package over its libcrypto backend.

## Get started

```sh
eider new login && cd login
eider add auth --git https://github.com/eider-lang/eider-auth.git --version 0.12.0
```

It grants auth what the package uses: `clock`, `io`, `net` and `threads`. Then `import auth.jwt` or `import auth.password`.

## Examples

### Issue and check a token

```rust
import std.time
import auth
import auth.jwt

fn lit(s: str) -> List[u8] { s.bytes() }

fn issue(key: auth.Secret, user: str, now: i64) -> Result[List[u8], String] uses io {
    let payload = jwt.claims().str("iss", lit("https://app.example")).str("aud", lit("api")).str("sub", lit(user)).int("iat", now).int("exp", now + 900).json()
    jwt.sign(jwt.HS256, jwt.SignHmac(key), List.new(), payload)
}

fn check(key: auth.Secret, token: List[u8]) -> Result[List[u8], jwt.Error] uses clock {
    let mut v = jwt.validation(List[jwt.HS256])       // the algorithms this service accepts
    v.issuer = Some(lit("https://app.example"))
    v.audience = Some(lit("api"))
    v.leeway = 30
    let c = jwt.verify(token, jwt.single(jwt.Hmac(key)), v)?
    match c.subject() {
        Some(sub) => Ok(sub)
        None => Err(jwt.MissingClaim("sub"))
    }
}

fn main() uses io, clock {
    let key = auth.secret_str("an HMAC key of at least 32 bytes, from a secret store")
    let token = issue(key, "alice", time.unix_seconds()).unwrap()
    match check(key, token) {
        Ok(user) => print("welcome, {String.from_bytes(user).unwrap()}")
        Err(e) => print(jwt.error_text(e))
    }
    let other = auth.secret_str("another HMAC key of at least 32 bytes ........")
    match check(other, token) {
        Ok(_) => print("verified with the wrong key")
        Err(e) => print(jwt.error_text(e))
    }
    print("the key: {key}")
}
```

```text
welcome, alice
bad signature
the key: <secret>
```

### Store and check a password

```rust
import auth.password

fn register(pw: List[u8]) -> Result[List[u8], password.Error] uses io {
    password.hash(pw)        // "$pbkdf2-sha256$i=600000$<salt>$<hash>", a new salt each time
}

fn login(pw: List[u8], stored: Option[List[u8]]) -> bool {
    match stored {
        Some(s) => match password.verify(pw, s) {
            Ok(same) => same
            Err(_) => false                                  // a stored string that is not a hash: log it
        }
        None => password.verify_dummy(pw, password.params())     // unknown user: the same work, then false
    }
}

fn main() uses io {
    let stored = register("correct horse battery staple".bytes()).unwrap()
    print(login("correct horse battery staple".bytes(), Some(stored)))    // true
    print(login("Tr0ub4dor&3".bytes(), Some(stored)))                     // false
    print(login("anything".bytes(), None))                                // false
}
```

Prefer scrypt where you have 128 MiB of memory for each login being checked: `password.hash_scrypt`
([which one, and what neither is](docs/reference.md#limitations-which-one-and-what-neither-is)).

## What is in the box

| Module | What it does |
|---|---|
| `auth.jwt` | Signs and verifies JSON Web Tokens; reads JWK Sets ([what `verify` guarantees](docs/reference.md#jwt)) |
| `auth.password` | [Password hashing](docs/reference.md#password-hashing): PBKDF2 and scrypt in the PHC string format |
| `auth.oauth`, `auth.oidc` | [OAuth 2.0 and OpenID Connect](docs/reference.md#oauth-20-and-openid-connect) client: code grant, refresh, discovery, ID tokens |
| `auth.httpfetch` | Their HTTP calls, through [eider-http](https://github.com/eider-lang/eider-http) |
| `auth` | `Secret`, strict base64url, constant-time comparison, random tokens |

## Limits

- **Not audited, not fuzzed, no sanitizer runs,** and never run against Google, Microsoft, Keycloak or another real provider.
- **Constant time** is claimed only for the comparisons the reference names. Secrets are not zeroed after use.
- **Tokens:** no encrypted tokens (JWE), no ES512, no replay protection and no revocation.
- **Passwords:** no Argon2id, which OWASP lists first. PBKDF2, the default of `hash`, is not memory-hard. scrypt needs a backend that has it.
- **OAuth:** authorization code and refresh only. No device or client credentials grant, no logout, no UserInfo call.
- **Sessions are yours:** there is no session, cookie or CSRF code here. Keep the pending login on the server and use it once.

Read the full list: [Not guaranteed, not implemented](docs/reference.md#not-guaranteed-not-implemented) and
[Secrets](docs/reference.md#secrets).

## Development

```sh
sh scripts/build.sh    # fetch the dependencies, check every module
sh scripts/test.sh     # and run the tests
```

The crypto backends, the layout and what each test covers: [docs/development.md](docs/development.md).

## License

Copyright 2026 klxdev. Licensed under the [Apache License, Version 2.0](LICENSE).
