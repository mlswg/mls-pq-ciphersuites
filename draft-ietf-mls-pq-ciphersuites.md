---
title: ML-KEM and Hybrid Cipher Suites for Messaging Layer Security (MLS)
abbrev: MLS Cipher Suites with ML-KEM
docname: draft-ietf-mls-pq-ciphersuites-latest
ipr: trust200902
submissiontype: IETF  # also: "independent", "IAB", or "IRTF"
workgroup: MLS
area: sec
category: std
keyword:
 - ML-KEM
 - Kyber
 - post-quantum
 - post quantum KEM
 - KEM
 - PQ/T
 - hybrid
 - hybrid KEM
 - Key Encapsulation Mechanism

stand_alone: yes
pi: [toc, sortrefs, symrefs]

venue:
  group: MLS
  type: Working Group
  mail: mls@ietf.org
  arch: https://mailarchive.ietf.org/arch/browse/mls/
  github: mlswg/mls-pq-ciphersuites/
  latest: https://mlswg.github.io/mls-pq-ciphersuites/#go.draft-ietf-mls-pq-ciphersuites.html

author:
 -  ins: R. Mahy
    name: Rohan Mahy
    organization:
    email: rohan.ietf@gmail.com
 -  ins: R.L. Barnes
    name: Richard L. Barnes
    organization:
    email: rlb@ipv.sx


normative:
  SHS: DOI.10.6028/NIST.FIPS.180-4
  MLKEM: DOI.10.6028/NIST.FIPS.203
  MLDSA: DOI.10.6028/NIST.FIPS.204
  FIPS202: DOI.10.6028/NIST.FIPS.202
  GCM: DOI.10.6028/NIST.SP.800-38D

informative:
  CNSA2.0:
    target: https://media.defense.gov/2022/Sep/07/2003071836/-1/-1/0/CSI_CNSA_2.0_FAQ_.PDF
    title: "Commercial National Security Algorithm Suite 2.0 and Quantum Computing Frequently Asked Questions version 2.2"
    date: 2026-10
    author:
      org: National Security Agency
  SIDH-attack:
    target: https://eprint.iacr.org/2022/975
    title: "An efficient key recovery attack on SIDH"
    date: 2022
    author:
     -  name: Wouter Castryck
        org: KU Leuven
     -  name: Thomas Decru
        org: KU Leuven
  ECCG3.0:
    target: https://certification.enisa.europa.eu/document/download/66de2afa-4863-4115-8253-855a557b6967_en?filename=202612-eccg-acm-3.0.pdf
    title: "Agreed Cryptographic Mechanisms, Version 3.0"
    date: 2022-12
    author:
      org: European Union Agency for Cybersecurity (ENISA)


--- abstract

This specification registers new cipher suites for Messaging Layer Security (MLS) based on "post-quantum" algorithms, which are intended to be resilient to attack by quantum computers.
These cipher suites are constructed using the new Module-Lattice-Based Key-Encapsulation Mechanism (ML-KEM), optionally in combination with traditional elliptic curve Key Encapsulation Mechanisms (KEM), together with appropriate authenticated encryption, hash, and signature algorithms.

--- middle

# Introduction

The potential availability of a cryptographically-relevant quantum computer has caused concern that well-funded adversaries could overturn long-held assumptions about the security assurances of classical KEMs and classical cryptographic signatures, which are fundamental to modern security protocols, including the MLS protocol {{!RFC9420}}.

Of particular concern are "harvest now, decrypt later" attacks, by which an attacker could collect encrypted traffic now, before a quantum computer exists, and later use a quantum computer to break the confidentiality protections on the collected traffic.

In response to these concerns, the cryptographic community has defined "post-quantum" algorithms, which are designed to be resilient to attacks by quantum computers.
Symmetric algorithms can be made post-quantum secure simply by using longer keys and hashes.
For asymmetric operations such as KEMs and signatures, entirely new algorithms are needed.

