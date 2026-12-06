# Timeline

```mermaid
timeline
    1988 : MIT Kerberos dialogue
         : X.500 first edition
         : X.509 first edition
    1993 : RFC 1487 LDAP
         : RFC 1510 Kerberos V5
    1997 : RFC 2058 RADIUS
         : RFC 2251 LDAP v3
    2000 : RFC 2865 RADIUS
    2002 : SAML 1.0 approved
    2005 : SAML 2.0 approved
         : RFC 4120 Kerberos V5
         : RFC 4226 HOTP
    2006 : RFC 4510 LDAP road map
    2007 : OpenID Authentication 2.0 Final
    2008 : RFC 5280 Internet X.509 PKI profile
    2010 : RFC 5849 OAuth 1.0
    2011 : RFC 6238 TOTP
    2012 : RFC 6749 OAuth 2.0
         : RFC 6750 bearer token usage
    2014 : OpenID Connect Core 1.0 original Final
         : FIDO U2F 1.0 Proposed Standard
    2015 : RFC 7519 JWT
         : RFC 7636 PKCE
         : RFC 7643 SCIM Core Schema
         : RFC 7644 SCIM Protocol
    2017 : FIDO UAF 1.1 Proposed Standard
         : NIST SP 800-63-3
    2018 : SPIFFE and SPIRE accepted into CNCF
    2019 : FIDO2 WebAuthn Level 1 W3C Recommendation
         : RFC 8628 device authorization grant
    2020 : RFC 8693 OAuth 2.0 token exchange
         : SPIFFE and SPIRE entered CNCF incubation
         : FIDO UAF 1.2 Proposed Standard
    2021 : CTAP 2.1 Proposed Standard
    2022 : Passkey commitment by Apple Google Microsoft
         : SPIFFE and SPIRE graduated from CNCF
    2023 : RFC 9449 DPoP
         : OpenID Connect Core 1.0 Final with errata set 2
    2025 : RFC 9700 OAuth 2.0 security best current practice
         : MCP authorization revision dated March 26
         : RFC 9728 protected resource metadata
         : MCP authorization revision dated June 18
         : NIST SP 800-63 Revision 4 final
         : NIST SP 800-63B-4 final
         : MCP authorization revision dated November 25
    2026 : MCP specification revision dated July 28
         : OAuth 2.1 Internet-Draft revision 17
```

