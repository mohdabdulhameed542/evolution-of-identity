# Evolution of Identity

A cited timeline of how digital identity and authentication changed, from network authentication and directories to workload and agent identity. It is written for engineers new to the field. Every date and claim links inline to the page it came from. The timeline runs from 1988 ([X.509 first edition](https://www.itu.int/rec/T-REC-X.509)) to the 31 October 2026 OAuth 2.1 draft ([IETF datatracker](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/)).

## How to read

- `timeline.md` has one diagram by year and a table of milestones. Each row gives the date, the milestone, a one-line reason it mattered, and the source.
- The era pages go deeper on one period each. Read them in order, because each era builds on the previous one.
- Many specifications are marked obsolete by their own source pages. The timeline records when each was published, not whether it is current.

## Quickstart

Nothing to install. No account, tenant or permissions are needed.

1. Read [timeline.md](timeline.md).
2. Read the era pages listed below.

## Requirements and permissions

Reading needs only repository access. The diagram needs a Markdown renderer with Mermaid timeline support, such as GitHub. To run the CI checks locally, install [lychee](https://github.com/lycheeverse/lychee) and [markdownlint-cli2](https://github.com/DavidAnson/markdownlint-cli2).

## Design

- One diagram and one table in `timeline.md`, kept in the same order.
- One page per era under `eras/`, each citing its sources inline.
- [docs/sources.md](docs/sources.md) lists every fact used, with the page it came from.
- CI checks links with lychee and Markdown style with markdownlint-cli2. A passing link check does not prove a claim.

## Contents

1. [Network authentication and directories](eras/01-network-authentication-and-directories.md)
2. [Federation](eras/02-federation.md)
3. [Web delegation](eras/03-web-delegation.md)
4. [Strong authentication](eras/04-strong-authentication.md)
5. [Workload and agent identity](eras/05-workload-and-agent-identity.md)

## Sources and corrections

- All source pages were fetched on 2026-12-06. Only items dated by a fetched page are included.
- Where two sources disagree, the page says so. SPIFFE and SPIRE graduation dates differ by one day between the two CNCF pages.
- To fix a date or claim, open an issue or pull request with a primary source. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Limitations

These items are left out because no fetched source confirmed their dates:

- CTSS passwords
- Early Unix password hashing, including the 1979 crypt paper
- Active Directory launch
- SAML 1.0
- OpenID 1.0
- FIDO U2F and UAF

Open work on some of these is tracked in [ISSUES.md](ISSUES.md).
