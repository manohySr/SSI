# Generality of Self-Sovereign Identity

## Introduction

The web evolved from Web 1.0, where users could mainly read information online, to Web 2.0, where users could also publish information. The next stage, Web 3.0, adds user ownership of data. In Web 3.0, people can read, write, and control their data while using the internet.

We want to build a self-sovereign identity (SSI) system in which a person owns their identity and personal information and can use it without unnecessarily revealing sensitive data. Instead of allowing a centralized entity to control all personal data, SSI gives users control over their own information.

We plan to build a proof of concept or minimum viable product. Because national-level production is beyond our available resources, our first objective is an experiment that validates the key ideas and architecture.

Madagascar is still developing its digital infrastructure, and Malagasy organizations continue to digitize physical records. This context provides an opportunity to consider SSI principles directly, rather than first building a fully centralized identity platform.

## Big Picture

The following architecture illustrates one possible approach:

![A verifiable credential architecture](image.png)

*Figure: A verifiable credential architecture*

- **Issuer:** Creates and signs a credential with a private key.
- **Identity holder:** Stores the credential in a digital wallet and controls when to present it.
- **Verifier:** Checks whether the credential comes from a trusted issuer, has not been tampered with, and is still valid.

For example:

- The issuer creates a claim such as “student enrolled” and signs it with a private key.
- The holder stores the signed credential in a wallet application and chooses when to present it.
- The verifier confirms the issuer's signature, the credential's integrity, and its validity.

This figure demonstrates one way to achieve our objective. Several other architectures may also meet SSI requirements, and we will examine them later.

## What Is Self-Sovereign Identity (SSI)?

Self-sovereign identity is an approach that allows people to share data without relying on a centralized authority or intermediary to own or control their personal information. SSI communications are secure and decentralized. Individuals can store credentials in a digital wallet that they control and use cryptographic proofs to share only the information required for a particular interaction.

The holder may revoke access or stop sharing a credential at any time, improving privacy and giving individuals greater control over their data.

The term *self-sovereign identity* contains three important concepts:

- **Self:** Individual, personal, and user-centered.
- **Sovereign:** Independent, self-governing, and empowered to make decisions without asking permission.
- **Identity:** The distinguishing characteristics, attributes, and behaviors through which a person or entity is recognized.

## Properties and Principles of SSI

Christopher Allen describes the foundations of SSI as security, controllability, and portability. The principles commonly associated with SSI are:

- **Existence:** Users must have an independent existence.
- **Control:** Users must control their identities.
- **Access:** Users must have access to their own data.
- **Transparency:** Systems and algorithms must be transparent.
- **Persistence:** Identities must remain usable over time.
- **Portability:** Identity information and services must be transferable.
- **Interoperability:** Identities should be usable across as many systems as possible.
- **Consent:** Users must agree to the use of their identity.
- **Minimization:** Disclosure of identity claims must be minimized.
- **Protection:** The rights of users must be protected.
- **Provability:** Claims must be independently verifiable.

Additional principles concerning SSI infrastructure include:

- **Recovery:** Mechanisms must exist to recover and reassert identity after the loss of credentials.
- **Low cost:** Owning an identity should be free or have negligible cost.
- **Sustainability:** Identity infrastructure and services should be environmentally, economically, technically, and socially sustainable.

## Applications of SSI

SSI can support many sectors, including:

- Cardless and decentralized payments in financial and banking services
- Education and certification
- Healthcare and decentralized accountability
- Government frameworks and platforms
- Identity management
- Other applications that require controlled, verifiable data sharing

![Research focus on applied SSI](image-1.png)

*Figure: Research focus on applied SSI*

## SSI Architecture

An SSI solution can include the following building blocks and components:

- Verifiable credential or claim (VC)
- Decentralized identifier (DID)
- Decentralized verifiable data registry (DVDR)
- Privacy-promoting credential and claim checks
- Personal data stores (PDS)
- DID communication (DIDComm)
- Governance frameworks
- Decentralized ledger technologies (DLT), including blockchain

## Conclusion
We have identified what is SSI and the main components needed to build an SSI solution. The next step is to write a technical design document that compares existing architectures and determines which one to use for our prototype.

## Bibliography

1. Tan, Kheng Leong; Chi, Chi-Hung; and Lam, Kwok-Yan. “Survey on Digital Sovereignty and Identity: From Digitization to Digitalization.” *ACM Computing Surveys*, vol. 56, no. 3, article 61, October 2023.
