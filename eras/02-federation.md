# Era 2: federation

This era covers standards where one party (the identity provider) authenticates the user and passes the result to another party (the relying party or service provider) in a different domain. The relying party does not hold the user's credentials.

## Core idea: SP-initiated SAML redirect

The user visits the service provider, which redirects the browser to the identity provider with an authentication request. After sign-in, the identity provider returns an assertion through the browser. The diagram is a simplified illustration of the SP-initiated flow in [SAML 2.0](https://www.oasis-open.org/standard/saml/); host names are placeholders.

```mermaid
sequenceDiagram
    participant U as User agent
    participant SP as Service provider at app.example.com
    participant IdP as Identity provider at example.okta.com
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

## What the next era addressed

Federation standards cover who the user is. The next era covers how an application obtains limited access to a user's resources held by another service. [RFC 5849, The OAuth 1.0 Protocol, April 2010](https://www.rfc-editor.org/rfc/rfc5849), lets users grant third-party access without sharing passwords. [RFC 6749, The OAuth 2.0 Authorization Framework, October 2012](https://www.rfc-editor.org/rfc/rfc6749), obsoletes it. OpenID Connect Core 1.0 sits at the boundary: it is the identity layer used alongside that delegation work. See [03-web-delegation.md](03-web-delegation.md).
