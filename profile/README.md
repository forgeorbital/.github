# Forge Orbital

**Independent AI decision accountability for high-consequence decisions.**

Forge checks what an AI agent or automated workflow is about to do, before it happens, against your organization's own rules. Every decision produces a signed record that anyone can verify without trusting Forge.

## How it works

- **Beside your systems, not inside them.** Forge sits one step before the action. Your agent or workflow asks through the SDK or API, and Forge answers allow, hold for a person, or block.
- **Deterministic.** Forge is solely deterministic code; there is no AI or LLM inside it.
- **Shadow first.** A pilot starts in shadow mode: Forge records what it would have decided and changes nothing. You turn on enforcement when the results justify it.
- **Signed records.** Each decision record is signed and can be checked offline against keys you pin in advance.

## For technical and security teams

- **Runs in your environment.** Forge runs on your own infrastructure or cloud account. It is delivered as image files, so your hosts need no internet access, and nothing updates itself. Security fixes ship as Forge releases that you apply through your own change process.
- **Your keys and your data.** Records stay in your database, under your keys. Forge sends nothing back to Forge Orbital.
- **Fails closed.** If Forge cannot give a valid answer, the action waits or is refused; it never goes ahead unchecked.
- **Security testing.** In December 2026 we completed an internal security code review and an internal penetration test, mapped to the OWASP API Security Top 10 and OWASP ASVS Level 2. A summary is available under NDA, and your security team is welcome to test Forge during a pilot.

Product source, integrations and technical diligence materials are private and shared through a controlled review process.

The Forge solution was assessed as Awardable on the U.S. Department of Defense CDAO Tradewinds Solutions Marketplace.

[Website](https://forgeorbital.com)
