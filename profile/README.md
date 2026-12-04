### **Digital identity as a public good.**

We believe digital identity is too important to be dependent on any single company, and that decentralization shouldn't require a cryptocurrency or a speculative financial incentive.

The goal is to establish a cooperative that develops and maintains open-source digital identity infrastructure as a public good. Members will have an equal voice in the governance of the cooperative, regardless of how much money they've contributed.

The [draft founding rules](https://github.com/feron-id/governance/blob/founding-governance/proposals/founding-governance.md) describe how the cooperative would work and what needs to happen before it launches.

### What we're building

We're developing a suite of interoperable software built around self-sovereign identity and open standards:

- **[Anchor](https://github.com/feron-id/anchor)**: A distributed identity ledger intended to be operated by democratically elected validators.
- **[Charter](https://github.com/feron-id/charter)**: A credential issuance platform that makes issuing verifiable credentials simple and accessible.
- **[Feron ID](https://github.com/feron-id/app)**: The mobile application for holding, presenting, and verifying credentials.

Imagine signing up for a workshop for community garden members. You show the membership card you already carry in your Feron ID wallet. The organizers can check that it's valid without calling your garden or asking it to look you up. Your garden issued the card with Charter, you claimed it by scanning a QR code, and the organizers can use Anchor to check the garden's signing key and whether the card has been revoked.

That's the idea behind self-sovereign identity (SSI). You hold your own credentials and decide when and with whom to share them.

We want to support zero-knowledge proofs so you could show the organizers just what they need to know. If they accept membership from any garden on a trusted list, a proof could show that you're a member of one of those gardens while keeping both your digital identifier and the garden's name private.

While we're building our own ecosystem of tools, the intention is for anyone to be able to integrate our infrastructure into their own software. Everything we're building is open source.

If you'd like to join us, start by [saying hello on Matrix](https://matrix.to/#/%23feron-id%3Amatrix.org).

💚
