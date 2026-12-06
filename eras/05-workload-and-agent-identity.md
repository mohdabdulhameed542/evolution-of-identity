# Era 5: workload and agent identity

Identity extended from people to software. Workloads got cryptographic identities and token exchange between trust domains, and AI agent tooling started adopting OAuth resource-server patterns. This page covers SPIFFE and SPIRE, workload identity federation, protected resource metadata, MCP authorization revisions and Microsoft Entra Agent ID.

## Workload identity federation

A workload holds a token from an external identity provider and exchanges it for an access token from another provider. [RFC 8693](https://www.rfc-editor.org/rfc/rfc8693), OAuth 2.0 Token Exchange, standardises that request for tokens, including delegation and impersonation. The [Microsoft Entra documentation](https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation) describes trusting tokens from an external identity provider, such as GitHub Actions, Kubernetes or SPIFFE and SPIRE, and exchanging them for Microsoft access tokens. Entra does not use the RFC 8693 token-exchange grant for this; it uses the client credentials grant with the external token sent as `client_assertion`. The diagram is a generic illustration of that exchange.

```mermaid
sequenceDiagram
    participant W as Workload
    participant X as External IdP
    participant E as Target token service
    participant S as Target resource

    W->>X: Request token for the workload
    X-->>W: External token
    W->>E: Present external token, ask for access token
    E->>E: Validate external token against configured trust
    E-->>W: Access token
    W->>S: Call with access token
    S-->>W: Response
```

## Milestones

- [29 March 2018](https://www.cncf.io/projects/spiffe/): SPIFFE and SPIRE accepted into the CNCF; the [SPIRE page](https://www.cncf.io/projects/spire/) carries the same entry.
- [22 June 2020](https://www.cncf.io/projects/spiffe/): both projects reach the incubating stage ([SPIRE](https://www.cncf.io/projects/spire/)).
- August 2022: both projects graduate from the CNCF, on 23 August per the [SPIFFE page](https://www.cncf.io/projects/spiffe/) and 22 August per the [SPIRE page](https://www.cncf.io/projects/spire/).
- The [SPIFFE overview](https://spiffe.io/docs/latest/spiffe-about/overview/) describes open-source standards for identifying software systems, using SVIDs.
- [April 2025](https://www.rfc-editor.org/rfc/rfc9728): RFC 9728, OAuth 2.0 Protected Resource Metadata.
- MCP authorization revisions, identified by date:
  - [2025-03-26](https://modelcontextprotocol.io/specification/2025-03-26/basic/authorization): authorization is optional. Implementations follow OAuth 2.1 draft 12, PKCE is required, and RFC 8414 metadata and RFC 7591 dynamic registration are specified.
  - [2025-06-18](https://modelcontextprotocol.io/specification/2025-06-18/basic/authorization): the MCP server is an OAuth resource server, with RFC 9728 Protected Resource Metadata and RFC 8707 resource indicators required.
  - [2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization): adds OAuth Client ID Metadata Documents (draft 00), makes dynamic registration optional, and adds OpenID Connect Discovery and scope step-up.
  - [2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28): the current revision as of 2026-12.

## Microsoft Entra Agent ID

[Agent identities](https://learn.microsoft.com/en-us/entra/agent-id/what-are-agent-identities) are identity accounts in Microsoft Entra ID for AI agents, separate from application, workforce and workload identities. An agent can request tokens to call services, act with access granted to its own identity, or act on behalf of a user. As of 2026-12, the documentation says Agent ID is available for all Microsoft Entra customers, and that extending Entra security features to agents requires Microsoft Agent 365.

## Status as of 2026-12

[OAuth 2.1](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-v2-1-17) is an Internet-Draft (draft-ietf-oauth-v2-1-17, 31 October 2026), not an RFC, with a working group milestone to submit it to the IESG in December 2026. The MCP revisions that reference OAuth 2.1 therefore reference a draft.

## Open problems

Three problems remain open for agents acting on behalf of users.

- Agent delegation: an agent acts for a user and may call other agents or tools. [RFC 8693 section 4.1](https://www.rfc-editor.org/rfc/rfc8693#section-4.1) defines nested `act` claims that record successive actors, but a nested claim names who acted, not what authority each hop received. MCP scope step-up and resource indicators narrow access at the resource; recording the authority granted at each hop remains open.
- Audit: a resource server sees an access token, not the reasoning or the full chain behind a request. Tying a logged action to a user, an agent identity and a request purpose is left to each deployment to build.
- Revocation: stopping a running agent means revoking its tokens, credentials and any downstream grants. Short token lifetimes narrow the time a stolen token stays valid, and sender-constrained tokens such as [DPoP (RFC 9449, September 2023)](https://www.rfc-editor.org/rfc/rfc9449) stop a thief who has the token but not the bound key. Neither stops an agent that still holds its key, and how revocation propagates across delegated hops is open.

Workload identity moved from long-lived secrets toward short-lived identities and token exchange across trust domains. Agent identity is on the same path, and MCP authorization changed three times between March and November 2025.
