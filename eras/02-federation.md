# Era 2: federation

Federation standards split the work between two parties: one (the identity provider) authenticates the user and passes the result to another party (the relying party or service provider) in a different domain. The relying party does not hold the user's credentials.

## SP-initiated SAML redirect

The user visits the service provider, which redirects the browser to the identity provider with an authentication request. After sign-in, the identity provider returns an assertion through the browser. The diagram is a simplified illustration of the SP-initiated flow in [SAML 2.0](https://www.oasis-open.org/standard/saml/); host names are placeholders.

```mermaid
sequenceDiagram
    participant U as User agent
    participant SP as Service provider at app.example.com
    participant IdP as Identity provider at idp.example.com
    U->>SP: Request protected resource
    SP-->>U: Redirect with authentication request
    U->>IdP: Follow redirect, send authentication request
    IdP->>U: Prompt for sign-in
    U->>IdP: Credentials
    IdP-->>U: Response containing signed assertion
    U->>SP: Post response to SP
    SP-->>U: Resource, session established
```

## Milestones

- 1 November 2002: [SAML v1.0 approved as an OASIS Standard](https://www.oasis-open.org/standard/samlv1-0/), the first SAML release to reach that status.
- 1 March 2005: [SAML 2.0 approved as an OASIS Standard](https://www.oasis-open.org/standard/saml/), the version behind the redirect flow above.
- 5 December 2007: [OpenID Authentication 2.0 Final](https://openid.net/specs/openid-authentication-2_0.html), dated December 5, 2007.
- 25 February 2014: [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0-final.html), original Final, dated February 25, 2014.
- 15 December 2023: [OpenID Connect Core 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-core-1_0.html), labelled Final and dated December 15, 2023.

## From identity to delegated access

Federation answers who the user is. It does not let one application act on a user's data held by another service, which is the problem [RFC 5849](https://www.rfc-editor.org/rfc/rfc5849) and then [RFC 6749](https://www.rfc-editor.org/rfc/rfc6749) address. OpenID Connect Core 1.0 sits at the boundary, as the identity layer used alongside that delegation work. See [03-web-delegation.md](03-web-delegation.md).
