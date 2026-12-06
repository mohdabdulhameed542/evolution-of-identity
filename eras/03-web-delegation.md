# Era 3: web delegation

OAuth and the specifications built around it, including token formats, client hardening and constrained devices, let an application act with limited access without receiving the user's password. SCIM, the account provisioning protocol listed here, is separate from OAuth, though its endpoints often accept OAuth bearer tokens.

## authorization code with PKCE

The client generates a one-time secret, sends only its hash with the authorization request, and proves possession of the secret when redeeming the code. An intercepted code is useless without the secret. The diagram is a simplified illustration of [RFC 7636](https://www.rfc-editor.org/rfc/rfc7636) on top of the authorization code flow in [RFC 6749](https://www.rfc-editor.org/rfc/rfc6749); host names are placeholders.

```mermaid
sequenceDiagram
    participant U as User
    participant C as Client
    participant AS as Authorization server at login.contoso.com
    participant RS as Resource server at api.contoso.com
    C->>C: Create code verifier and code challenge
    C->>AS: Authorization request with code challenge
    AS->>U: Authenticate and ask for consent
    U-->>AS: Approve
    AS-->>C: Authorization code via redirect
    C->>AS: Token request with code and code verifier
    AS-->>C: Access token
    C->>RS: API request with access token
    RS-->>C: Protected resource
```

## Milestones

- April 2010: [RFC 5849, The OAuth 1.0 Protocol](https://www.rfc-editor.org/rfc/rfc5849). It lets users grant third-party access without sharing passwords. It is obsolete, superseded by RFC 6749.
- October 2012: [RFC 6749, The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749). Status Proposed Standard. It obsoletes RFC 5849.
- October 2012: [RFC 6750, OAuth 2.0 Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750).
- May 2015: [RFC 7519, JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519).
- September 2015: [RFC 7636, Proof Key for Code Exchange by OAuth Public Clients](https://www.rfc-editor.org/rfc/rfc7636).
- September 2015: [RFC 7643, SCIM Core Schema](https://www.rfc-editor.org/rfc/rfc7643) and [RFC 7644, SCIM Protocol](https://www.rfc-editor.org/rfc/rfc7644). SCIM stands for System for Cross-domain Identity Management; both RFCs have later updates in RFC 9865 and RFC 9967.
- August 2019: [RFC 8628, OAuth 2.0 Device Authorization Grant](https://www.rfc-editor.org/rfc/rfc8628).
- January 2020: [RFC 8693, OAuth 2.0 Token Exchange](https://www.rfc-editor.org/rfc/rfc8693), which lets a client ask an authorization server for a new security token, including for delegation and impersonation.
- September 2023: [RFC 9449, OAuth 2.0 Demonstrating Proof of Possession (DPoP)](https://www.rfc-editor.org/rfc/rfc9449).
- January 2025: [RFC 9700, Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700), BCP 240. It updates the security advice in RFCs 6749, 6750 and 6819.
- 31 October 2026: [OAuth 2.1 is an Internet-Draft](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-v2-1-17), draft-ietf-oauth-v2-1-17. As of 2026-12 it would obsolete RFC 6749 and 6750 if approved, and the working group milestone to submit it to the IESG is December 2026.

## Related eras

OAuth limits what a client may do once a user has signed in; it does not decide how the user proves who they are. Strong authentication, which grew up alongside it, covers one-time passwords and public-key sign-in: [RFC 4226 HOTP, December 2005](https://www.rfc-editor.org/rfc/rfc4226), [RFC 6238 TOTP, May 2011](https://www.rfc-editor.org/rfc/rfc6238), and [WebAuthn Level 1 as a W3C Recommendation on 4 March 2019](https://www.w3.org/TR/2019/REC-webauthn-1-20190304/). Workload and agent identity reuses OAuth with software as the principal: [SPIFFE and SPIRE were accepted into the CNCF on 29 March 2018](https://www.cncf.io/projects/spiffe/), and the [MCP authorization revision of 2025-06-18](https://modelcontextprotocol.io/specification/2025-06-18/basic/authorization) makes the MCP server an OAuth resource server and requires [RFC 9728 Protected Resource Metadata](https://www.rfc-editor.org/rfc/rfc9728).
