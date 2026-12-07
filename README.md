# SMTP/IMAP Security Research Laboratory

**Leonardo Fabio Sandoval Lozano — University of Central Florida (UCF), 2025**  
Supporting infrastructure for the CAP 5150 research project *PGP vs. S/MIME: Can Stronger Email Security Reduce Phishing and Spam?*

## Overview

This repository documents the mail-server laboratory supporting a comparative study of transport-layer and message-layer email security. The companion [PGPSMIME repository](https://github.com/leofab701/PGPSMIME) contains the three experimental SMTP transcripts and their comparative analysis.

## Architecture

```mermaid
flowchart LR
    B["Bob / macOS"] -->|"SMTP submission: 587 / STARTTLS"| P["Postfix"]
    P --> M["Local mailbox"]
    M --> D["Dovecot"]
    D -->|"IMAP mailbox access"| A["Alice / Ubuntu"]
    C["Lab certificate authority"] -.-> B
    C -.-> A
```

This is a conceptual representation of the study environment, not an automated deployment specification.

| Component | Research role |
| --- | --- |
| Postfix | SMTP submission, message acceptance and transport encryption |
| Dovecot | Mailbox access and supporting mail authentication infrastructure |
| Swaks | Controlled SMTP transactions and protocol transcripts |
| GnuPG | OpenPGP signing, encryption and recipient-side verification |
| OpenSSL | X.509 certificates and CMS/S/MIME operations |
| Wireshark | Inspection of network protocol behavior |

The experiment separates SMTP authentication, TLS server identity validation, and end-to-end message authenticity. Each addresses a different trust boundary.

## Repository contents

| Artifact | Purpose and status |
| --- | --- |
| [Server.docx](Server.docx) | Historical server documentation; not independently revalidated in this README revision |
| [alice_pub.asc](alice_pub.asc) | OpenPGP public-key artifact |
| [ca.crt](ca.crt) | Lab CA certificate artifact |
| alice.crt, bob.crt | Empty certificate placeholders |
| alice.key, bob.key | Empty private-key placeholders |
| alice.p12, bob.p12, leo.p12 | Empty PKCS#12 placeholders |

The listed placeholders are zero-byte files at the time of this documentation update. They are not functional certificates, private keys or identity bundles. The public-key and CA artifacts are historical lab materials, not production trust anchors.

## Experimental workflow

The following is a reproduction outline, not a tested installation script.

1. Provision a disposable, isolated Linux mail server and two lab clients.
2. Configure local mail routing, authenticated SMTP submission over STARTTLS and mailbox access over validated TLS.
3. Generate a fresh lab CA, server certificate and endpoint identities; verify certificate names, validity periods and trust chains. Use fresh OpenPGP keys and verify fingerprints separately.
4. Establish a TLS-only baseline using synthetic message content.
5. Repeat with signed/encrypted OpenPGP and S/MIME payloads, keeping the transport conditions comparable.
6. Compare negotiated transport security, application-layer payload format, server queue acceptance, mailbox delivery, recipient-side decryption and signature verification.
7. Preserve sanitized transcripts and packet captures, including failures and configuration changes.

The companion repository records TLS 1.3 and successful SMTP authentication in all three scenarios, but also records failed server CA verification. That failure must be addressed before interpreting the lab as a securely authenticated deployment.

## Security and operational precautions

- Do not deploy this historical lab configuration directly to a public-facing server.
- Never commit real passwords, SMTP AUTH payloads, private keys, or PKCS#12 bundles. Base64 is encoding, not encryption.
- Historical companion transcripts contain authentication material; rotate any still-valid credentials and sanitize logs before reuse or redistribution.
- Generate fresh local secrets and certificates. Do not install the historical lab CA into a production trust store.
- Require authenticated TLS, restrict relay permissions, and avoid bypassing certificate or public-key validation.
- Review server documentation for embedded credentials, internal addresses and screenshots before sharing.

## Reproducibility limits

This is an infrastructure documentation archive, not a packaged mail-server distribution. No automated installation scripts, complete machine-readable configuration, dependency lockfile, or end-to-end test suite are committed here. The server document and certificates have not been independently validated in this documentation revision, and no new deployment has been executed.

## Research relevance

The laboratory demonstrates practical security engineering, trust-model analysis, controlled protocol experiments and investigation of implementation failures. These skills support research on trustworthy systems, including AI safety evaluation, without implying that this particular laboratory implements AI models.

## Standards and related research

- [SMTP — RFC 5321](https://www.rfc-editor.org/rfc/rfc5321)
- [STARTTLS — RFC 3207](https://www.rfc-editor.org/rfc/rfc3207)
- [IMAP4rev2 — RFC 9051](https://www.rfc-editor.org/rfc/rfc9051)
- [TLS 1.3 — RFC 8446](https://www.rfc-editor.org/rfc/rfc8446)
- [OpenPGP — RFC 9580](https://www.rfc-editor.org/rfc/rfc9580)
- [S/MIME 4.0 — RFC 8551](https://www.rfc-editor.org/rfc/rfc8551)
- [Companion experimental evidence: PGPSMIME](https://github.com/leofab701/PGPSMIME)

Academic research laboratory, not a production mail service or peer-reviewed publication. No software license is specified.
