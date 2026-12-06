# Era 4: Strong authentication

Passwords alone stopped being enough, so authentication moved to one-time codes and then to public-key credentials bound to an origin. This page covers the OTP algorithms, FIDO U2F, WebAuthn and FIDO2, passkeys, and the current NIST authenticator guidance.

## WebAuthn flow

High-level registration and assertion between a user agent, a relying party and an authenticator. Illustrative only; it omits challenge formats, attestation options and error paths.

```mermaid
sequenceDiagram
    participant A as Authenticator
    participant B as Browser
    participant R as Relying party

    Note over A,R: Registration
    B->>R: Start registration
    R-->>B: Challenge and relying party ID
    B->>A: Create credential for this origin
    A-->>B: New public key and credential ID
    B->>R: Send public key and credential ID
    R->>R: Store public key for the user

    Note over A,R: Assertion
    B->>R: Start sign-in
    R-->>B: Fresh challenge
    B->>A: Get assertion for this origin
    A-->>B: Signature over challenge
    B->>R: Send signed assertion
    R->>R: Verify signature with stored public key
```

## Milestones

- [December 2005](https://www.rfc-editor.org/rfc/rfc4226): RFC 4226 defines HOTP, the HMAC-based one-time password algorithm. The RFC page is dated December 2005.
- [May 2011](https://www.rfc-editor.org/rfc/rfc6238): RFC 6238 defines TOTP, the time-based one-time password algorithm. The RFC page is dated May 2011.
- [9 October 2014](https://fidoalliance.org/specifications/download/): FIDO U2F 1.0 Proposed Standard, dated by its document identifier on the FIDO Alliance specifications page. The [U2F overview](https://fidoalliance.org/specs/u2f-specs-1.0-bt-nfc-id-amendment/fido-u2f-overview.html) describes a physical second factor that creates a separate key pair for each website, so a key issued to one site cannot be used at another.
- [4 March 2019](https://www.w3.org/TR/2019/REC-webauthn-1-20190304/): WebAuthn Level 1 became a W3C Recommendation. The [W3C press release](https://www.w3.org/2019/03/pressrelease-webauthn-rec.html.en) calls WebAuthn a core component of FIDO2 alongside CTAP. [WebAuthn Level 2 followed on 8 April 2021](https://www.w3.org/TR/webauthn-2/).
- [5 May 2022](https://fidoalliance.org/apple-google-and-microsoft-commit-to-expanded-support-for-fido-standard-to-accelerate-availability-of-passwordless-sign-ins/): Apple, Google and Microsoft commit to expanded support for the FIDO standard for passwordless sign-in. The announcement refers to the resulting sign-in credential as a "passkey". The FIDO Alliance's [passkeys page](https://fidoalliance.org/passkeys/) describes a passkey as a cryptographic credential tied to one account and unlocked with the device's own method, built on FIDO2 (WebAuthn and CTAP).
- [31 July 2025](https://csrc.nist.gov/pubs/sp/800/63/b/4/final): NIST SP 800-63B-4 is final and [supersedes SP 800-63B](https://csrc.nist.gov/pubs/sp/800/63/b/4/final), which the same page dates 03/02/2020. The page gives the final version date as 07/31/25. A second NIST page, [pages.nist.gov/800-63-4](https://pages.nist.gov/800-63-4/), says NIST released final SP 800-63 Revision 4 in July 2025, which agrees at month level.

## As of 2026-12

The [FIDO Alliance specifications page](https://fidoalliance.org/specifications/download/) lists U2F 1.2 and CTAP 2.3 as Proposed Standards, and CTAP 2.3.1 as a Working Draft. Month-level dates for RFC 4226 and RFC 6238 are the precision the RFC pages give.

## Summary

The sequence runs from shared-secret codes (HOTP, then TOTP) to origin-bound public-key credentials (WebAuthn). In the WebAuthn flow the relying party stores only a public key, so a database leak does not expose a reusable secret. U2F put the key-pair-per-site idea on hardware keys in 2014, the 2022 passkey commitment from three platform vendors extended it to multi-device credentials, and NIST SP 800-63B-4 is the current assurance guidance. No adoption figures are claimed here.
