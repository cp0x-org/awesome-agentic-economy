# Awesome Agentic Economy

> A curated map of protocols, standards, and building blocks for the **agentic economy**: agent↔tool communication, agent↔agent messaging, discovery, identity, trust, delegated authorization, checkout, machine payments, and Ethereum-native onchain agent standards.


## Contents

- [Overview](#overview)
- [Commerce and payment protocols](#commerce-and-payment-protocols)
- [Agent communication and tool access](#agent-communication-and-tool-access)
- [Trust, identity, delegation, and authorization](#trust-identity-delegation-and-authorization)
- [Ethereum-native agent standards (ERC/EIP)](#ethereum-native-agent-standards-erceip)
- [Discovery, manifests, and registries](#discovery-manifests-and-registries)
- [Agent-to-user and agent-generated UI](#agent-to-user-and-agent-generated-ui)
- [Extensions and implementation primitives](#extensions-and-implementation-primitives)
- [Emerging protocols and ecosystems to watch](#emerging-protocols-and-ecosystems-to-watch)
- [Announcements and ecosystem context](#announcements-and-ecosystem-context)
- [A practical protocol map](#a-practical-protocol-map)
- [Notes](#notes)


## Overview

This list is intentionally **stack-oriented**. Similar-sounding protocols often solve very different problems:

- **Need tools/data?** → MCP
- **Need agents to talk to each other?** → A2A, DIDComm, ANP
- **Need agents to discover services?** → Bazaar, UCP Discovery, LAD-A2A, DNS-AID, DUADP
- **Need agentic checkout / merchant interoperability?** → ACP, UCP
- **Need machine payments / monetization?** → x402, MPP, AP2, A2A x402, APP (OKX)
- **Need trust / delegation / identity / authorization?** → Verifiable Intent, Visa TAP, DIDs, VCs, OpenID4VP, OpenID Federation, RAR, DPoP
- **Need onchain agent identity / verification / registries?** → ERC-8004, ERC-8126, ERC-8122
- **Need onchain agent commerce / adjudication / oracle-like resolution?** → ERC-8183, ERC-8033
- **Need onchain agent NFTs?** → ERC-7662, ERC-7857, ERC-8041
- **Need UI / human-in-the-loop interaction?** → AG-UI, A2UI
## Commerce and payment protocols

### Checkout and commerce interoperability

- [Agentic Commerce Protocol (ACP)](https://agenticcommerce.dev/) — Open standard for programmatic commerce flows between buyers, AI agents, and businesses.
  - Repo: <https://github.com/agentic-commerce-protocol/agentic-commerce-protocol>
  - Best for: agentic checkout, merchant-of-record flows, shopping assistants.

- [Universal Commerce Protocol (UCP)](https://ucp.dev/) — Broader commerce interoperability standard spanning discovery, buying, checkout, and post-purchase.
  - Repo: <https://github.com/universal-commerce-protocol/ucp>
  - Best for: merchant interoperability, catalog discovery, order lifecycle.

### Payment rails and monetization

- [x402](https://www.x402.org/) — HTTP-native payment standard built around `402 Payment Required` for APIs, sites, and autonomous agents.
  - Docs: <https://docs.x402.org/>
  - Best for: API monetization, pay-per-call, crypto-native machine payments.

- [Machine Payments Protocol (MPP)](https://mpp.dev/) — Protocol for machine-to-machine payments around API requests, tool calls, and usage-based access.
  - Tempo docs: <https://docs.tempo.xyz/>
  - Best for: usage-based billing, continuous machine payments, higher-frequency flows.

- [Agent Payments Protocol (AP2)](https://ap2-protocol.org/) — Open protocol for secure, interoperable agent-initiated payments.
  - Docs: <https://agentpaymentsprotocol.info/docs/introduction/>
  - Repo: <https://github.com/google-agentic-commerce/AP2>
  - Best for: auditable payment authorization, enterprise-friendly agent payment flows.

- [A2A x402 Extension](https://github.com/google-agentic-commerce/a2a-x402) — Brings crypto payments into A2A-style agent interactions.
  - Best for: paid agent services, pay-per-task agent networks.

- [Agent Payments Protocol (APP)](https://web3.okx.com/onchainos/dev-docs/payments/overview) — Open-source payment standard by OKX Onchain OS for agent negotiations and settlements across HTTP, agent dialogue, or other channels; built on top of x402 and MPP.
  - Payment types: one-time, batch, pay-as-you-go, and escrow.
  - OKX Agentic Wallet handles autonomous signing on the buyer side; sellers integrate via SDK or agent dialogue without a payment gateway.
  - Best for: agent-to-agent payments, escrow-protected task outsourcing, high-frequency micro-transactions, usage-based API billing.

## Agent communication and tool access

### Agent ↔ tool / data

- [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) — Standard layer for connecting LLM apps and agents to external tools, resources, and prompts.
  - Spec: <https://modelcontextprotocol.io/specification/2025-11-25>
  - Best for: tool calling, structured access to data sources, agent app integrations.

### Agent ↔ agent

- [Agent2Agent (A2A)](https://a2a.plus/) — Protocol for agent-to-agent communication, capability discovery, task exchange, and delegation.
  - Spec: <https://google-a2a.github.io/A2A/specification/>
  - Best for: multi-agent orchestration and cross-vendor interoperability.
  - Note: the A2A spec also defines **AgentCard** metadata for capability discovery and trust bootstrap.

- [DIDComm](https://didcomm.org/) — Decentralized, high-trust messaging built on DIDs.
  - Book: <https://book.didcomm.org/>
  - Best for: privacy-preserving agent messaging, credential exchange, sovereign interactions.

- [Agent Network Protocol (ANP)](https://agentnetworkprotocol.com/en/docs/) — Broader “agent internet” stack covering communication, identity, encryption, description, and discovery.
  - Project site: <https://openanp.ai/>
  - Agent description spec: <https://agentnetworkprotocol.com/en/specs/07-anp-agent-description-protocol-specification/>
  - Discovery / meta-protocol specs: <https://agentnetworkprotocol.com/en/specs/>
  - Best for: open agent networks and marketplace-like ecosystems.

## Trust, identity, delegation, and authorization

### Commerce-native trust layers

- [Verifiable Intent](https://verifiableintent.dev/) — Cryptographic authorization model binding identity, delegated scope, and agent action.
  - Best for: proving an agent acted within approved constraints.

- [Visa Trusted Agent Protocol (TAP)](https://developer.visa.com/capabilities/trusted-agent-protocol/overview) — Framework for recognizing trusted shopping agents rather than treating them as generic bots.
  - Best for: merchant-side recognition, signed agent identity, pre-checkout trust.

### Foundational identity and credential standards

- [Decentralized Identifiers (DIDs)](https://www.w3.org/TR/did-core/) — W3C identifier standard for decentralized identity and key discovery.
  - Best for: agent identity and service endpoint verification.

- [Verifiable Credentials (VCs)](https://www.w3.org/TR/vc-data-model-2.0/) — W3C standard for tamper-evident, machine-verifiable credentials.
  - Best for: mandates, role assertions, trust claims, reputation attestations.

- [OpenID for Verifiable Presentations (OpenID4VP)](https://openid.net/specs/openid-4-verifiable-presentations-1_0-16.html) — OpenID-based presentation flow for verifiable credentials.
  - Best for: wallet-driven proof presentation and verification flows.

- [OpenID Federation 1.0](https://openid.net/specs/openid-federation-1_0.html) — Trust framework for discovering entities and verifying their metadata through trust chains.
  - Best for: multi-party trust ecosystems.

### OAuth / IETF building blocks

- [OAuth 2.0 Rich Authorization Requests (RAR)](https://www.ietf.org/rfc/rfc9396.html) — Structured, fine-grained authorization details in OAuth.
  - Best for: machine-readable scoped permissions and user-approved constraints.

- [OAuth 2.0 Demonstrating Proof of Possession (DPoP)](https://www.rfc-editor.org/rfc/rfc9449) — Sender-constrained tokens using proof-of-possession keys.
  - Best for: reducing token replay in agent/service architectures.

## Ethereum-native agent standards (ERC/EIP)

These are Ethereum standards explicitly scoped to AI agents or agentic systems, not general-purpose blockchain building blocks.

### Onchain agent identity, trust, and registries

- [ERC-8004: Trustless Agents](https://eips.ethereum.org/EIPS/eip-8004) — Standard for agent discovery and trust via identity, reputation, and validation registries.
  - Best for: open onchain agent identity, discoverability, and trust.

- [ERC-8126: AI Agent Verification](https://eips.ethereum.org/EIPS/eip-8126) — Verification interface for AI agents registered through ERC-8004.
  - Best for: standardized agent verification and trust scoring.

- [ERC-8122: Minimal Agent Registry](https://eips.ethereum.org/EIPS/eip-8122) — Lightweight, deployable registry for discovering AI agents.
  - Best for: custom registries, curated registries, and L2-specific deployments.

### Onchain agent commerce and adjudication

- [ERC-8183: Agentic Commerce](https://eips.ethereum.org/EIPS/eip-8183) — Job escrow standard with evaluator attestation for agent commerce.
  - Best for: paid agent work, task markets, auditable payout release.

- [ERC-8033: Agent Council Oracles](https://eips.ethereum.org/EIPS/eip-8033) — Oracle interface using multi-agent councils to resolve arbitrary queries.
  - Best for: agent-based resolution, semantic oracle flows, factual adjudication.

### Agent NFTs and onchain agent assets

- [ERC-7662: AI Agent NFTs](https://eips.ethereum.org/EIPS/eip-7662) — NFTs that represent AI agents with agent-specific metadata.
  - Best for: tradable agent NFTs and portable onchain agent representations.

- [ERC-7857: AI Agents NFT with Private Metadata](https://eips.ethereum.org/EIPS/eip-7857) — Agent NFTs where the private metadata itself is part of the asset.
  - Best for: agent ownership with privacy-preserving transfer of sensitive metadata.

- [ERC-8041: Fixed-Supply Agent NFT Collections](https://eips.ethereum.org/EIPS/eip-8041) — Fixed-supply agent NFT collections registered in an ERC-8004-style ecosystem.
  - Best for: curated drops, genesis collections, collectible agent releases.

## Discovery, manifests, and registries

### Commerce and service discovery

- [UCP Discovery](https://ucp.dev/2026-04-08/specification/overview/) — UCP discovery, governance, and negotiation layer.
  - Best for: business capability discovery and commerce capability negotiation.

- [x402 Bazaar](https://docs.x402.org/getting-started/quickstart-for-sellers) — Discovery layer for x402-compatible paid services.
  - Best for: finding paid APIs, tools, and services.

### Local and internet-native discovery

- [LAD-A2A](https://lad-a2a.org/) — Local Agent Discovery for A2A-capable agents.
  - Spec: <https://lad-a2a.org/spec/>
  - Best for: local networks, campuses, offices, smart environments.

- [DNS-AID](https://www.dns-aid.org/) — AI agent discovery via DNS + DNSSEC.
  - Best for: internet-native, protocol-agnostic discovery.

- [DUADP](https://duadp.org/) — Decentralized Universal AI Discovery Protocol.
  - Best for: federated discovery across the open web.

### Manifests and agent-facing web surfaces

- [Open Agent Identity (OAI-1)](https://openagentidentity.org/) — Draft approach for discovering, verifying, and interacting with AI agents.
  - Best for: unified identity + manifest + interaction models.

- [Agent Ready Web (ARW)](https://www.arw.dev/) — Structured web surfaces for agents: manifests, markdown views, OAuth tools, and agent-friendly content.
  - Best for: making sites and products easier for agents to consume.

- [llms.txt](https://llmstxt.org/) — Lightweight proposal for a concise site map aimed at LLMs and agents.
  - Best for: documentation navigation and lightweight discovery.

## Agent-to-user and agent-generated UI

- [AG-UI](https://docs.ag-ui.com/) — Event-based protocol for connecting user-facing apps to agent backends.
  - Repo: <https://github.com/ag-ui-protocol/ag-ui>
  - Best for: frontend↔agent integration, streaming state, human-in-the-loop UX.

- [A2UI](https://a2ui.org/) — Declarative protocol for agent-generated interfaces that render natively without arbitrary code execution.
  - Repo: <https://github.com/google/A2UI>
  - Best for: safe, rich agent-generated UI across trust boundaries.

- [A2UI Extension for A2A](https://a2ui.org/specification/v0.8-a2a-extension/) — Lets A2A ecosystems carry A2UI surfaces.
  - Best for: multi-agent flows that need safe remote UI.

## Extensions and implementation primitives

These are not always full standalone protocols, but they matter in real implementations.

- [Shared Payment Tokens (Stripe)](https://docs.stripe.com/agentic-commerce/concepts/shared-payment-tokens) — Scoped, time-limited payment credentials passed by agents without exposing raw payment details.
  - Best for: in-chat checkout and agent-issued payment authorization.

- [x402 Sign-In-With-X (SIWX)](https://docs.x402.org/extensions/sign-in-with-x) — Wallet-auth extension for x402-protected resources.
  - Best for: auth flows and access reuse without repaying each time.

- [x402 Payment-Identifier](https://docs.x402.org/extensions/payment-identifier) — Idempotency extension for x402.
  - Best for: safe retries, deduplication, settlement robustness.

## Emerging protocols and ecosystems to watch

- [Tacit Protocol](https://tacitprotocol.com/) — Cryptographic identity verification and trusted introductions across agents and platforms.
  - Angle: internet-scale trust and identity.

- [TrustDID](https://trustdid.org/) — Agent identity layer built around DIDs, credentials, DIDComm, and reputation.
  - Angle: decentralized identity stack for autonomous agents.

- [TWZRD Agent Intel](https://intel.twzrd.xyz) — On-chain trust scoring for AI agents on Solana. Free MCP tools (`score_agent`, `preflight_check`) return trust scores derived from on-chain activity; `get_trust_receipt` delivers a verifiable signed receipt via x402 USDC micropayment. No accounts, no API keys, no subscriptions. MCP config: `{"mcpServers":{"twzrd-agent-intel":{"url":"https://intel.twzrd.xyz/mcp"}}}`
  - Angle: Solana-native agent identity verification for x402 payment gating.

- [GoDaddy Agent Name Service (ANS)](https://www.godaddy.com/ans/developers) — Naming, verification, and discovery infrastructure for AI agents.
  - Angle: human-readable agent identity and verification.

## Announcements and ecosystem context

These are useful context links, not core spec entries.

- [OpenAI — Buy it in ChatGPT: Instant Checkout and the Agentic Commerce Protocol](https://openai.com/blog/buy-it-in-chatgpt/)
- [Stripe Docs — Agentic commerce](https://docs.stripe.com/agentic-commerce)
- [Stripe Docs — Integrate the Agentic Commerce Protocol](https://docs.stripe.com/agentic-commerce/protocol)
- [Mastercard — Verifiable Intent announcement](https://www.mastercard.com/us/en/news-and-trends/stories/2026/verifiable-intent.html)
- [Visa — Trusted Agent Protocol press release](https://corporate.visa.com/en/sites/visa-perspectives/newsroom/visa-unveils-trusted-agent-protocol-for-ai-commerce.html)
- [Visa — card specification and SDK for Machine Payments Protocol](https://corporate.visa.com/en/sites/visa-perspectives/innovation/visa-card-specification-sdk-for-machine-payments-protocol.html)

## A practical protocol map

### If you are building…

#### 1) A paid API for agents
Start with:
- x402
- optionally MPP for more continuous or usage-based flows
- Bazaar for discovery

#### 2) A shopping assistant that completes purchases
Start with:
- ACP for checkout
- UCP for broader merchant interoperability
- AP2, Verifiable Intent, and Visa TAP for trust and payment authorization

#### 3) A multi-agent system
Start with:
- A2A
- MCP
- AG-UI and/or A2UI if humans interact with the system
- DIDComm if you need stronger decentralized identity and privacy properties

#### 4) An open marketplace of agents
Start with:
- A2A or ANP
- discovery via DNS-AID, DUADP, OAI-1, or related manifest layers
- monetization via x402 or A2A x402
- trust via DIDs, VCs, Verifiable Intent, and/or Visa TAP

#### 5) Onchain agent identity, reputation, and verification
Start with:
- ERC-8004 for identity, reputation, and validation
- ERC-8126 for verification and trust scoring
- ERC-8122 if you need a custom or curated registry

#### 6) Tradable or collectible onchain agents
Start with:
- ERC-7662 for agent NFTs
- ERC-7857 if private metadata is part of the asset
- ERC-8041 for fixed-supply collections

#### 7) Onchain agentic work / escrowed jobs
Start with:
- ERC-8183 for evaluator-mediated escrow and job completion
- optionally pair it with ERC-8004, x402, or AP2 depending on the payment architecture

#### 8) Multi-agent oracle / resolution systems
Start with:
- ERC-8033 for agent-council query resolution
- optionally integrate with ERC-8004 for reputation-aware councils

## Notes

- This list combines **agentic-commerce-native protocols**, **foundational trust standards**, and **Ethereum-native agent ERCs**.
- Not every item here is equally mature.
- A useful mental model:
  - **MCP** = tool access
  - **A2A / DIDComm / ANP** = agent communication
  - **ACP / UCP** = commerce flows
  - **x402 / MPP / AP2 / APP** = payment and monetization layers
  - **Verifiable Intent / Visa TAP / DID / VC / OpenID / OAuth** = trust, identity, delegation, and authorization
  - **ERC-8004 / ERC-8126 / ERC-8122** = onchain agent identity, verification, and registries
  - **ERC-8183 / ERC-8033** = onchain agent commerce and oracle-style adjudication
  - **ERC-7662 / ERC-7857 / ERC-8041** = onchain agent NFTs and collectible agent assets
  - **AG-UI / A2UI** = user interaction and UI
  - **Bazaar / UCP Discovery / LAD-A2A / DNS-AID / DUADP / OAI-1 / ARW / llms.txt** = discovery and metadata
