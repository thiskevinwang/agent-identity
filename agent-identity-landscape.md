# Agent Identity Software Landscape

Last researched: 2026-05-15

This is a working landscape of software, protocols, and adjacent infrastructure that touch "agent identity": how a non-human actor is named, authenticated, authorized, delegated, observed, revoked, or held accountable. It includes mature workload identity systems because they solve much of the substrate problem, even when they do not understand AI-agent semantics.

## Tag Taxonomy

Use these tags as composable facets rather than one exclusive category per project.

### Domain

- `ai-agent-identity` - purpose-built for AI agents as identity-bearing actors.
- `agent-authorization` - focuses on consent, policy, approvals, delegated permissions, or least privilege.
- `agent-interop` - identity hooks inside agent communication protocols such as MCP or A2A.
- `web-bot-identity` - crawler, fetcher, browser agent, or automated HTTP client identity.
- `workload-identity` - identity for software workloads, services, jobs, scripts, containers, or machines.
- `service-mesh-identity` - mTLS and service identity inside a mesh.
- `cloud-federation` - cloud IAM federation, managed identity, or external workload trust.
- `ci-cd-identity` - build/deploy pipeline identity and secretless cloud access.
- `decentralized-identity` - DID, verifiable credentials, chain registries, wallet/key ownership.
- `secrets-broker` - token vaulting, dynamic credentials, or JIT secret issuance.
- `policy-engine` - authorization decision engines and policy enforcement.
- `identity-governance` - inventory, lifecycle, review, risk posture, and audit.

### Subject Being Identified

- `agent-template` - the named agent product/app/persona/configuration.
- `agent-instance` - a running agent process.
- `agent-run` - a single task execution or session.
- `tool-client` - the client calling tools or MCP servers.
- `tool-server` - the MCP/A2A/API endpoint being called.
- `crawler` - automated web fetcher.
- `workload` - service, container, pod, job, daemon, VM process.
- `service-account` - account identity assigned to a workload.
- `human-principal` - user, employee, customer, or responsible owner.
- `organization` - tenant, publisher, vendor, or trust domain owner.
- `artifact` - signed software artifact, image, package, model, or config.

### Credential / Proof

- `oauth-token`
- `oidc-token`
- `jwt`
- `id-jag`
- `jwt-svid`
- `x509-svid`
- `x509-cert`
- `mtls`
- `http-message-signature`
- `jwks`
- `did`
- `verifiable-credential`
- `paseto`
- `api-key`
- `short-lived-credential`
- `proof-of-possession`
- `managed-identity`

### Trust Establishment

- `attestation`
- `workload-attestation`
- `node-attestation`
- `federation`
- `dynamic-client-registration`
- `protected-resource-metadata`
- `resource-indicators`
- `well-known-discovery`
- `agent-card`
- `signature-agent`
- `challenge-response`
- `key-rotation`
- `revocation`
- `delegation-chain`
- `human-consent`
- `human-in-loop`
- `publisher-verification`
- `reputation`

### Authorization Model

- `delegated-user`
- `client-credentials`
- `scopes`
- `capabilities`
- `rbac`
- `abac`
- `policy-as-code`
- `least-privilege`
- `step-up-auth`
- `approval-gate`
- `token-vault`
- `credential-broker`
- `access-review`
- `risk-based-access`

### Lifecycle / Operations

- `ephemeral`
- `long-running`
- `per-run-identity`
- `inventory`
- `audit-log`
- `observability`
- `provenance`
- `forensics`
- `session-recording`
- `drift-detection`
- `rate-limit`
- `metering`
- `billing`
- `cross-tenant`

### Maturity / Source Posture

- `established`
- `cncf`
- `standard`
- `ietf-draft`
- `research`
- `experimental`
- `preview`
- `vendor-product`
- `open-source`
- `early-oss`
- `hackathon`
- `needs-diligence`

## Landscape Observations