| Date | Milestone | Why it mattered | Source |
| --- | --- | --- | --- |
| 1988-02 | MIT Kerberos dialogue | Describes the Project Athena design that became Kerberos. | [Kerberos dialogue](https://web.mit.edu/kerberos/dialogue.html) |
| 1988-11 | X.500 first edition | The directory model that LDAP later offered a lighter route to. | [ITU-T X.500](https://www.itu.int/rec/T-REC-X.500/en) |
| 1988-11 | X.509 first edition | Origin of the certificate format; ITU lists eight later editions to 2019. | [ITU-T X.509](https://www.itu.int/rec/T-REC-X.509) |
| 1993-07 | RFC 1487 LDAP | Lighter client access to X.500 directory data; since obsoleted. | [RFC 1487](https://www.rfc-editor.org/rfc/rfc1487) |
| 1993-09 | RFC 1510 Kerberos V5 | First RFC for Kerberos version 5; superseded by RFC 4120. | [RFC 1510](https://www.rfc-editor.org/rfc/rfc1510) |
| 1997-01 | RFC 2058 RADIUS | Dial-in user authentication for network access; replaced by RFC 2138. | [RFC 2058](https://www.rfc-editor.org/rfc/rfc2058) |
| 1997-12 | RFC 2251 LDAP v3 | Third LDAP version; replaced by RFCs 4510 through 4513. | [RFC 2251](https://www.rfc-editor.org/rfc/rfc2251) |
| 2000-06 | RFC 2865 RADIUS | Replaced RFC 2138 as the RADIUS specification. | [RFC 2865](https://www.rfc-editor.org/rfc/rfc2865) |
| 2002-11-01 | SAML 1.0 approved | First SAML release to reach OASIS Standard, 28 months before SAML 2.0. | [OASIS SAML v1.0](https://www.oasis-open.org/standard/samlv1-0/) |
| 2005-03-01 | SAML 2.0 approved | Defines the browser redirect exchange a service provider implements to accept another organization's sign-ins. | [OASIS SAML](https://www.oasis-open.org/standard/saml/) |
| 2005-07 | RFC 4120 Kerberos V5 | Obsoleted RFC 1510 and moved encryption and checksum types out to RFC 3961, the framework RFC 3962 uses to add AES. | [RFC 4120](https://www.rfc-editor.org/rfc/rfc4120) |
| 2005-12 | RFC 4226 HOTP | Counter-driven one-time codes, which TOTP later tied to the clock. | [RFC 4226](https://www.rfc-editor.org/rfc/rfc4226) |
| 2006-06 | RFC 4510 LDAP road map | Lists which RFCs make up LDAP version 3, retiring RFC 2251 among others. | [RFC 4510](https://www.rfc-editor.org/rfc/rfc4510) |
| 2007-12-05 | OpenID Authentication 2.0 Final | Final OpenID 2.0 protocol, six years ahead of OpenID Connect. | [OpenID Authentication 2.0](https://openid.net/specs/openid-authentication-2_0.html) |
| 2008-05 | RFC 5280 Internet X.509 PKI profile | Internet certificate and CRL profile; records v2 in 1993 and basic v3 in June 1996. | [RFC 5280](https://www.rfc-editor.org/rfc/rfc5280) |
| 2010-04 | RFC 5849 OAuth 1.0 | Let users grant third-party access without sharing passwords. | [RFC 5849](https://www.rfc-editor.org/rfc/rfc5849) |
| 2011-05 | RFC 6238 TOTP | HOTP with the counter set to the number of elapsed time steps instead of the number of authentication events. | [RFC 6238](https://www.rfc-editor.org/rfc/rfc6238) |
| 2012-10 | RFC 6749 OAuth 2.0 | Obsoleted OAuth 1.0 with a framework of grant types. | [RFC 6749](https://www.rfc-editor.org/rfc/rfc6749) |
| 2012-10 | RFC 6750 bearer token usage | Defines how clients present OAuth 2.0 access tokens to resource servers. | [RFC 6750](https://www.rfc-editor.org/rfc/rfc6750) |
| 2014-02-25 | OpenID Connect Core 1.0 original Final | Added an identity layer on top of OAuth 2.0. | [OpenID Connect Core original Final](https://openid.net/specs/openid-connect-core-1_0-final.html) |
| 2014-10-09 | FIDO U2F 1.0 Proposed Standard | Hardware second factor with a separate key pair for each website. | [FIDO Alliance specifications](https://fidoalliance.org/specifications/download/) |
| 2015-05 | RFC 7519 JWT | Compact claims representation that can be signed (JWS), encrypted (JWE) or unsecured; OpenID Connect ID tokens are JWTs and are normally signed. | [RFC 7519](https://www.rfc-editor.org/rfc/rfc7519), [OpenID Connect Core 1.0 section 2](https://openid.net/specs/openid-connect-core-1_0.html#IDToken) |
| 2015-09 | RFC 7636 PKCE | Stops an intercepted authorization code from being redeemed by an attacker. | [RFC 7636](https://www.rfc-editor.org/rfc/rfc7636) |
| 2015-09 | RFC 7643 SCIM Core Schema | Common user and group schema for provisioning across domains. | [RFC 7643](https://www.rfc-editor.org/rfc/rfc7643) |
| 2015-09 | RFC 7644 SCIM Protocol | REST operations for creating and updating users across domains. | [RFC 7644](https://www.rfc-editor.org/rfc/rfc7644) |
| 2017-02-02 | FIDO UAF 1.1 Proposed Standard | Second FIDO protocol family beside U2F, identifier ps-20170202. | [FIDO Alliance specifications](https://fidoalliance.org/specifications/download/) |
| 2017-06 | NIST SP 800-63-3 | Previous generation of the NIST guidelines; withdrawn in August 2025 for Revision 4. | [NIST SP 800-63-3](https://csrc.nist.gov/pubs/sp/800/63/3/upd2/final) |
| 2018-03-29 | SPIFFE and SPIRE accepted into CNCF | Placed SPIFFE and SPIRE under CNCF project governance. | [CNCF SPIFFE](https://www.cncf.io/projects/spiffe/) |
| 2019-03-04 | FIDO2 WebAuthn Level 1 W3C Recommendation | Browser API for origin-bound credentials; the web half of FIDO2 alongside CTAP. | [W3C WebAuthn press release](https://www.w3.org/2019/03/pressrelease-webauthn-rec.html.en) |
| 2019-08 | RFC 8628 device authorization grant | Sign-in for devices without a browser or keyboard. | [RFC 8628](https://www.rfc-editor.org/rfc/rfc8628) |
| 2020-01 | RFC 8693 OAuth 2.0 token exchange | Standard way to swap one security token for another, with delegation and impersonation. | [RFC 8693](https://www.rfc-editor.org/rfc/rfc8693) |
| 2020-06-22 | SPIFFE and SPIRE entered CNCF incubation | Both projects moved up a maturity stage two years after acceptance. | [CNCF SPIFFE](https://www.cncf.io/projects/spiffe/) |
| 2020-10-20 | FIDO UAF 1.2 Proposed Standard | UAF messages carry the protocol version they use in the `upv` field of the operation header. | [FIDO Alliance specifications](https://fidoalliance.org/specifications/download/) |
| 2021-06-15 | CTAP 2.1 Proposed Standard | Authenticator protocol that pairs with WebAuthn in FIDO2, identifier ps-20210615. | [FIDO Alliance specifications](https://fidoalliance.org/specifications/download/) |
| 2022-05-05 | Passkey commitment by Apple Google Microsoft | Platform vendors backed multi-device FIDO credentials, called passkeys by some. | [FIDO Alliance announcement](https://fidoalliance.org/apple-google-and-microsoft-commit-to-expanded-support-for-fido-standard-to-accelerate-availability-of-passwordless-sign-ins/) |
| 2022-08 | SPIFFE and SPIRE graduated from CNCF | CNCF graduation requires a security audit and adopters in production; both projects met it four years after acceptance. | [CNCF SPIFFE](https://www.cncf.io/projects/spiffe/) |
| 2023-09 | RFC 9449 DPoP | Binds access tokens to a client key so stolen tokens cannot be replayed. | [RFC 9449](https://www.rfc-editor.org/rfc/rfc9449) |
| 2023-12-15 | OpenID Connect Core 1.0 Final with errata set 2 | Third published Core text, following errata set 1 in November 2014. | [OpenID Connect Core with errata](https://openid.net/specs/openid-connect-core-1_0.html) |
| 2025-01 | RFC 9700 OAuth 2.0 security best current practice | BCP 240; updates the security advice in RFCs 6749, 6750 and 6819. | [RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) |
| 2025-03-26 | MCP authorization revision dated March 26 | Authorization became optional, with OAuth 2.1 draft 12 when used. | [MCP authorization 2025-03-26](https://modelcontextprotocol.io/specification/2025-03-26/basic/authorization) |
| 2025-04 | RFC 9728 protected resource metadata | Lets a resource server advertise which authorization servers it trusts. | [RFC 9728](https://www.rfc-editor.org/rfc/rfc9728) |
| 2025-06-18 | MCP authorization revision dated June 18 | MCP servers became OAuth resource servers; clients and authorization servers SHOULD support dynamic client registration. | [MCP authorization 2025-06-18](https://modelcontextprotocol.io/specification/2025-06-18/basic/authorization) |
| 2025-07 | NIST SP 800-63 Revision 4 final | Incorporates the syncable authenticator guidance first published in April 2024 as SP 800-63Bsup1, a supplement to Revision 3, and adds wallet-based federation. | [NIST SP 800-63 Revision 4](https://pages.nist.gov/800-63-4/), [SP 800-63Bsup1](https://csrc.nist.gov/pubs/sp/800/63/b/sup1/final) |
| 2025-07-31 | NIST SP 800-63B-4 final | Authenticator volume; supersedes the 2020 edition of SP 800-63B. | [NIST SP 800-63B-4](https://csrc.nist.gov/pubs/sp/800/63/b/4/final) |
| 2025-11-25 | MCP authorization revision dated November 25 | Added client ID metadata documents; dynamic client registration changed from SHOULD to MAY alongside them. | [MCP authorization 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization) |
| 2026-07-28 | MCP specification revision dated July 28 | Current revision as of 2026-12; requests carry their own version. | [MCP specification 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28) |
| 2026-10-31 | OAuth 2.1 Internet-Draft revision 17 | Would obsolete RFCs 6749 and 6750; still a draft as of 2026-12. | [draft-ietf-oauth-v2-1-17](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-v2-1-17) |

## Still evolving, as of 2026-12

- OAuth 2.1 is an Internet-Draft (revision 17, dated 31 October 2026), not an RFC. The working group milestone to submit it to the IESG is December 2026.
- The MCP specification revision dated 2026-07-28 is the current one on the versioning page. The earlier authorization revisions in the table are history.
- The FIDO Alliance [specifications page](https://fidoalliance.org/specifications/download/) lists U2F 1.2 and CTAP 2.3 as Proposed Standards and CTAP 2.3.1 as a Working Draft.
