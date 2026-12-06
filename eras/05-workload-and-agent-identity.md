# Era 5: Workload and agent identity

Identity extended from people to software. Workloads got cryptographic identities and token exchange between trust domains, and AI agent tooling started adopting OAuth resource-server patterns. This page covers SPIFFE and SPIRE, workload identity federation, protected resource metadata, MCP authorization revisions and Microsoft Entra Agent ID.

## Workload identity federation

A workload holds a token from an external identity provider and exchanges it for an access token from another provider. The [Microsoft Entra documentation](https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation) describes exchanging external IdP tokens (GitHub Actions, Kubernetes, SPIFFE and SPIRE and others) for Microsoft access tokens. The diagram is a generic illustration of that exchange, not a protocol definition from that page.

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

- [29 March 2018](https://www.cncf.io/projects/spiffe/): SPIFFE and SPIRE accepted into the CNCF. The [SPIRE project page](https://www.cncf.io/projects/spire/) carries the same acceptance entry.
- [22 June 2020](https://www.cncf.io/projects/spiffe/): both projects move to incubating, per the CNCF project pages ([SPIFFE](https://www.cncf.io/projects/spiffe/), [SPIRE](https://www.cncf.io/projects/spire/)).
- Graduation, with a one-day discrepancy between sources: the [SPIFFE page](https://www.cncf.io/projects/spiffe/) gives 23 August 2022 and the [SPIRE page](https://www.cncf.io/projects/spire/) gives 22 August 2022. This page does not resolve the difference.
- SPIFFE itself: the [SPIFFE overview](https://spiffe.io/docs/latest/spiffe-about/overview/) describes open-source standards for identifying software systems, with SVIDs. It gives no history dates, so no origin date before CNCF acceptance is claimed.
- Workload identity federation: the [Entra page](https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation) was last updated 2026-08-13. It gives no launch date, so no launch year is claimed.
- [April 2025](https://www.rfc-editor.org/rfc/rfc9728): RFC 9728, OAuth 2.0 Protected Resource Metadata. The RFC page is dated April 2025.
- MCP authorization revisions. The dates below come from the specification version identifiers, which are dates, not from separate release announcements.
  - [2025-03-26](https://modelcontextprotocol.io/specification/2025-03-26/basic/authorization): authorization is optional. Implementations must follow OAuth 2.1 draft 12, PKCE is required, and RFC 8414 metadata and RFC 7591 dynamic registration are specified.
  - [2025-06-18](https://modelcontextprotocol.io/specification/2025-06-18/basic/authorization): the MCP server is an OAuth resource server. The revision requires RFC 9728 Protected Resource Metadata and RFC 8707 resource indicators.
  - [2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization): adds OAuth Client ID Metadata Documents (draft 00), makes dynamic registration optional, and adds OpenID Connect Discovery and scope step-up.
  - [2026-07-28](https://modelcontextprotocol.io/specification/versioning): the versioning page names this as the current revision.
- Microsoft Entra Agent ID: the [documentation](https://learn.microsoft.com/en-us/entra/agent-id/identity-platform/what-is-agent-id) redirects to what-are-agent-identities and was updated 2026-11-17. It describes agent identities as a construct in Entra ID for AI agents, distinct from application and human identities, and says [Agent ID is available to all Entra customers](https://learn.microsoft.com/en-us/entra/agent-id/identity-platform/what-is-agent-id). It gives no announcement date, so none is claimed.

## Caveats

- [OAuth 2.1](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/) is still an Internet-Draft (draft-ietf-oauth-v2-1-17, latest version dated 31 October 2026). It is not an RFC, and the page lists a working group milestone to submit to the IESG in December 2026. The MCP revisions that reference OAuth 2.1 reference a draft, not a published standard.
- Documentation "updated" dates for Microsoft pages are page update dates, not feature dates.

## Open problems

The items below are the author's assessment. They are not findings from the sources cited above.

- Agent delegation: an agent acts for a user, and possibly calls other agents or tools. The cited sources describe scoped access (MCP scope step-up, resource indicators) but this page does not establish a standard way to express a multi-hop chain of who delegated what to whom.
- Audit: a resource server sees an access token, not the reasoning or the full chain behind a request. Linking a logged action back to a user, an agent identity and a request purpose is not settled by anything cited here.
- Revocation: stopping a running agent means revoking tokens, credentials and any downstream grants it already holds. Short token lifetimes and sender-constrained tokens such as [DPoP (RFC 9449, September 2023)](https://www.rfc-editor.org/rfc/rfc9449) narrow the window, but how revocation propagates across delegated hops is open.

Workload identity moved from long-lived secrets toward short-lived, attested identities and cross-domain token exchange. Agent identity is following the same path with less settled semantics, and the specs cited here are still changing: MCP authorization had three dated revisions between March and November 2025, and OAuth 2.1 is unfinished. Design for revisions to land after your deployment does.