1. The mature center of gravity is still workload identity: SPIFFE/SPIRE, service meshes, cloud workload federation, and CI/CD OIDC already handle short-lived credentials, attestation, rotation, and federation for non-human software.
2. AI-agent identity is emerging as a higher semantic layer: user delegation, per-agent or per-run accountability, approvals, token vaulting, and tool-call audit trails.
3. MCP and A2A now have identity and authorization hooks, but they are mostly transport/discovery mechanisms. They do not, by themselves, solve ownership, delegated authority, agent state integrity, or cross-agent accountability.
4. Cross App Access / ID-JAG is a concrete enterprise pattern for delegated app-to-app and agent-to-app access: the IdP vouches for the user to a downstream authorization server, with audience/resource narrowing at each hop. It is strongest for centrally governed delegated-user access, not complete per-agent-run identity.
5. Web bot identity is converging around HTTP Message Signatures and well-known key discovery, with Google testing Web Bot Auth for some AI agents. It is still explicitly experimental.
6. A robust agent identity stack likely needs a chain: `human/tenant -> agent template -> agent instance/run -> tool call/delegation -> resource`, with proof-of-possession credentials, audience-bound tokens, revocation, audit, and policy enforcement at each hop.

## Direct AI-Agent Identity / Authorization

| Project | What it is | Agent-identity relevance | Maturity notes | Tags | Source |
| --- | --- | --- | --- | --- | --- |
| Clerk AgentPass | Open protocol for AI agents to authenticate to third-party services on behalf of users without exposing long-lived credentials to the agent. | Directly targets delegated agent auth and long-lived credential avoidance. | Early open protocol; MIT repo with examples, packages, spec, and site. | `ai-agent-identity`, `agent-authorization`, `delegated-user`, `short-lived-credential`, `open-source`, `early-oss`, `needs-diligence` | [GitHub](https://github.com/clerk/agentpass) |
| Auth0 for AI Agents | Auth0 product area for user auth in agents, token vaulting, async authorization, FGA-backed RAG authorization, and dedicated agent identities. | Bridges customer identity, delegated API access, and agent-safe consent/authorization flows. | Vendor product; useful to track because Auth0/Okta can influence enterprise patterns. | `ai-agent-identity`, `agent-authorization`, `delegated-user`, `token-vault`, `human-in-loop`, `policy-engine`, `vendor-product` | [Auth0 AI docs](https://auth0.com/ai/docs), [Auth0 AI page](https://auth0.com/ai/) |
| Okta for AI Agents / Cross App Access | Okta/Identity Security Fabric capabilities for discovering, managing, governing, and securing AI agents and agent-driven app access. | Positions agents as governed identities alongside apps, service principals, API keys, and OAuth tokens. | Vendor product/early access signals; strongest for enterprise identity governance and lifecycle. | `ai-agent-identity`, `identity-governance`, `access-review`, `risk-based-access`, `delegated-user`, `vendor-product` | [Okta support](https://support.okta.com/help/s/product-hub/okta-for-AI-agents?language=en_US), [Okta release](https://investor.okta.com/news-and-events/news-releases/news-details/2025/New-Okta-Innovations-Secure-the-AI-Driven-Enterprise-and-Combat-Fraud-with-an-Identity-Security-Fabric/default.aspx) |
| XAA.dev / Cross App Access Playground | Okta-presented sandbox and docs for Cross App Access (XAA), implementing OAuth Identity Assertion JWT Authorization Grant (ID-JAG) with a live IdP, authorization server, REST resource server, MCP server, demo app, inspector, and bring-your-own requesting/resource app flows. | Practical test harness for agent-to-app and app-to-app delegated authorization: a requesting app or AI agent signs in a user, gets an ID-JAG from the IdP, exchanges it for a scoped access token, and calls a protected REST API or MCP server. | Public beta/developer playground rather than a standalone product; useful for interoperability testing and understanding the ID-JAG flow before implementing against production IdPs/resource apps. | `ai-agent-identity`, `agent-authorization`, `agent-interop`, `delegated-user`, `oauth-token`, `oidc-token`, `id-jag`, `jwt`, `mcp`, `protected-resource-metadata`, `scopes`, `preview`, `vendor-product` | [XAA.dev](https://xaa.dev/), [docs](https://xaa.dev/docs/), [Okta blog](https://developer.okta.com/blog/2026/01/20/xaa-dev-playground) |
| 1Password Unified Access | Security platform for humans, AI agents, machines, credentials, and secrets, with JIT/least-privilege credential access and audit claims. | Treats local AI agents and automation as credential-using actors that need control, governance, and traceability. | Vendor product launched in 2026; strong adjacent category for secrets and credential control. | `ai-agent-identity`, `secrets-broker`, `credential-broker`, `least-privilege`, `audit-log`, `vendor-product` | [Product page](https://1password.com/product/unified-access), [press release](https://1password.com/press/2026/mar/1password-unified-access) |
| WorkOS AuthKit for MCP | OAuth 2.1 authorization server support for MCP apps, including PKCE, scopes, and tool permissions. | Focused on securing MCP servers so agents can access apps through standard OAuth flows. | Vendor product; strong practical MCP integration. | `agent-interop`, `mcp`, `oauth-token`, `scopes`, `dynamic-client-registration`, `vendor-product` | [WorkOS MCP](https://workos.com/mcp) |
| Casdoor AI-native IAM | Open-source IAM/SSO platform advertising OAuth 2.1 for AI agents and a native MCP server. | Interesting bridge between traditional IAM and agent/MCP control-plane operations. | Established open-source IAM project with agent-era positioning; verify exact MCP/OAuth feature maturity per release. | `ai-agent-identity`, `mcp`, `oauth-token`, `oidc-token`, `open-source`, `identity-governance` | [Casdoor](https://casdoor.org/) |
| AuthSec | Open-source identity layer for autonomous AI agents and MCP servers; advertises OAuth/SAML IdP integration plus SPIFFE/mTLS workload identity. | Attempts to combine user delegation, MCP auth, machine identity, and policy enforcement. | Early/open-source positioning; needs code, license, and adoption diligence. | `ai-agent-identity`, `mcp`, `workload-identity`, `spiffe`, `mtls`, `policy-engine`, `early-oss`, `needs-diligence` | [AuthSec](https://authsec.ai/) |
| OpenLeash | Open-source authorization layer where owners/orgs set policies, agents request authorization before risky actions, and counterparties can verify authorization. | Directly targets agent authority and verifiable consent/approval rather than only authentication. | Early OSS; worth studying for `approval-gate` and policy semantics. | `agent-authorization`, `human-in-loop`, `approval-gate`, `paseto`, `policy-engine`, `open-source`, `early-oss` | [OpenLeash](https://openleash.ai/) |
| OpenCloak | Open-source OAuth vault for AI agents; agents prove identity, policy is checked, and scoped tokens are returned. | Token vaulting and scoped credential issuance for agents. | Early OSS; needs implementation review. | `ai-agent-identity`, `secrets-broker`, `token-vault`, `oauth-token`, `scopes`, `early-oss`, `needs-diligence` | [OpenCloak](https://opencloak.org/) |
| AIB - Agent Identity Bridge | Open-source protocol claiming a portable "Agent Passport" across MCP, A2A, ANP, and AG-UI. | Explicitly targets cross-protocol agent identity portability. | Very early; claims should be verified against repo, spec, and interoperability tests. | `ai-agent-identity`, `agent-interop`, `mcp`, `a2a`, `well-known-discovery`, `early-oss`, `needs-diligence` | [AIB](https://aib-tech.fr/) |
| OpenA2A | Open-source identity, observability, policy, scanning, and credential-protection layer for AI-agent ecosystems. | Adjacent security layer around A2A/MCP-style agent deployments. | Early; useful to compare against agent inventory, scanning, and credential exposure use cases. | `ai-agent-identity`, `agent-interop`, `observability`, `policy-engine`, `credential-broker`, `early-oss`, `needs-diligence` | [OpenA2A](https://opena2a.org/) |
| Grantex | OAuth 2.0 for AI agents; references an IETF Internet-Draft for agent grants. | Tries to formalize agent-specific OAuth grant mechanics and IdP synchronization. | Early/vendor; validate draft status and interoperability. | `ai-agent-identity`, `oauth-token`, `delegated-user`, `client-credentials`, `ietf-draft`, `needs-diligence` | [Grantex](https://grantex.dev/) |
| MLAuth | "OAuth, but for agents"; agents own private keys and authenticate to compatible APIs. | A direct agent-as-keyholder model, closer to decentralized/challenge-response identity than classic OAuth IdP. | Early; useful as a contrasting model against IdP-centered approaches. | `ai-agent-identity`, `challenge-response`, `proof-of-possession`, `decentralized-identity`, `early-oss`, `needs-diligence` | [MLAuth](https://mlauth.ai/) |
| AgentID / Open Agent ID | On-chain or DID-style identity registries for AI agents, often with cryptographic request signatures and reputation/credit claims. | Explores public agent naming, discovery, and verifiable agent-to-agent trust. | Early/decentralized; high diligence needed around Sybil resistance, key custody, governance, and adoption. | `ai-agent-identity`, `decentralized-identity`, `did`, `challenge-response`, `reputation`, `needs-diligence` | [AgentID](https://agentid.md/), [Open Agent ID](https://openagentid.org/) |

## Agent Protocols, Specs, And Research

| Project / Spec | What it is | Agent-identity relevance | Maturity notes | Tags | Source |
| --- | --- | --- | --- | --- | --- |
| Model Context Protocol authorization | MCP authorization profile for HTTP transports using OAuth 2.1, protected resource metadata, resource indicators, token audience validation, and bearer tokens. | Baseline for authenticating/authorizing agents and clients calling MCP servers. | Official MCP spec; authorization is optional but increasingly central for production MCP. | `agent-interop`, `mcp`, `oauth-token`, `protected-resource-metadata`, `resource-indicators`, `dynamic-client-registration`, `standard` | [MCP authorization](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization) |
| OAuth Identity Assertion JWT Authorization Grant (ID-JAG) / Cross App Access | IETF OAuth WG draft for using an identity assertion to obtain an access token for a third-party API through an IdP already trusted by the downstream authorization server, combining OAuth Token Exchange and the JWT Bearer grant. | Formalizes the XAA delegation credential: the IdP issues a signed JWT grant with claims such as issuer, subject, audience, resource, client ID, scope, issue time, expiry, and JWT ID, enabling a requesting app or AI agent to get resource-scoped access without another user consent prompt. | Active Internet-Draft, not an RFC; xaa.dev demonstrates the flow, including AI-agent external-tool access and OAuth protected resource metadata discovery. Sender-constrained tokens and richer actor delegation are covered as considerations rather than a complete deployed agent-run model. | `agent-authorization`, `delegated-user`, `oauth-token`, `oidc-token`, `id-jag`, `jwt`, `resource-indicators`, `protected-resource-metadata`, `scopes`, `ietf-draft` | [IETF draft](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-identity-assertion-authz-grant), [XAA.dev](https://xaa.dev/) |
| Agent2Agent Protocol (A2A) | Open protocol for communication between independent agents; uses Agent Cards for identity, capabilities, skills, endpoints, and auth requirements. | Standardizes discovery of agent identity/capabilities and authentication requirements, but leaves policy details to implementations. | Active open protocol; useful substrate, not a complete identity governance system. | `agent-interop`, `a2a`, `agent-card`, `well-known-discovery`, `capabilities`, `oauth-token`, `standard` | [A2A specification](https://a2a-protocol.org/dev/specification/), [GitHub spec](https://github.com/a2aproject/A2A/blob/main/docs/specification.md) |
| AIP - Agent Identity Protocol | Research proposal for verifiable delegation across MCP and A2A using invocation-bound capability tokens. | Directly addresses agent identity, attenuated authorization, provenance binding, and delegation chains. | Research/preprint; important conceptually even if not production software. | `ai-agent-identity`, `agent-authorization`, `delegation-chain`, `capabilities`, `proof-of-possession`, `research` | [arXiv](https://arxiv.org/abs/2603.24775) |
| OIDC-A - OpenID Connect for Agents | Research proposal extending OIDC for LLM-based agent identity and authorization. | Attempts to fit agent attestation, delegation chains, and fine-grained authorization into existing OIDC/OAuth ecosystems. | Research/preprint. | `ai-agent-identity`, `oidc-token`, `delegated-user`, `attestation`, `research` | [arXiv](https://arxiv.org/abs/2509.25974) |
| Agentic JWT | Research proposal for JWT-based secure delegation by carrying agent identity, delegation assertions, and proof-of-possession keys. | Useful design reference for per-agent proof chains and replay resistance. | Research/preprint. | `ai-agent-identity`, `jwt`, `delegation-chain`, `proof-of-possession`, `research` | [arXiv](https://arxiv.org/abs/2509.13597) |
| NIST NCCoE concept work on software and AI-agent identity | Public-sector concept work around software and AI-agent identity and authorization. | Important signal for enterprise/government framing and terminology. | Concept paper, not software. | `identity-governance`, `ai-agent-identity`, `workload-identity`, `standardization`, `research` | [NIST NCCoE concept paper](https://www.nccoe.nist.gov/sites/default/files/2026-02/accelerating-the-adoption-of-software-and-ai-agent-identity-and-authorization-concept-paper.pdf) |

## Web Bot / Crawler / Browser-Agent Identity

| Project / Spec | What it is | Agent-identity relevance | Maturity notes | Tags | Source |
| --- | --- | --- | --- | --- | --- |
| IETF Web Bot Auth / HTTP Message Signatures for automated traffic | Internet-Draft architecture for automated HTTP clients to cryptographically sign outbound requests; uses HTTP Message Signatures and key discovery. | Web-facing identity for crawlers, fetchers, and AI agents where user-agent strings and IP verification are insufficient. | Active draft; not final standard. | `web-bot-identity`, `http-message-signature`, `signature-agent`, `jwks`, `well-known-discovery`, `ietf-draft`, `experimental` | [latest draft](https://thibmeu.github.io/http-message-signatures-directory/draft-meunier-web-bot-auth-architecture.html), [datatracker](https://datatracker.ietf.org/doc/html/draft-meunier-web-bot-auth-architecture) |
| Google Web Bot Auth | Google documentation for experimental use of Web Bot Auth with some Google-hosted AI agents, including `Signature-Agent` verification guidance. | Direct example of a major agent provider cryptographically signing some automated requests. | Experimental; Google says not all user agents or requests are signed and fallback verification is still required. | `web-bot-identity`, `crawler`, `http-message-signature`, `signature-agent`, `well-known-discovery`, `experimental` | [Google guide](https://developers.google.com/crawling/docs/crawlers-fetchers/web-bot-auth) |
| Google crawler verification | Traditional Google crawler verification via IP ranges, reverse DNS, and user-agent strings. | Legacy/baseline identity model that Web Bot Auth is trying to improve or supplement. | Established but operationally brittle compared with cryptographic request signing. | `web-bot-identity`, `crawler`, `ip-allowlist`, `dns-verification`, `established` | [Google common crawlers](https://developers.google.com/crawling/docs/crawlers-fetchers/google-common-crawlers) |
| OpenBotAuth | Open-source implementation/product around Web Bot Auth, RFC 9421 HTTP Message Signatures, policy, analytics, and pay-per-crawl ideas. | Origin-side verification and traffic policy for AI crawler identity. | Early; validate implementation quality and draft compatibility. | `web-bot-identity`, `http-message-signature`, `policy-engine`, `metering`, `open-source`, `needs-diligence` | [OpenBotAuth](https://openbotauth.com/) |

## Workload / Machine Identity Foundations

| Project | What it is | Agent-identity relevance | Maturity notes | Tags | Source |
| --- | --- | --- | --- | --- | --- |
| SPIFFE | CNCF framework and standards for identifying software systems with SPIFFE IDs, SVIDs, trust domains, and a Workload API. | Strong substrate for agent instances as workloads: cryptographic identity, attestation, rotation, federation. | Mature, CNCF graduated. | `workload-identity`, `spiffe`, `x509-svid`, `jwt-svid`, `attestation`, `federation`, `cncf`, `established` | [GitHub](https://github.com/spiffe/spiffe), [overview](https://spiffe.io/docs/latest/spiffe-about/overview/) |
| SPIRE | Reference implementation of SPIFFE; performs node/workload attestation, issues SVIDs, rotates certs/keys, and registers workload identities. | Most relevant open implementation for issuing identities to running agent workloads. | Mature CNCF ecosystem project. | `workload-identity`, `spiffe`, `x509-svid`, `jwt-svid`, `workload-attestation`, `node-attestation`, `key-rotation`, `open-source`, `established` | [GitHub](https://github.com/spiffe/spire) |
| Teleport Machine & Workload Identity | Replaces static secrets with short-lived certificates for non-human identities across infrastructure and CI/CD integrations. | Useful for agent runtimes that need machine/workload certs, audit, and secretless access. | Vendor/open-source ecosystem; strong adjacent category. | `workload-identity`, `secrets-broker`, `short-lived-credential`, `x509-cert`, `audit-log`, `vendor-product` | [Teleport docs](https://goteleport.com/docs/machine-workload-identity/) |
| Cofide | Workload identity platform using SPIFFE, WIMSE, OAuth, and OIDC for cloud-native workloads and AI agents. | Explicitly connects workload identity and AI agents. | Vendor/startup; track for SPIFFE operationalization. | `workload-identity`, `ai-agent-identity`, `spiffe`, `oauth-token`, `oidc-token`, `vendor-product` | [Cofide](https://www.cofide.io/) |
| Defakto | Non-human identity platform that says it is built on SPIFFE and extends to AI agents/LLMs. | Governance/lifecycle framing for NHIs and agents, built on workload identity ideas. | Vendor; needs product diligence. | `workload-identity`, `identity-governance`, `ai-agent-identity`, `spiffe`, `vendor-product` | [Defakto](https://www.defakto.security/product/) |
| Microsoft Entra Workload ID | Microsoft identity offering for apps, service principals, managed identities, workload federation, conditional access, and risk protection. | Enterprise NHI governance and federation model that AI agents will likely plug into. | Established vendor IAM. | `workload-identity`, `cloud-federation`, `managed-identity`, `risk-based-access`, `access-review`, `vendor-product` | [Microsoft Learn](https://learn.microsoft.com/en-us/entra/workload-id/), [overview](https://learn.microsoft.com/en-my/entra/workload-id/workload-identities-overview) |
| Google Cloud Workload Identity Federation | Federated access for workloads running outside Google Cloud using OIDC, SAML, X.509, GitHub/GitLab, AWS, Azure, Kubernetes, etc. | Secretless cloud access pattern for agent runtimes and CI/CD agents. | Established cloud IAM. | `workload-identity`, `cloud-federation`, `oidc-token`, `x509-cert`, `short-lived-credential`, `vendor-product` | [Google Cloud docs](https://cloud.google.com/iam/docs/workload-identity-federation) |
| AWS IAM Roles Anywhere | Lets workloads outside AWS use X.509 certificates to obtain temporary AWS credentials for IAM roles. | Certificate-backed external workload identity that can be used by non-AWS agent runtimes. | Established AWS IAM feature. | `workload-identity`, `cloud-federation`, `x509-cert`, `short-lived-credential`, `vendor-product` | [AWS docs](https://docs.aws.amazon.com/en_us/rolesanywhere/latest/userguide/introduction.html) |
| GitHub Actions OIDC | GitHub Actions workflows can exchange OIDC tokens for cloud access without long-lived secrets. | Canonical CI/CD agent identity pattern: the workflow/job is the actor, not a stored cloud key. | Established. | `ci-cd-identity`, `cloud-federation`, `oidc-token`, `short-lived-credential`, `established` | [GitHub Docs](https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-cloud-providers), [OIDC overview](https://docs.github.com/en/actions/concepts/security/openid-connect) |

## Service Mesh / Runtime mTLS Identity

| Project | What it is | Agent-identity relevance | Maturity notes | Tags | Source |
| --- | --- | --- | --- | --- | --- |
| Istio | Service mesh that provisions X.509 workload identities, automates rotation, uses mTLS, and applies authn/authz policies. | Mature pattern for runtime identity and policy around agent services or tool servers. | Established CNCF project; uses service identity and secure naming. | `service-mesh-identity`, `workload-identity`, `mtls`, `x509-cert`, `key-rotation`, `policy-engine`, `established` | [Istio security](https://istio.io/latest/docs/concepts/security/) |
| Linkerd | Service mesh with automatic mTLS; certificates are bound to Kubernetes ServiceAccount identity and rotated automatically. | Lightweight runtime identity and encryption for Kubernetes-hosted agents/tools. | Established service mesh. | `service-mesh-identity`, `workload-identity`, `mtls`, `service-account`, `key-rotation`, `established` | [Linkerd mTLS](https://linkerd.io/2/features/automatic-mtls/) |
| Consul service mesh | HashiCorp Consul service mesh secures service-to-service communication using TLS certificates for identity. | Service identity and mTLS for agent backends across heterogeneous environments. | Established HashiCorp ecosystem. | `service-mesh-identity`, `workload-identity`, `mtls`, `x509-cert`, `vendor-product` | [Consul docs](https://developer.hashicorp.com/consul/docs/architecture/data-plane/connect) |
| Cilium mutual authentication | Cilium mutual auth uses SPIFFE/SPIRE for identity management and SVIDs in its current mutual-auth support. | Shows SPIFFE-based identity integration in a modern networking/security layer. | Beta in cited docs; strong adjacent ecosystem. | `service-mesh-identity`, `workload-identity`, `spiffe`, `x509-svid`, `mtls`, `beta` | [Cilium docs](https://docs.cilium.io/en/stable/network/servicemesh/mutual-authentication/mutual-authentication.html) |

## Authorization Engines And Policy Infrastructure

These do not create agent identity by themselves, but they are likely companions to an agent identity layer.

| Project | What it is | Agent-identity relevance | Tags | Source |
| --- | --- | --- | --- | --- |
| Open Policy Agent (OPA) | General-purpose policy engine for policy-as-code. | Useful for evaluating whether an authenticated agent/tool call should be allowed. | `policy-engine`, `policy-as-code`, `abac`, `rbac`, `agent-authorization`, `open-source` | [OPA](https://www.openpolicyagent.org/) |
| OpenFGA | Zanzibar-inspired relationship-based authorization system. | Useful for user/tenant/resource permissions that agents must respect when acting on behalf of users. | `policy-engine`, `delegated-user`, `rbac`, `abac`, `agent-authorization`, `open-source` | [OpenFGA](https://openfga.dev/) |
| SpiceDB / AuthZed | Zanzibar-style permissions database and authorization system. | Similar to OpenFGA; useful for fine-grained resource authorization behind agent tools. | `policy-engine`, `delegated-user`, `rbac`, `abac`, `agent-authorization`, `open-source` | [SpiceDB](https://authzed.com/spicedb) |
| Cedar / Amazon Verified Permissions | Policy language and managed authorization service. | Useful for explicit agent/action/resource policy decisions and explainable access checks. | `policy-engine`, `policy-as-code`, `abac`, `agent-authorization`, `vendor-product` | [Cedar](https://www.cedarpolicy.com/), [Amazon Verified Permissions](https://aws.amazon.com/verified-permissions/) |

## Research Questions To Resolve Next

1. Which projects bind identity to an `agent-run`, not just an app/client/workload?
2. Which systems can express `agent acting on behalf of user X for task Y until condition Z` without handing the agent a reusable bearer token?
3. Which systems use proof-of-possession or signed tool calls instead of bearer-only credentials?
4. Which approaches support audience binding and prevent token passthrough/confused-deputy failures?
5. Which approaches support cross-protocol delegation across MCP, A2A, normal APIs, and web browsing?
6. Which projects expose revocation and audit at the granularity security teams need: template, instance, run, tool call, credential, and downstream resource?
7. Which ones have real interoperability tests rather than only marketing claims?
8. For XAA/ID-JAG specifically, how do production implementations represent requesting agent identity, tenant trust mappings, revocation, sender-constrained tokens, and per-run attribution beyond the delegated user and client app?

## Suggested Higher-Level Buckets

- **Identity substrate:** SPIFFE/SPIRE, cloud WIF, service mesh mTLS, workload certs.
- **Agent-facing authorization:** XAA/ID-JAG, AgentPass, Auth0, WorkOS, OpenLeash, OpenCloak, Grantex.
- **Governance and credential control:** Okta, 1Password, Teleport, Cofide, Defakto.
- **Protocol hooks:** MCP authorization, A2A Agent Cards, Cross App Access, OAuth protected resource metadata, Web Bot Auth.
- **Public-web trust:** Google Web Bot Auth, IETF WBA, OpenBotAuth.
- **Decentralized / registry experiments:** AgentID, Open Agent ID, MLAuth, DID/VC-based research.
- **Policy companion layer:** OPA, OpenFGA, SpiceDB/AuthZed, Cedar/AVP.
