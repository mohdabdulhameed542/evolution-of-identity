# Era 4: strong authentication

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
    A-->>B: Signature over authenticatorData and SHA-256 of clientDataJSON
    B->>R: Send authenticatorData, clientDataJSON and signature
    R->>R: Check challenge and origin inside clientDataJSON
    R->>R: Check rpIdHash in authenticatorData against SHA-256 of the RP ID
    R->>R: Verify signature with stored public key
```

## Milestones

- [December 2005](https://www.rfc-editor.org/rfc/rfc4226): RFC 4226 defines HOTP, the HMAC-based one-time password algorithm.
- [May 2011](https://www.rfc-editor.org/rfc/rfc6238): RFC 6238 defines TOTP, the time-based one-time password algorithm.
- [9 October 2014](https://fidoalliance.org/specifications/download/): FIDO U2F 1.0 Proposed Standard, dated by its document identifier on the FIDO Alliance specifications page. The [U2F overview](https://fidoalliance.org/specs/u2f-specs-1.0-bt-nfc-id-amendment/fido-u2f-overview.html) describes a physical second factor that creates a separate key pair for each website, so a key issued to one site cannot be used at another.
- [2 February 2017](https://fidoalliance.org/specifications/download/): FIDO UAF 1.1 Proposed Standard, identifier ps-20170202. [UAF 1.2](https://fidoalliance.org/specifications/download/) follows as ps-20201020, dated 20 October 2020.
- [June 2017](https://csrc.nist.gov/pubs/sp/800/63/3/upd2/final): NIST SP 800-63-3, the guideline generation that SP 800-63-4 replaced. NIST withdrew it on 1 August 2025.
- [4 March 2019](https://www.w3.org/TR/2019/REC-webauthn-1-20190304/): WebAuthn Level 1 became a W3C Recommendation. The [W3C press release](https://www.w3.org/2019/03/pressrelease-webauthn-rec.html.en) calls WebAuthn a core component of FIDO2 alongside CTAP. [WebAuthn Level 2 followed on 8 April 2021](https://www.w3.org/TR/webauthn-2/), and [CTAP 2.1](https://fidoalliance.org/specifications/download/), identifier ps-20210615, on 15 June 2021.
- [5 May 2022](https://fidoalliance.org/apple-google-and-microsoft-commit-to-expanded-support-for-fido-standard-to-accelerate-availability-of-passwordless-sign-ins/): Apple, Google and Microsoft commit to expanded support for the FIDO standard for passwordless sign-in. The announcement refers to the resulting sign-in credential as a "passkey". The FIDO Alliance's [passkeys page](https://fidoalliance.org/passkeys/) describes a passkey as a cryptographic credential tied to one account and unlocked with the device's own method, built on FIDO2 (WebAuthn and CTAP).
- [31 July 2025](https://csrc.nist.gov/pubs/sp/800/63/b/4/final): NIST SP 800-63B-4 is final and [supersedes SP 800-63B](https://csrc.nist.gov/pubs/sp/800/63/b/4/final), which the same page dates 03/02/2020. The full [SP 800-63 Revision 4](https://pages.nist.gov/800-63-4/) suite was released in July 2025 and incorporates the syncable authenticator guidance, such as synced passkeys, that NIST first published in April 2024 as [SP 800-63Bsup1](https://csrc.nist.gov/pubs/sp/800/63/b/sup1/final), a supplement to Revision 3.

## As of 2026-12

The [FIDO Alliance specifications page](https://fidoalliance.org/specifications/download/) lists U2F 1.2 and CTAP 2.3 as Proposed Standards, and CTAP 2.3.1 as a Working Draft.

## Summary

The sequence runs from shared-secret codes (HOTP, then TOTP) to origin-bound public-key credentials (WebAuthn). In the WebAuthn flow the relying party stores only a public key, so a database leak does not expose a reusable secret. U2F put the key-pair-per-site idea on hardware keys in 2014, the 2022 passkey commitment from three platform vendors extended it to multi-device credentials, and NIST SP 800-63B-4 is the current assurance guidance.
