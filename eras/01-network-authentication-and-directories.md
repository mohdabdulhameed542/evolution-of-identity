# Era 1: network authentication and directories

This era covers the directory and certificate standards, the Kerberos ticket protocol, LDAP and RADIUS. Authentication here happens inside one administrative domain, against a server the organization runs.

## Core idea: Kerberos ticket exchange

The client proves who it is to an authentication server once, receives a ticket-granting ticket, and uses it to obtain tickets for individual services. The diagram is a simplified illustration of the exchange specified in [RFC 4120](https://www.rfc-editor.org/rfc/rfc4120), not a full message listing.

```mermaid
sequenceDiagram
    participant C as Client
    participant AS as Authentication server
    participant TGS as Ticket-granting server
    participant S as Service
    C->>AS: Request ticket-granting ticket for user
    AS-->>C: Ticket-granting ticket and session key
    C->>TGS: Request service ticket, present ticket-granting ticket
    TGS-->>C: Service ticket
    C->>S: Present service ticket
    S-->>C: Access granted
```

## Milestones

- February 1988: the [MIT Kerberos dialogue](https://web.mit.edu/kerberos/dialogue.html) is written. It says the system was designed and implemented at MIT Project Athena, was first named Charon and then Kerberos, and resembles a paper at Winter USENIX 1988. The page gives no dates for Project Athena itself.
- November 1988: [ITU-T X.500](https://www.itu.int/rec/T-REC-X.500/en), The Directory, Overview of concepts, models and services. X.500 (11/88) is the earliest edition listed, now superseded.
- November 1988: [ITU-T X.509](https://www.itu.int/rec/T-REC-X.509) first edition, X.509 (11/88). The same page lists later editions: 11/93, 08/97, 03/00, 08/05, 11/08, 10/12, 10/16 and 10/19.
- July 1993: [RFC 1487](https://www.rfc-editor.org/rfc/rfc1487), X.500 Lightweight Directory Access Protocol. It gives clients a lighter route to X.500 data. It is now obsolete (see RFC 1777 and RFC 3494).
- September 1993: [RFC 1510](https://www.rfc-editor.org/rfc/rfc1510), The Kerberos Network Authentication Service (V5). It is marked obsolete, superseded by RFC 4120.
- January 1997: [RFC 2058](https://www.rfc-editor.org/rfc/rfc2058), Remote Authentication Dial In User Service (RADIUS). It is obsolete, replaced by RFC 2138.
- December 1997: [RFC 2251](https://www.rfc-editor.org/rfc/rfc2251), Lightweight Directory Access Protocol (v3). It was replaced by RFCs 4510 through 4513.
- June 2000: [RFC 2865](https://www.rfc-editor.org/rfc/rfc2865), RADIUS. It obsoletes RFC 2138.
- July 2005: [RFC 4120](https://www.rfc-editor.org/rfc/rfc4120), The Kerberos Network Authentication Service (V5). It obsoletes RFC 1510.
- June 2006: [RFC 4510](https://www.rfc-editor.org/rfc/rfc4510), LDAP Technical Specification Road Map. It lists RFC 2251 among the obsoleted LDAP RFCs.
- May 2008: [RFC 5280](https://www.rfc-editor.org/rfc/rfc5280), Internet X.509 PKI Certificate and CRL Profile. It states that X.509 was first published in 1988 as part of X.500, v2 came in 1993, and basic v3 was completed in June 1996.

## What the next era addressed

The standards above authenticate a user to a server in the same domain. The federation era moves to sign-in across organizational boundaries: [SAML 2.0 was approved as an OASIS Standard on 1 March 2005](https://www.oasis-open.org/standard/saml/), followed by [OpenID Authentication 2.0 on 5 December 2007](https://openid.net/specs/openid-authentication-2_0.html) and [OpenID Connect Core 1.0 on 25 February 2014](https://openid.net/specs/openid-connect-core-1_0-final.html). See [02-federation.md](02-federation.md).