This specification defines cipher suites that use the post-quantum secure ML-KEM algorithm {{MLKEM}} together with appropriate symmetric algorithms, and either traditional or Module-Lattice-Based Digital Signature Algorithm (ML-DSA) {{MLDSA}} post-quantum signature algorithms.
The traditional signature cipher suites address the risk of "harvest now, decrypt later" attacks, while not taking on the additional cost of post-quantum signatures.
The cipher suites with post-quantum signatures use either a pure post-quantum (pure-PQ) KEM or a Post-Quantum/Traditional (PQ/T) hybrid KEM.
Both ML-KEM and ML-DSA were standardized through a process managed by the United States National Institute of Standards and Technology (NIST).

| Value  | Name                                            | Rec | Ref     |
|:=======|:================================================|:====|:========|
| 0x0010 | MLS_128_MLKEM768X25519_AES128GCM_SHA256_Ed25519 |  Y  | RFCXXXX |
| 0x0011 | MLS_128_MLKEM768X25519_AES256GCM_SHA384_Ed25519 |  Y  | RFCXXXX |
| 0x0012 | MLS_128_MLKEM768P256_AES128GCM_SHA256_P256      |  Y  | RFCXXXX |
| 0x0013 | MLS_128_MLKEM768P256_AES256GCM_SHA384_P256      |  Y  | RFCXXXX |
| 0x0014 | MLS_192_MLKEM1024P384_AES256GCM_SHA384_P384     |  Y  | RFCXXXX |
| 0x0015 | MLS_128_MLKEM768_AES256GCM_SHA384_Ed25519       |  Y  | RFCXXXX |
| 0x0016 | MLS_128_MLKEM768_AES256GCM_SHA384_P256          |  Y  | RFCXXXX |
| 0x0017 | MLS_192_MLKEM1024_AES256GCM_SHA384_P384         |  Y  | RFCXXXX |
| 0x0018 | MLS_256_MLKEM1024P521_AES256GCM_SHA512_P521     |  Y  | RFCXXXX |
| 0x0020 | MLS_128_MLKEM768X25519_CHACHA20POLY1305_SHA384_MLDSA44 | Y | RFCXXXX |
| 0x0021 | MLS_192_MLKEM768_AES256GCM_SHA384_MLDSA65       |  Y  | RFCXXXX |
| 0x0022 | MLS_192_MLKEM1024_AES256GCM_SHA384_MLDSA87      |  Y  | RFCXXXX |
{: #cipher-suite-names title="Proposed new IANA cipher suite entries"}

> Note that security levels for an MLS cipher suite take the security level of the weakest component.


## Multiple variations

Following the pattern of base MLS, this specification defines several variations, to allow for users that prefer to only use NIST-approved cryptography, users that prefer a higher security level, users that prefer a PQ/T hybrid KEM or pure ML-KEM, and users that prefer traditional or PQ signatures.

While many deployments prefer hybrid KEMs, pure-PQ KEM cipher suites are preferred by some MLS deployments for use with the Amortized PQ MLS Combiner {{?I-D.ietf-mls-combiner}}, or to align with recommendations from the US government's Commercial National Security Algorithm Suite 2.0 {{CNSA2.0}}.

Some parts of the community wish to support the 128-bit security level with the same Authenticated Encryption with Associated Data (AEAD) {{!RFC5116}} algorithms and hash function as used in the default cipher suite registered in {{!RFC9420}}: (AES128 GCM {{GCM}}, and HMAC {{!RFC2104}} with SHA-256 {{SHS}}); while other parts of the community would like to transition immediately to AES256 GCM {{GCM}}, and HMAC {{!RFC2104}} with SHA-384 {{SHS}} as additional symmetric security margin at low cost.
Therefore the hybrid KEM, traditional signature cipher suites at the 128-bit security level (X25519/Ed25519 and P-256), are each registered once with AES128 GCM and SHA-256, and once with AES256 GCM and SHA-384.

The hybrid KEM, traditional signature cipher suite at the 256-bit security level (P-521) uses the same AEAD algorithm and hash function as the corresponding cipher suite registered in {{!RFC9420}} (0x0005): AES256 GCM {{GCM}}, and HMAC {{!RFC2104}} with SHA-512 {{SHS}}.
This allows deployments that use cipher suite 0x0005 to gain post-quantum confidentiality while keeping all other algorithms unchanged.

The hybrid KEM, PQ signature cipher suite uses the same hybrid KEM as the first cipher suite, the ChaCha20-Poly1305 {{!RFC8439}} AEAD algorithm, HMAC with SHA-384, and the pure-PQ signature algorithm ML-DSA-44.
ChaCha20-Poly1305 was chosen for acceptable performance when implemented entirely in software.

All other cipher suites specified in this specification use AES256 GCM {{GCM}} as the AEAD algorithm, and HMAC {{!RFC2104}} with SHA-384 {{SHS}} as the hash function.


## Size Concerns

The selection of an MLS cipher suite using ML-KEM (optionally with ML-DSA signatures) has significant implications on the size of structures sent on the wire and stored by MLS clients.
Except when using Partial MLS {{?I-D.ietf-mls-partial}}, when a new joiner is added to an MLS group, the new joiner must load the entire ratchet tree.
The ratchet tree contains a LeafNode object per client, which contains a public KEM key, a public signature key, and a signature.

For example, moving from the Mandatory to Implement (MTI) cipher suite to cipher suite 0x0010 (which uses the ML-KEM-768 plus X25519 hybrid KEM), adds 1184 bytes per client to the ratchet tree.
For a group of 1000 clients (a number frequently encountered in instant messaging applications of MLS), this adds over 1MB to the ratchet tree.
Using cipher suite 0x0021 (which uses the ML-KEM-768 KEM and ML-DSA-65 for signatures), adds over 6MB to the ratchet tree compared to the MTI cipher suite.
A group of 50000 clients using cipher suite 0x0021 would require an additional 300MB for its ratchet tree.

While not negligible, the slightly larger size of MLS messages caused by migrating from AES-128-GCM to AES-256-GCM or from SHA-256 to SHA-384 or to SHA-512 is insignificant compared to the size increases from traditional to PQ or hybrid KEMs or from traditional to PQ signatures.

The performance of ML-KEM and ML-DSA is comparable to the performance of traditional KEMs and signature algorithms.
It is unlikely to be a substantial barrier to deployment.


# Post-quantum KEM Cipher Suites

This specification defines the twelve new MLS cipher suites in {{cipher-suite-names}}.

MLS makes extensive use of Hybrid Public Key Encryption (HPKE) primitives  {{!I-D.ietf-hpke-hpke}}: KEMs, Key Derivation Functions (KDF), and Authenticated Encryption with Authenticated Data (AEAD).
The mapping of cipher suites to HPKE primitives, Hash-based Message Authentication Code (HMAC) hash functions, and TLS signature schemes values {{!RFC9846}} is as follows:

| Value  | KEM     | KDF    | AEAD   | Hash   | Signature              |
|:=======|:========|:=======|:=======|:=======|:=======================|
| 0x0010 | 0x647a  | 0x0001 | 0x0001 | SHA256 | ed25519                |
| 0x0011 | 0x647a  | 0x0002 | 0x0002 | SHA384 | ed25519                |
| 0x0012 | 0x0050  | 0x0001 | 0x0001 | SHA256 | ecdsa_secp256r1_sha256 |
| 0x0013 | 0x0050  | 0x0002 | 0x0002 | SHA384 | ecdsa_secp256r1_sha256 |
| 0x0014 | 0x0051  | 0x0002 | 0x0002 | SHA384 | ecdsa_secp384r1_sha384 |
| 0x0015 | 0x0041  | 0x0002 | 0x0002 | SHA384 | ed25519                |
| 0x0016 | 0x0041  | 0x0002 | 0x0002 | SHA384 | ecdsa_secp256r1_sha256 |
| 0x0017 | 0x0042  | 0x0002 | 0x0002 | SHA384 | ecdsa_secp384r1_sha384 |
| 0x0018 | 0x0052  | 0x0003 | 0x0002 | SHA512 | ecdsa_secp521r1_sha512 |
| 0x0020 | 0x647a  | 0x0002 | 0x0003 | SHA384 | mldsa44                |
| 0x0021 | 0x0041  | 0x0002 | 0x0002 | SHA384 | mldsa65                |
| 0x0022 | 0x0042  | 0x0002 | 0x0002 | SHA384 | mldsa87                |
{: #cipher-suite-algs title="Algorithms for new cipher suites"}

The hash used for the MLS transcript hash is the one referenced in the cipher suite name.
"SHA256", "SHA384", and "SHA512" refer to the SHA-256, SHA-384, and SHA-512 functions defined in {{SHS}}.

The PQ/T hybrid KEMs and the pure ML-KEM HPKE integration use the KEMs defined in {{!I-D.ietf-hpke-pq}}.
The signature scheme values for ML-DSA-44, ML-DSA-65, and ML-DSA-87 {{MLDSA}} are defined in {{!I-D.ietf-tls-mldsa}}.


## MLS_128_MLKEM768X25519_AES128GCM_SHA256_Ed25519

This is the same as Mandatory to Implement (MTI) cipher suite (0x0001), except that the KEM is replaced with a hybrid KEM.

- **Cipher Suite**: 0x0010 (MLS_128_MLKEM768X25519_AES128GCM_SHA256_Ed25519)
- **Security Level**: 128 bits
- **KEM**: ML-KEM-768 + X25519 (hybrid)
- **KDF**: HKDF-SHA256
- **AEAD**: AES128-GCM
- **Hash**: SHA-256
- **Signature**: Ed25519 (traditional)


## MLS_128_MLKEM768X25519_AES256GCM_SHA384_Ed25519

This is identical to the previous cipher suite, except that the KDF, AEAD, and Hash functions are stronger.

- **Cipher Suite**: 0x0011 (MLS_128_MLKEM768X25519_AES256GCM_SHA384_Ed25519)
- **Security Level**: 128 bits
- **KEM**: ML-KEM-768 + X25519 (hybrid)
- **KDF**: HKDF SHA-384
- **AEAD**: AES256-GCM
- **Hash**: SHA-384
- **Signature**: Ed25519 (traditional)


## MLS_128_MLKEM768P256_AES128GCM_SHA256_P256

This is the same as cipher suite 0x0002, except that the KEM is replaced with a hybrid KEM.

- **Cipher Suite**: 0x0012 (MLS_128_MLKEM768P256_AES128GCM_SHA256_P256)
- **Security Level**: 128 bits
- **KEM**: ML-KEM-768 + P-256 (hybrid)
- **KDF**: HKDF-SHA256
- **AEAD**: AES128-GCM
- **Hash**: SHA-256
- **Signature**: P-256 (traditional)


## MLS_128_MLKEM768P256_AES256GCM_SHA384_P256

This is identical to the previous cipher suite, except that the KDF, AEAD, and Hash functions are stronger.

- **Cipher Suite**: 0x0013 (MLS_128_MLKEM768P256_AES256GCM_SHA384_P256)
- **Security Level**: 128 bits
- **KEM**: ML-KEM-768 + P-256 (hybrid)
- **KDF**: HKDF-SHA384
- **AEAD**: AES256-GCM
- **Hash**: SHA-384
- **Signature**: P-256 (traditional)


## MLS_192_MLKEM1024P384_AES256GCM_SHA384_P384

This is the same as cipher suite 0x0007, except that the KEM is replaced with a hybrid KEM. (**Note**: the security level of cipher suite 0x0007 in {{Section 17.1 of RFC9420}} was incorrectly listed as 256 instead of 192.)

- **Cipher Suite**: 0x0014 (MLS_192_MLKEM1024P384_AES256GCM_SHA384_P384)
- **Security Level**: 192 bits
- **KEM**: ML-KEM-1024 + P-384 (hybrid)
- **KDF**: HKDF-SHA384
- **AEAD**: AES256-GCM
- **Hash**: SHA-384
- **Signature**: P-384 (traditional)


## MLS_128_MLKEM768_AES256GCM_SHA384_Ed25519

This is a pure-PQ KEM, traditional signature cipher suite using the Ed25519 signature algorithm (the same signature scheme as used in the MTI).

- **Cipher Suite**: 0x0015 (MLS_128_MLKEM768_AES256GCM_SHA384_Ed25519)
- **Security Level**: 128 bits
- **KEM**: ML-KEM-768 (pure-PQ)
- **KDF**: HKDF-SHA384
- **AEAD**: AES256-GCM
- **Hash**: SHA-384
- **Signature**: Ed25519 (traditional)


## MLS_128_MLKEM768_AES256GCM_SHA384_P256

This is a pure-PQ KEM, traditional signature cipher suite using the P-256 signature algorithm.

- **Cipher Suite**: 0x0016 (MLS_128_MLKEM768_AES256GCM_SHA384_P256)
- **Security Level**: 128 bits
- **KEM**: ML-KEM-768 (pure-PQ)
- **KDF**: HKDF-SHA384
- **AEAD**: AES256-GCM
- **Hash**: SHA-384
- **Signature**: P-256 (traditional)


## MLS_192_MLKEM1024_AES256GCM_SHA384_P384

This is a pure-PQ KEM, traditional signature cipher suite using the P-384 signature algorithm.

- **Cipher Suite**: 0x0017 (MLS_192_MLKEM1024_AES256GCM_SHA384_P384)
- **Security Level**: 192 bits
- **KEM**: ML-KEM-1024 (pure-PQ)
- **KDF**: HKDF-SHA384
- **AEAD**: AES256-GCM
- **Hash**: SHA-384
- **Signature**: P-384 (traditional)


## MLS_256_MLKEM1024P521_AES256GCM_SHA512_P521

This is the same as cipher suite 0x0005, except that the KEM is replaced with a hybrid KEM.

- **Cipher Suite**: 0x0018 (MLS_256_MLKEM1024P521_AES256GCM_SHA512_P521)
- **Security Level**: 256 bits
- **KEM**: ML-KEM-1024 + P-521 (hybrid)
- **KDF**: HKDF-SHA512
- **AEAD**: AES256-GCM
- **Hash**: SHA-512
- **Signature**: P-521 (traditional)


## MLS_128_MLKEM768X25519_CHACHA20POLY1305_SHA384_MLDSA44

This is a hybrid KEM, pure-PQ signature cipher suite, using an AEAD optimized for pure software implementation.

- **Cipher Suite**: 0x0020 (MLS_128_MLKEM768X25519_CHACHA20POLY1305_SHA384_MLDSA44)
- **Security Level**: 128 bits
- **KEM**: ML-KEM-768 + X25519 (hybrid)
- **KDF**: HKDF-SHA384
- **AEAD**: ChaCha20-Poly1305
- **Hash**: SHA-384
- **Signature**: ML-DSA-44 (pure-PQ)


## MLS_192_MLKEM768_AES256GCM_SHA384_MLDSA65

This is a pure-PQ KEM, pure-PQ signature cipher suite.

- **Cipher Suite**: 0x0021 (MLS_192_MLKEM768_AES256GCM_SHA384_MLDSA65)
- **Security Level**: 192 bits
- **KEM**: ML-KEM-768 (pure-PQ)
- **KDF**: HKDF-SHA384
- **AEAD**: AES256-GCM
- **Hash**: SHA-384
- **Signature**: ML-DSA-65 (pure-PQ)


## MLS_192_MLKEM1024_AES256GCM_SHA384_MLDSA87

This is a pure-PQ KEM, pure-PQ signature cipher suite with a larger security margin for the pure-PQ algorithms.

- **Cipher Suite**: 0x0022 (MLS_192_MLKEM1024_AES256GCM_SHA384_MLDSA87)
- **Security Level**: 192 bits
- **KEM**: ML-KEM-1024 (pure-PQ)
- **KDF**: HKDF-SHA384
- **AEAD**: AES256-GCM
- **Hash**: SHA-384
- **Signature**: ML-DSA-87 (pure-PQ)



# The MLS KDF

ML-KEM uses the SHAKE and SHA-3 algorithms {{FIPS202}} internally (see Section 4.1 of {{MLKEM}}).
Likewise the four hybrid KEMs {{!I-D.irtf-cfrg-concrete-hybrid-kems}} used in this specification use SHAKE as a Pseudo-Random Generator (PRG) and SHA-3 as a KDF inside the hybrid combiner.

Separately from those KEM internals, MLS selects an HPKE KDF for the cipher suite itself.
{{Section 4.2 of !I-D.ietf-hpke-hpke}} defines two kinds of HPKE KDFs: two-stage KDFs (such as HKDF), which expose separate `Extract` and `Expand` functions, and one-stage KDFs (such as the SHAKE and TurboSHAKE KDFs in {{Section 5 of !I-D.ietf-hpke-pq}}), which expose only a single `Derive` function.
Because MLS 1.0 calls `Extract` and `Expand` directly across the ratchet tree {{Section 7.4 of RFC9420}}, the key schedule {{Section 8 of RFC9420}} (for example, to mix commit secrets and pre-shared keys), and the secret tree {{Section 9 of RFC9420}}, it requires a two-stage KDF and cannot use a one-stage KDF without extensive changes to MLS.
For that reason, all cipher suites in this document use the two-stage HKDF algorithms `HKDF-SHA256`, `HKDF-SHA384`, or `HKDF-SHA512` as the KDF referenced in {{cipher-suite-algs}}.


# ML-DSA with MLS

For the cipher suites using ML-DSA, the `SignaturePublicKey` ({{Section 5.1.1 of RFC9420}}) is the ML-DSA public key encoded with `pkEncode` (Algorithm 22 of {{MLDSA}}), not a SubjectPublicKeyInfo structure, and a signature is the byte string output by ML-DSA.Sign (Algorithm 2 of {{MLDSA}}).
`SignWithLabel` and `VerifyWithLabel` ({{Section 5.1.2 of RFC9420}}) use ML-DSA.Sign and ML-DSA.Verify (Algorithm 3 of {{MLDSA}}) with the serialized `SignContent` as the message and with the {{MLDSA}} context (ctx) parameter set to the empty string; the MLS label carried in `SignContent` provides domain separation.


# Migrating Cipher Suites

This specification does not modify the Mandatory-To-Implement (MTI) cipher suite (0x0001), which uses X25519 for key exchange, AES-128-GCM for HPKE, HKDF over SHA2-256, and Ed25519 for signatures ({{Section 17.1 of RFC9420}}).

The ReInit mechanism ({{Section 11.2 of !RFC9420}}) was designed to make it relatively straightforward to migrate an existing MLS group to another the cipher suite.
This mechanism relies on the `capabilities.cipher_suites` advertisements in the LeafNodes of each client.

Because of the variety of different applications using MLS and their different needs, interoperability is likely to be managed on a per-application basis.
For example, the More Instant Messaging Interoperability (MIMI) WG could define an MLS cipher suite that is MTI among MIMI implementations.
Popular MLS stack implementations already implement most or all of the registered cipher suites.


# IANA Considerations

This specification requests that IANA add the entries in {{cipher-suite-names}} to the "MLS Cipher Suites" registry under the "Messaging Layer Security" registry group, replacing "XXXX" with the RFC number assigned to this specification.


# Security Considerations

## Traditional vs. PQ signatures

The first nine cipher suites defined in this specification combine a post-quantum (or PQ/T hybrid) KEM with a traditional signature algorithm.
As such, they are designed to provide confidentiality against quantum and classical attacks, but provide authenticity against classical attacks only.
Thus, these cipher suites do not provide full post-quantum security, only post-quantum confidentiality.
That post-quantum confidentiality holds only against passive attackers, such as those mounting "harvest now, decrypt later" attacks.
An attacker able to forge the traditional signatures, or the credentials that bind the signature keys to identities, can inject KeyPackages or group operations and thereby compromise the confidentiality of later epochs.

The last three cipher suites also use post-quantum signature algorithms.

## Hybrid vs. pure-PQ KEMs

Proponents of hybrid KEMs highlight that ML-KEM, lattice-based cryptography, and post-quantum cryptography generally are relatively new.
It is possible that a new attack on the ML-KEM algorithm specifically or a new mathematical proof could result in a sudden catastrophic break of ML-KEM, as with the attack on the Supersingular Isogeny Diffie-Hellman (SIDH) protocol {{SIDH-attack}}.
For example, this is the position taken by the European Cybersecurity Certification Group (ECCG) Sub-group on Cryptography {{ECCG3.0}}.

Others argue that the vast majority of practical attacks against deployed systems exploit implementation errors rather than break cryptographic algorithms directly.
They point out that hybrid algorithms are inherently complicated and that implementing them well is considerably harder than implementing ML-KEM well, and a more likely source of vulnerabilities "in the wild".
For example, this is the position taken by the United States federal government {{CNSA2.0}}.

The MLS Working Group does not take a position on this matter.
The Cryptographic Forum Research Group of the Internet Research Task Force defined all four of the hybrid KEMs used in this specification.
The cipher suites with hybrid KEMs are considered broadly applicable.
The pure-PQ KEM cipher suites defined in this specification are broadly applicable when paired with a traditional cipher suite using the Amortized PQ MLS Combiner {{?I-D.ietf-mls-combiner}}.
They are also specifically applicable whenever the risk of a hybrid implementation failure is deemed more likely or more serious than a break of the underlying cryptography; or when the deployment is required to use pure-PQ KEMs, for example when following {{CNSA2.0}}.

## Randomness

The MLS protocol, and the cipher suites defined in this document require a cryptographically secure pseudorandom number generator.
If the randomness used for KEM encapsulation is low entropy or compromised because of a broken or subverted random number generator, the confidentiality guarantees of HPKE degrade significantly.
Such a situation could also lead to the reuse of the same KEM shared secret and thus to the reuse of same key-nonce pairs for the AEAD.
The AEADs used in the cipher suites defined in this document are not secure in case of nonce reuse.

The same level of randomness is necessary for key generation for all KEMs and signature algorithms mentioned in this document, and for randomized signature generation, especially P-256 and P-384 signatures, unless deterministically generated per {{?RFC6979}}.

One way for applications to mitigate the impacts of bad ephemeral randomness is to combine ephemeral randomness with a local long-term secret that has been generated securely, as described in {{?RFC8937}}.

## Algorithm-specific considerations

For security considerations related to the KEMs used in this specification, please see the documents that define those KEMs: {{!I-D.ietf-hpke-pq}}, {{!I-D.irtf-cfrg-hybrid-kems}}, and {{!I-D.irtf-cfrg-concrete-hybrid-kems}}.
For security considerations related to the post-quantum signature algorithms used in this specification, please see {{!I-D.ietf-tls-mldsa}} and {{!RFC9881}}.


--- back

# Acknowledgments
{:numbered="false"}

This work would not be possible without the hard work of the CFRG Hybrid KEM design team: Aron Wussler, Bas Westerbaan, Deirdre Connolly, Mike Ounsworth, Nick Sullivan, and Stephen Farrell.
Thanks also to Joël Alwen, Marta Mularczyk, and Britta Hale.
Mark Atwood provided useful corrections and clarifications.
