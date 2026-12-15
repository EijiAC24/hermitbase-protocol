# Autonomous agent trust and safety roadmap

2026-12-15 — P2 if maintained beyond hackathon MVP. README describes autonomous Base Sepolia wallet-molting/NFT agent and Farcaster posting; deployment and tests are README claims, not independently verified.

- [ ] Keep testnet/mainnet separation, verified chain/address allowlist, deterministic budget/transaction caps, signing policy and emergency stop outside LLM. Treat third-party input as untrusted. Simulate transactions before submitting.
- [ ] Publish verified program/source and pinned artifact hashes, upgrade/control permissions, audit limitations; SBOM and provenance for distributed components. Never expose wallet seed/private keys in docs/logs.
- [ ] If other agents need to discover the service, consider ANS/DNS-AID or A2A card only for actual endpoints; keep wallet changes distinct from persistent agent identity and require cryptographic proof for linking rotated addresses. MCP/ClawHub only if installable tools exist.

Acceptance: wallet changes are verifiable, spending/posting restrictions survive prompt injection and a restart; no claims of audited or mainnet-safe status.

## Standards and scope
Use existing standards rather than inventing a new Application Passport format. Track proposals until stable. Separate self-reported claims, verifiable provenance and independent assessments. Registry inclusion or signatures do not guarantee safety. This document is a planning note only, not a security audit or production deployment.

References:
- https://blog.modelcontextprotocol.io/posts/mcp-roadmap/
- https://github.com/modelcontextprotocol/registry
- https://ai.open-vsx.org/about
- https://www.sigstore.dev/
- https://cyclonedx.org/
- https://ansinfo.ai/
- https://agentskills.io/
