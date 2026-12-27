# CIAM Learning & Architecture Notes

Personal study notes, architecture diagrams, and hands-on proofs of concept for **Customer Identity and Access Management (CIAM)** — focusing on open standards, security best practices, and open-source tooling on the path from developer to architect.

## Repository Structure

```text
.
├── README.md        # Learning roadmap, reading list, and progress tracker
├── notes/           # Structured theory notes per topic
├── diagrams/        # Architecture & sequence diagrams (Mermaid / Excalidraw)
└── poc/             # Hands-on proofs of concept (Keycloak + NGINX + Go BFF + Go API)
```

---

## Learning Roadmap

### Phase 1 — Core Protocols & BFF Architecture *(Current)*

Target PoC: `Browser → NGINX → Go BFF → Go Resource API` with **Keycloak** as IdP/Authorization Server.

- [ ] **Day 1:** [OAuth 2.0 Fundamentals](notes/01-oauth2-fundamentals.md) — actors, AuthN vs AuthZ, scopes, tokens, public vs confidential clients
- [ ] **Day 2:** OAuth 2.0 Flows & PKCE — Auth Code + PKCE, Client Credentials, Refresh Tokens, deprecated grants
- [ ] **Day 3:** JWT & Token Security — JWS/JWE, claims, JWKS, key rotation, RFC 8725 & RFC 9068
- [ ] **Day 4:** OpenID Connect — ID Token vs Access Token, Discovery, UserInfo, `state`/`nonce`, RP-Initiated Logout
- [ ] **Day 5:** Security & BFF Architecture — RFC 9700, RFC 10017, cookies, CSRF, Reverse Proxy vs API Gateway vs BFF
- [ ] **Day 6:** PoC Part 1 — Docker Compose, Keycloak, NGINX, Go BFF
- [ ] **Day 7:** PoC Part 2 — Go Resource API (JWKS + RBAC), BFF forwarding, security tests, sequence diagram

### Phase 2 — CIAM Business Domain & Enterprise Federation *(Next)*

- B2C vs B2B / B2B2C models, multi-tenancy, organizations, delegated admin, consent & privacy (GDPR)
- SAML 2.0 & Identity Brokering (federating external corporate IdPs in Keycloak)
- SCIM 2.0 (RFC 7643 / RFC 7644) for user & organization lifecycle provisioning

### Phase 3 — Architect-Level Security & Modern Identity *(Later)*

- WebAuthn / FIDO2 & Passkeys
- Advanced OAuth hardening: PAR (RFC 9126), DPoP (RFC 9449), mTLS (RFC 8705), OAuth 2.1
- Fine-grained authorization: ABAC, ReBAC (Zanzibar / OpenFGA), and OAuth 2.0 Token Exchange (RFC 8693)

---

## Curated Reading List

### Core Specifications
- **OAuth 2.0 Framework:** [RFC 6749](https://datatracker.ietf.org/doc/html/rfc6749) · [RFC 7636 (PKCE)](https://datatracker.ietf.org/doc/html/rfc7636)
- **Tokens & Keys:** [RFC 7519 (JWT)](https://datatracker.ietf.org/doc/html/rfc7519) · [RFC 7517 (JWK)](https://datatracker.ietf.org/doc/html/rfc7517) · [RFC 8725 (JWT BCP)](https://www.rfc-editor.org/rfc/rfc8725) · [RFC 9068 (JWT Access Tokens)](https://www.rfc-editor.org/rfc/rfc9068)
- **OpenID Connect:** [OIDC Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) · [OIDC RP-Initiated Logout 1.0](https://openid.net/specs/openid-connect-rpinitiated-1_0.html)
- **Modern Security & Browser Apps:** [RFC 9700 (OAuth 2.0 Security BCP)](https://www.rfc-editor.org/rfc/rfc9700.html) · [RFC 10017 (OAuth 2.0 for Browser-Based Apps)](https://www.rfc-editor.org/rfc/rfc10017.html)

### Practical Guides & Books
- [OAuth 2.0 Simplified](https://www.oauth.com/) — Aaron Parecki
- *Keycloak — Identity and Access Management for Modern Applications* — Stian Thorgersen & Pedro Igor Silva
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) & [CSRF Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
- [Passkeys.dev](https://passkeys.dev/) — FIDO2 / WebAuthn reference
