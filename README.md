# Evolution of Identity

A cited timeline of how digital identity and authentication changed, from network authentication and directories to workload and agent identity. It is written for engineers new to the field. Each date and claim links inline to an official specification, standards body or vendor page. The timeline opens with the 1988 [MIT Kerberos dialogue](https://web.mit.edu/kerberos/dialogue.html) and runs to the 31 October 2026 OAuth 2.1 draft ([draft-ietf-oauth-v2-1-17](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-v2-1-17)).

## How to read

- [timeline.md](timeline.md) has one diagram by year and a table of milestones: date, milestone, why it mattered, source.
- The era pages go deeper on one period each and build on one another, so read them in order.
- The timeline records when each specification was published, not whether it is still current. Many are obsolete.

## Contents

1. [Network authentication and directories](eras/01-network-authentication-and-directories.md)
2. [Federation](eras/02-federation.md)
3. [Web delegation](eras/03-web-delegation.md)
4. [Strong authentication](eras/04-strong-authentication.md)
5. [Workload and agent identity](eras/05-workload-and-agent-identity.md)

## Structure

- One diagram and one table in `timeline.md`, listing the same milestones in the same order.
- One page per era under `eras/`, each linking its sources inline.
- [docs/sources.md](docs/sources.md) lists the source page behind each dated fact.
- CI runs lychee for links and markdownlint-cli2 for style. See [CONTRIBUTING.md](CONTRIBUTING.md) to run them locally.

## Scope

Items still changing are marked "as of 2026-12" in the timeline. Not covered: CTSS passwords, early Unix password hashing, Active Directory with Windows 2000 and OpenID 1.0. Open research on some of these is in [ISSUES.md](ISSUES.md).

To correct a date or claim, open an issue or pull request with the official page that states it.
