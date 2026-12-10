# Security Policy

## Reporting a vulnerability

Please do not open a public issue for a vulnerability.

Use GitHub's private reporting: https://github.com/nirholas/agent-voice-chat/security/advisories/new

You will get an acknowledgement within 3 business days and a status update within 10. Fixes ship in the next release with credit to the reporter unless you prefer otherwise.

## Scope

In scope: this repository's code and its documented configuration. Out of scope: third-party services it talks to, and findings that need a compromised machine or a leaked key.

## Supported versions

The latest release (or the default branch when there are no releases) receives fixes.

<!-- pq-crypto:start -->
## Cryptography and post-quantum readiness

Reviewed 2026-12-10 against NIST FIPS 203 (ML-KEM), FIPS 204 (ML-DSA) and FIPS 205 (SLH-DSA), NIST IR 8547 and NSA CNSA 2.0.

| Area | What this repository uses | Quantum status |
|---|---|---|
| Transport (Node.js) | TLS comes from the OpenSSL bundled with Node. `engines.node` is `^22.20.0 \|\| >=24.5.0` and the `Dockerfile` runs `node:24-slim`. No TLS verification is disabled in the source. | Node 22.20+ and 24.5+ bundle OpenSSL 3.5, which offers the hybrid X25519MLKEM768 key exchange (X25519 plus ML-KEM-768, FIPS 203) by default. Node 18 and 20 are end of life and bundle OpenSSL 3.0, which cannot negotiate it. |
| Reverse proxy | `deploy/nginx.conf` allows TLS 1.2 and 1.3 and does not pin `ssl_ecdh_curve`, so the proxy keeps the OpenSSL 3.5 default groups with X25519MLKEM768 first. | Hybrid post-quantum key exchange is on with `nginx:stable-alpine` (OpenSSL 3.5). Do not pin classical curves only. |
| Data at rest | `lib/encryption.js` encrypts stored files with AES-256-GCM (random 16-byte IV, authentication tag). The key is derived from the operator's master key with scrypt and a fixed application salt. | AES-256 keeps its margin against quantum search (Grover leaves about 128-bit security). Use a high-entropy master key: the fixed salt means the master key alone sets the strength. Changing the salt would make existing files unreadable, so it is left as is. |
| Session ids | The agent session id from `/api/agent/start` is a base-36 timestamp plus 48 bits from `crypto.randomBytes` (previously `Math.random`). Request and message ids use `crypto.randomUUID`. | Not affected. A test (`tests/integration/api-agent-control.test.js`) fails if `Math.random` is used for the session id. |
| Application keys and signatures | The repository holds no key exchange, signature or wallet key code. Provider API keys are read from the environment and redacted from logs. | Nothing to migrate beyond the transport above. |

Dates that apply: NIST IR 8547 (final, October 2026) deprecates quantum-vulnerable signatures and key establishment (RSA, ECDSA, EdDSA, ECDH) after 2030 and disallows them after 2035, and disallows 112-bit symmetric ciphers in 2030. CNSA 2.0 requires quantum-resistant algorithms in new US National Security System acquisitions from 2027-01-01. AES-256 and SHA-256 or stronger keep their security margin against quantum search.

Report a weakness in this section the same way as any other vulnerability. To re-run the scan: `node scripts/pq-scan.mjs <path-to-this-repo>` from [nirholas/three.ws](https://github.com/nirholas/three.ws).
<!-- pq-crypto:end -->
