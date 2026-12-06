# Era 4: Strong authentication

Passwords alone stopped being enough, so authentication moved to one-time codes and then to public-key credentials bound to an origin. This page covers the OTP algorithms, WebAuthn, the 2022 FIDO commitment from three platform vendors, and the current NIST authenticator guidance.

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
- [4 March 2019](https://www.w3.org/TR/2019/REC-webauthn-1-20190304/): WebAuthn Level 1 has status W3C Recommendation on this date. The [W3C press release](https://www.w3.org/2019/03/pressrelease-webauthn-rec.html.en), also dated 4 March 2019, says [WebAuthn is a core component of FIDO2 alongside CTAP](https://www.w3.org/2019/03/pressrelease-webauthn-rec.html.en).
- [5 May 2022](https://fidoalliance.org/apple-google-and-microsoft-commit-to-expanded-support-for-fido-standard-to-accelerate-availability-of-passwordless-sign-ins/): Apple, Google and Microsoft commit to expanded support for the FIDO standard for passwordless sign-in. The page is dated May 5, 2022. The page title and the facts reviewed here do not use the word "passkeys", so treat this entry as the commitment announcement and not as a confirmed first use of that term.
- [31 July 2025](https://csrc.nist.gov/pubs/sp/800/63/b/4/final): NIST SP 800-63B-4 is final and [supersedes SP 800-63B](https://csrc.nist.gov/pubs/sp/800/63/b/4/final), which the same page dates 03/02/2020. The page gives the final version date as 07/31/25. A second NIST page, [pages.nist.gov/800-63-4](https://pages.nist.gov/800-63-4/), says NIST released final SP 800-63 Revision 4 in July 2025, which agrees at month level.

## Caveats

- The dates for RFC 4226 and RFC 6238 are month-level, as shown on the RFC pages.
- Earlier NIST revisions and earlier FIDO specifications are not dated here because no fetched page confirmed them.

## Summary

The sequence runs from shared-secret codes (HOTP, then TOTP) to origin-bound public-key credentials (WebAuthn). In the WebAuthn flow the relying party stores only a public key, so a database leak does not expose a reusable secret. The 2022 FIDO commitment from three platform vendors and the 2025 NIST final revision are the sources here that tie this model to deployment and to current assurance guidance. This page does not claim how widely any of it is deployed.
