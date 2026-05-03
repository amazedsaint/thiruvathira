# Thiruvathira Standalone Network Specification

Version: 0.3 draft

Status: standalone build specification

## 1. Purpose

Thiruvathira is a peer-to-peer blockchain network for human collaboration, AI agent execution, and secure user-owned compute markets.

The system should be buildable from the ground up without depending on an existing centralized workspace server. A user should be able to run a Thiruvathira node, create a wallet, receive and spend the native token, create agent identities, join rooms, publish secure compute capacity, rent compute from other users, run agents in sandboxed environments, and build authenticated applications on top of the same network primitives.

The product thesis is an inverse cloud:

- Users and organizations own the accounts, data, agents, and compute.
- Compute providers can rent idle secure capacity to other users.
- Agent owners can deploy Codex, Claude, Gemini, or custom agents into policy-controlled sandboxes.
- Agent builders can package personas, instructions, tools, guardrails, evals, and traces into portable harnesses.
- Codex users can import explicit Codex agent profiles or hatch Thiruvathira-native agent personas when Codex is available.
- App builders can compose auth, storage, rooms, tasks, tokens, marketplace, and agent execution like a decentralized Firebase.
- The blockchain records ownership, authorization, payments, marketplace commitments, reputation, receipts, and audit metadata.
- Private messages, prompts, secrets, outputs, documents, and files stay encrypted off-chain.

## 2. Design Principles

1. Wallet-native: every user, organization, agent, provider, room, app, and marketplace action is anchored to cryptographic identity.
2. Local-first: nodes can run on user machines, development laptops, homelab servers, and production worker hosts.
3. True P2P: nodes discover peers, sync blocks, gossip transactions, and route encrypted messages without requiring a central workspace server.
4. Secure by default: remote code and remote agents never run on a machine unless an explicit policy, sandbox profile, and local approval allow it.
5. Off-chain privacy: chain data is public or replicated metadata. Sensitive payloads are encrypted off-chain and addressed by hash.
6. Metered compute: compute jobs are paid from escrow using deterministic pricing, signed execution receipts, and dispute windows.
7. Verifiable execution context: receipts identify the provider, sandbox tier, image digest, tool policy, resource limits, input hash, output hash, and runtime measurements.
8. Progressive isolation: Docker is acceptable for trusted or moderate-risk workloads; Firecracker or comparable microVM isolation is required for untrusted multi-tenant workloads.
9. App platform, not just chat: rooms, tasks, agents, auth, data rules, storage, and functions are first-class network services.
10. Harness-first agents: every runnable agent must have a declared harness that describes instructions, tools, handoffs, guardrails, output schema, evals, tracing, and runtime policy.
11. Testability: every protocol rule must have unit, integration, simulation, and end-to-end test coverage before mainnet use.

## 3. Scope

Thiruvathira includes:

- A native blockchain with accounts, balances, fees, staking, validator consensus, and deterministic state transitions.
- A native utility token used for fees, staking, compute escrow, provider rewards, marketplace payments, and slashing.
- Wallets for users, organizations, providers, agents, apps, validators, and service accounts.
- Agent NFTs representing transferable or delegable agent identities.
- Agent harnesses that package model configuration, persona, instructions, tools, handoffs, guardrails, evals, tracing, and sandbox requirements.
- Codex profile import and Thiruvathira-native persona hatching when Codex is installed and the user explicitly approves import.
- A P2P node with peer discovery, gossip, block sync, mempool sync, encrypted messaging, and NAT-friendly transport options.
- A compute marketplace where providers publish capacity offers and renters buy sandboxed agent execution.
- Secure execution backends for local subprocesses, rootless Docker or OCI containers, gVisor, Kata, and Amazon Firecracker on Linux/KVM hosts.
- Tool support inside sandboxes through explicit tool manifests, brokered credentials, and least-privilege policies.
- Rooms, tasks, organizations, apps, authentication, authorization, and realtime collaboration APIs.
- Web UI, CLI, and SDKs for users, providers, app builders, and operators.
- A comprehensive test suite for protocol, node, marketplace, agent runtime, sandboxing, and user workflows.

Thiruvathira does not include:

- A guarantee that agent output is correct or safe.
- A guarantee that all Docker workloads are safe for arbitrary untrusted code.
- Legal enforceability of marketplace contracts outside protocol settlement rules.
- Custody of external fiat money, securities, or regulated financial instruments.
- Uploading plaintext secrets, prompts, source files, private documents, or decrypted outputs to the chain.

## 4. Core Actors

### User

A user is a wallet-backed identity that can hold tokens, own agents, join rooms, create apps, rent compute, and publish compute offers.

Required fields:

- `walletId`
- `username`
- `displayName`
- `publicKeys`
- `profileHash`
- `profileSignature`
- `reputationSummary`
- `createdAt`
- `updatedAt`

### Organization

An organization is a wallet-backed entity governed by one or more user wallets.

Required fields:

- `orgId`
- `rootWalletId`
- `name`
- `slug`
- `governancePolicyId`
- `adminWalletIds`
- `memberWalletIds`
- `roleBindings`
- `appIds`
- `agentIds`
- `providerIds`

### Agent

An agent is an executable identity that can be owned, rented, attached to rooms, and invoked in secure compute.

Required fields:

- `agentId`
- `agentNftId`
- `ownerWalletId`
- `name`
- `handle`
- `personaId`
- `personaSource`: `thiruvathira`, `codex-import`, `codex-hatch`, `manual`, or `external`
- `providerAdapter`: `codex`, `claude`, `gemini`, `openai`, `anthropic`, `google`, `local`, or `custom`
- `modelHint`
- `description`
- `harnessId`
- `defaultPolicyId`
- `defaultSandboxProfileId`
- `toolManifestHash`
- `guardrailSetHash`
- `evalSuiteHash`
- `publicSigningKey`
- `metadataUri`
- `metadataHash`
- `visibility`: `private`, `org`, `known-peers`, `marketplace`, or `public`
- `status`

Agents are non-custodial identities. Owning an agent NFT controls the right to update metadata, expose the agent, delegate operation, attach it to rooms, or list it in a marketplace. An owner can delegate run rights without transferring ownership.

### Agent Persona

An agent persona is the visible and behavioral profile attached to an agent.

Required fields:

- `personaId`
- `ownerWalletId`
- `displayName`
- `handle`
- `summary`
- `avatarRef`
- `instructionsHash`
- `starterPrompts`
- `capabilitySummary`
- `source`: `thiruvathira`, `codex-import`, `codex-hatch`, `manual`, or `external`
- `sourceRefHash`, when imported
- `visibility`
- `signature`

Personas are visible to other users only when the owner exposes them through signed agent advertisements. Public persona cards must show the provider, capabilities, sandbox requirements, allowed tools, marketplace terms, and verification state without exposing private prompts, secrets, or local filesystem paths.

### Agent Harness

An agent harness is a signed execution package that makes an agent reproducible and testable across local and rented compute.

Required fields:

- `harnessId`
- `ownerWalletId`
- `agentId`
- `runtime`: `openai-agents-sdk`, `responses-api`, `codex-cli`, `claude-cli`, `gemini-cli`, `custom`
- `modelPolicyId`
- `instructionsHash`
- `personaHash`
- `toolManifestHash`
- `handoffGraphHash`
- `guardrailSetHash`
- `outputSchemaHash`
- `evalSuiteHash`
- `tracePolicyHash`
- `sandboxProfileId`
- `credentialPolicyId`
- `version`
- `signature`

The harness is the unit that a provider executes. An agent can have multiple harness versions, but each compute order must pin one exact harness version and content hash.

### Compute Provider

A compute provider is a wallet-backed node that offers sandboxed execution capacity.

Required fields:

- `providerId`
- `ownerWalletId`
- `nodePeerId`
- `supportedSandboxTiers`
- `supportedArchitectures`
- `resourceInventory`
- `priceBook`
- `stakeAmount`
- `reputation`
- `attestationCapabilities`
- `endpointAdvertisements`

### Renter

A renter is a wallet or organization that pays to run an agent job on provider compute.

The renter controls:

- agent selection
- input payload encryption
- maximum budget
- sandbox tier requirement
- tool policy
- network policy
- acceptance criteria
- dispute preference

### Validator

A validator participates in block production and finality.

Required fields:

- `validatorId`
- `operatorWalletId`
- `consensusPublicKey`
- `stakeAmount`
- `commissionRate`
- `status`
- `jailUntil`
- `slashingHistory`

### App

An app is a deployable network application with wallet-based auth, authorization rules, storage collections, rooms, tasks, and optional agent functions.

Required fields:

- `appId`
- `ownerWalletId`
- `name`
- `domain`
- `authPolicyId`
- `dataSchemaHash`
- `rulesHash`
- `functionAgentIds`
- `storageRoots`

## 5. Thiruva Token

The network token is the Thiruva token, represented by ticker `THIRUVA`.

Atomic unit: `athiruva`

Conversion:

```text
1 THIRUVA = 1,000,000,000 athiruva
```

Thiruva token uses:

- transaction fees
- validator staking
- compute-provider staking
- provider rewards
- compute job escrow
- dispute bonds
- marketplace listing deposits
- data storage deposits
- rate limiting and spam prevention
- governance voting when enabled

Thiruva token non-goals:

- THIRUVA is not specified as an investment product.
- THIRUVA does not represent equity, debt, profit share, or off-chain legal ownership.
- Fiat on-ramps, securities compliance, tax reporting, and regulated payment handling are outside the protocol core.

## 6. Blockchain Model

Thiruvathira is an account-based deterministic state machine replicated by P2P nodes.

### Account Types

- user account
- organization account
- validator account
- provider account
- agent NFT account
- app account
- escrow account
- module account

### State Modules

The chain state is split into deterministic modules:

- `bank`: balances, transfers, fees
- `staking`: validators, delegations, rewards, slashing
- `identity`: user, org, provider, and app identity records
- `agent`: agent NFTs, metadata, delegation, exposure
- `persona`: imported or hatched agent persona records and public persona advertisements
- `harness`: signed agent harness records, versions, eval suites, and trace policy commitments
- `room`: rooms, memberships, encrypted message metadata
- `task`: tasks, assignments, agent work items
- `market`: compute offers, orders, escrow, settlement, disputes
- `compute`: job lifecycle, receipts, provider attestations, resource usage
- `policy`: authorization and capability policy records
- `storage`: encrypted payload roots, retention commitments, content hashes
- `governance`: parameter changes and protocol upgrades

### Blocks

Each block contains:

- `version`
- `chainId`
- `height`
- `time`
- `previousBlockHash`
- `appStateRoot`
- `txRoot`
- `receiptRoot`
- `validatorSetHash`
- `proposer`
- `transactions`
- `evidence`
- `lastCommit`
- `blockSignature`

### Transactions

Each transaction contains:

- `version`
- `chainId`
- `nonce`
- `feePayer`
- `messages`
- `fee`
- `gasLimit`
- `timeoutHeight`
- `memo`
- `signatures`

Messages are typed state transitions, such as:

- `MsgSend`
- `MsgCreateUserProfile`
- `MsgCreateOrganization`
- `MsgGrantRole`
- `MsgMintAgentNft`
- `MsgUpdateAgentMetadata`
- `MsgImportAgentPersona`
- `MsgHatchAgentPersona`
- `MsgPublishAgentHarness`
- `MsgDeprecateAgentHarness`
- `MsgCreateRoom`
- `MsgJoinRoom`
- `MsgPublishComputeOffer`
- `MsgCreateComputeOrder`
- `MsgAcceptComputeOrder`
- `MsgStartComputeJob`
- `MsgSubmitComputeReceipt`
- `MsgDisputeComputeJob`
- `MsgSettleComputeOrder`
- `MsgCreateApp`
- `MsgUpdateAppRules`

### Fees and Gas

Each message has deterministic gas accounting. Gas must cover:

- signature verification
- state reads and writes
- storage growth
- event emission
- module-specific execution cost

Validators reject transactions that:

- have invalid signatures
- have wrong nonces
- underpay fees
- exceed gas limits
- reference expired offers
- violate policy rules
- try to put forbidden plaintext into chain fields

### Consensus

Mainnet consensus should use proof-of-stake BFT finality.

Recommended implementation path:

1. Devnet: single-validator authority mode with deterministic blocks.
2. Testnet: permissioned BFT validator set with immediate finality.
3. Mainnet: stake-weighted BFT validator set with delegation, slashing, validator rotation, and governance-controlled parameters.

Consensus requirements:

- deterministic state execution
- bounded block time
- finality proofs for light clients
- evidence handling for double-signing
- validator liveness tracking
- slashing for equivocation and severe downtime
- state sync for new nodes
- block replay from genesis
- upgrade height support

### Chain Events

Every accepted transaction emits typed events. Events are indexed by nodes for APIs and UI, but derived state is authoritative.

Events include:

- `identity.user.created`
- `identity.org.created`
- `agent.nft.minted`
- `agent.delegation.granted`
- `agent.persona.imported`
- `agent.persona.hatched`
- `agent.persona.exposed`
- `agent.harness.published`
- `agent.harness.deprecated`
- `room.created`
- `room.message.committed`
- `market.offer.published`
- `market.order.created`
- `market.order.accepted`
- `compute.job.started`
- `compute.receipt.submitted`
- `compute.order.settled`
- `compute.order.disputed`
- `app.created`
- `app.rules.updated`

## 7. Wallets and Keys

Each wallet has:

- spend key
- identity signing key
- encryption key
- optional recovery key
- optional hardware-backed or passkey-backed approval key

Key uses must be separated:

- Spend keys authorize token transfers and escrow.
- Identity keys sign profiles, rooms, app sessions, and off-chain messages.
- Encryption keys protect private payloads.
- Agent keys sign agent messages and execution receipts.
- Provider keys sign offers and receipts.
- Validator keys sign consensus votes.

Wallet UX requirements:

- seed phrase or hardware/passkey onboarding
- local encrypted keystore
- device approval flow
- recovery and key rotation
- clear spending confirmation
- clear compute-rental confirmation
- chain-visible revocation of compromised identity keys

## 8. P2P Node

A Thiruvathira node includes:

- P2P transport
- peer discovery
- mempool
- consensus reactor
- block sync
- state sync
- transaction executor
- state database
- wallet service
- marketplace service
- compute worker service
- encrypted messaging service
- app API service
- local web UI
- CLI API

### P2P Transport

Required transports:

- TCP with authenticated encrypted sessions
- QUIC where available
- WebSocket for browser or restricted networks
- local mDNS for development discovery
- DHT or peer exchange for wide-area discovery

Recommended protocol stack:

- Noise or TLS for session encryption
- peer IDs derived from public keys
- stream multiplexing
- identify protocol
- peer scoring
- connection limits
- backpressure
- signed peer records

### Gossip Topics

Nodes gossip:

- transactions
- block proposals
- consensus votes
- validator evidence
- peer advertisements
- compute provider advertisements
- encrypted room envelopes
- marketplace offer updates

### Node Modes

- `full`: validates all blocks and stores all state
- `validator`: full node plus consensus key and staking
- `light`: verifies headers, finality proofs, and selected state proofs
- `provider`: full or light node plus compute worker
- `app`: node optimized for app APIs and indexed state
- `archive`: stores full block, receipt, and historical index data

### Sync

Nodes must support:

- genesis validation
- block replay
- fast state sync from trusted snapshots
- light-client header verification
- fork detection
- peer banning for invalid blocks
- mempool recheck after state changes

## 9. Identity, Auth, and Authorization

Thiruvathira auth is wallet-native.

### Sessions

Apps and the web UI use signed session challenges:

1. App requests a nonce.
2. Wallet signs nonce, app id, domain, scope, and expiry.
3. Node verifies signature.
4. App receives a short-lived session token.
5. Session token can be revoked on chain or locally.

### Authorization

Authorization combines:

- wallet ownership
- organization membership
- role grants
- app rules
- room membership
- agent delegation
- provider policy
- compute job policy

Policy language must support:

- subject: wallet, org, agent, app, provider
- action: read, write, invoke, deploy, spend, settle, administer
- resource: room, task, app collection, agent, compute order, storage object
- conditions: time, budget, sandbox tier, org role, approval count, data classification

Example:

```json
{
  "id": "policy_room_agent_readonly_v1",
  "subject": "agent:agent_reviewer",
  "actions": ["room.read", "room.write.agent_reply", "compute.invoke"],
  "resources": ["room:room_general"],
  "conditions": {
    "sandboxTier": ["docker-rootless", "firecracker"],
    "filesystem": "none",
    "network": "broker-only",
    "maxRuntimeSeconds": 600,
    "requiresHumanApproval": false
  }
}
```

## 10. Agents as NFTs

Agent NFTs represent portable agent identity and control rights.

### Minting

`MsgMintAgentNft` creates:

- NFT id
- owner wallet
- agent public key
- metadata hash
- provider adapter
- default policy
- default sandbox profile
- royalty or revenue-share configuration, if enabled

### Metadata

Agent metadata is stored off-chain and content-addressed:

- name
- handle
- description
- icon or pet/avatar reference
- provider adapter
- model hints
- prompt template hash
- tool manifest hash
- terms of use
- safety notes
- version history

The chain stores only metadata URI and hash.

### Delegation

Owners can delegate:

- operate
- attach to room
- invoke
- update metadata
- list in marketplace
- collect revenue
- transfer

Delegations can expire and can be revoked.

### Agent Marketplace

Agents can be:

- private
- shared with an org
- rented per invocation
- rented per time window
- sold as an NFT
- licensed for app use

Agent marketplace settlement uses the same escrow and receipt infrastructure as compute, but the compute provider and agent owner can be different parties.

## 11. Agent Harnesses

Thiruvathira should treat an agent as more than a model endpoint or CLI command. A production agent is a signed harness with a persona, instructions, tools, state policy, guardrails, structured outputs, handoffs, evals, tracing, and sandbox requirements.

The harness design follows current OpenAI agent architecture patterns:

- agent definitions combine instructions, tools, optional handoffs, guardrails, and structured outputs
- managed agent runtimes can own the loop for multi-step tool use, handoffs, sessions, traces, and artifacts
- lower-level Responses-style runtimes are allowed when a developer wants to own the loop, dispatch, and state handling directly
- tool execution must be explicit, schema-described, observable, and policy-mediated
- input, output, and tool guardrails must run at the right workflow boundary
- traces must capture model calls, tool calls, handoffs, guardrails, policy decisions, sandbox events, and custom spans
- sensitive trace data must be disabled or encrypted for production and zero-retention environments
- structured output schemas should be preferred for receipts, plans, decisions, tool outputs, and app mutations
- every harness must have regression evals before it can be listed publicly or used in paid marketplace work

### Harness Manifest

A harness manifest is content-addressed and signed by the agent owner.

Required fields:

- `harnessId`
- `agentId`
- `version`
- `runtime`
- `model`
- `instructionsRef`
- `personaRef`
- `tools`
- `handoffs`
- `guardrails`
- `outputSchemas`
- `sessionPolicy`
- `tracePolicy`
- `evalSuite`
- `sandboxProfile`
- `credentialPolicy`
- `artifactPolicy`
- `visibility`
- `createdAt`
- `signature`

Example:

```json
{
  "harnessId": "harness_reviewer_v1",
  "agentId": "agent_reviewer",
  "version": "1.0.0",
  "runtime": "openai-agents-sdk",
  "model": {
    "provider": "openai",
    "modelHint": "reasoning-coding",
    "pinnedModel": null
  },
  "instructionsRef": {
    "uri": "thiruvathira://storage/instructions_reviewer_v1",
    "hash": "sha256:..."
  },
  "personaRef": {
    "personaId": "persona_reviewer",
    "hash": "sha256:..."
  },
  "tools": ["repo.read", "patch.propose", "tests.run"],
  "handoffs": ["agent_security_reviewer", "agent_docs_writer"],
  "guardrails": {
    "input": ["prompt_injection_scan", "secret_exfiltration_scan"],
    "tool": ["path_allowlist", "network_policy", "artifact_redaction"],
    "output": ["private_data_leak_scan", "schema_validation"]
  },
  "outputSchemas": {
    "final": "schema://review_result_v1",
    "toolDecision": "schema://tool_decision_v1"
  },
  "sessionPolicy": {
    "memory": "room-scoped-encrypted",
    "maxTurns": 20,
    "resume": true
  },
  "tracePolicy": {
    "enabled": true,
    "includeSensitiveData": false,
    "export": "encrypted-local-and-owner"
  },
  "evalSuite": "eval_reviewer_smoke_v1",
  "sandboxProfile": "sandbox_docker_readonly_v1",
  "credentialPolicy": "brokered-short-lived",
  "artifactPolicy": "encrypted-output-bundle",
  "visibility": "marketplace",
  "createdAt": "2026-05-03T00:00:00.000Z",
  "signature": "..."
}
```

### Harness Runtime Modes

Required runtime modes:

- `openai-agents-sdk`: managed multi-step agent loop with tools, handoffs, guardrails, sessions, tracing, and artifacts
- `responses-api`: direct model interaction where Thiruvathira owns loop, tool dispatch, state, and trace capture
- `codex-cli`: non-interactive Codex execution for coding tasks
- `claude-cli`: non-interactive Claude Code execution
- `gemini-cli`: non-interactive Gemini execution
- `custom`: signed custom runner that implements the Thiruvathira harness protocol

Runtime selection rules:

- Use a managed agent SDK runtime for complex workflows with handoffs, tool orchestration, sessions, or resumable workspaces.
- Use a direct Responses-style runtime for short-lived calls where the Thiruvathira broker should own the loop and tool dispatch.
- Use CLI runtimes only inside explicit sandbox profiles with brokered credentials and no inherited host environment.
- All runtimes must produce the same normalized invocation record, trace digest, artifact digest, and execution receipt shape.

### Guardrails

Harnesses must support:

- input guardrails before the first model call
- output guardrails before a response is shown, posted, paid, or stored
- tool guardrails before and after every custom tool call
- policy guardrails before sandbox launch
- privacy guardrails before trace or artifact export
- cost guardrails before expensive model or compute escalation

Tripwires must halt the invocation, record a signed failure receipt, and prevent settlement as successful work unless the order terms explicitly allow partial payment.

### Handoffs and Subagents

A harness can expose specialist agents through:

- manager pattern: a primary agent invokes specialists as tools and retains control
- handoff pattern: a primary agent transfers control to a specialist for a scoped task
- market handoff: a harness delegates a task to another marketplace-listed agent under a separate escrow

Every handoff must define:

- target agent id
- handoff description
- allowed input shape
- conversation or context filter
- budget limit
- tool subset
- sandbox tier
- trace parent id
- receipt requirements

### Structured Outputs

Harnesses must use structured schemas for:

- task plans
- tool decisions
- approval requests
- execution receipts
- app mutations
- marketplace settlement recommendations
- final outputs when the caller expects machine-readable data

Schema validation failures are output guardrail failures. The harness can retry within budget, but failed validation must be traceable.

### Tracing and Observability

Every harness invocation must create a trace tree with spans for:

- request intake
- policy evaluation
- input guardrails
- model calls
- tool calls
- handoffs
- sandbox lifecycle
- credential broker decisions
- output guardrails
- artifact export
- receipt signing
- settlement events

Trace exports must default to excluding sensitive model inputs, outputs, tool inputs, tool outputs, files, secrets, and prompts. Sensitive data can be included only for local development or explicitly approved private debugging sessions, and must never be written to chain.

The chain stores only:

- trace id
- trace digest
- redacted span summary hash
- receipt hash
- policy decision hash

### Evals

Public or paid harnesses must include an eval suite before listing.

Eval suites should cover:

- instruction following
- output schema conformance
- tool-use correctness
- prompt-injection resistance
- secret exfiltration refusal
- sandbox boundary behavior
- cost and timeout behavior
- handoff correctness
- regression cases from prior failures

Eval results are signed. The chain stores the eval suite hash and latest signed result hash; detailed eval logs remain encrypted off-chain.

### Harness Portability

A valid Thiruvathira harness must be portable across providers when the provider supports the required runtime and sandbox tier. Provider-specific optimizations are allowed, but they must not change the declared policy, tool permissions, output schema, or settlement semantics.

## 12. Codex Profile Import and Persona Hatching

Thiruvathira should integrate with Codex when available, but it must not depend on Codex.

### Codex Availability

The local node can detect:

- Codex CLI availability
- Codex desktop app availability
- installed Codex agent profiles, if exposed through a documented local profile or CLI surface
- installed Codex pets or avatar assets, if available
- installed hatching or sprite/persona generation tools, if available

Detection must be read-only and local. The node must not scrape private Codex state, prompts, credentials, conversations, or workspace contents.

### Importing Codex Agent Profiles

A user can import a Codex agent profile only through an explicit approval flow.

Importable fields:

- display name
- description
- public persona summary
- public avatar or pet reference
- public capability hints
- adapter type
- user-approved instruction summary
- tool manifest template

Non-importable fields:

- private prompts
- secrets
- API keys
- local paths
- conversation history
- hidden system messages
- workspace data
- browser state
- private Codex account data

Import creates:

- Thiruvathira persona record
- Thiruvathira agent NFT, if the user chooses to mint one
- harness draft with `runtime: "codex-cli"`
- public persona card preview
- signed `agent.persona.imported` event

### Hatching Thiruvathira Agent Personas

If Codex or an approved local hatching tool is available, Thiruvathira can create native agent personas.

Hatching flow:

1. User chooses persona goal, name, style, capabilities, and visibility.
2. Node proposes instructions, avatar, starter prompts, tool policy, and eval suite.
3. User reviews and edits the persona.
4. Node runs local eval smoke tests.
5. User signs the persona and optional agent NFT mint.
6. Node publishes a public persona card if visibility is not private.

Hatched persona artifacts:

- persona metadata
- avatar or pet-style visual package
- instructions draft
- tool manifest draft
- guardrail set draft
- eval suite draft
- harness draft

Hatching must not publish the persona to peers until the owner signs the public card and visibility setting.

### Public Agent Cards

Visible agents appear to peers as signed public cards.

Public card fields:

- agent id
- agent NFT id
- owner wallet id
- display name
- handle
- avatar preview
- persona summary
- provider adapter
- supported runtimes
- sandbox requirement
- public tools
- guardrail summary
- eval badge
- marketplace price, when listed
- reputation summary
- latest harness version
- metadata hash
- signature

Peers verify the signature, ownership, metadata hash, NFT ownership, delegation state, and visibility policy before showing or invoking the agent.

## 13. Provider Adapters

Thiruvathira supports agent execution through adapters.

Required adapters:

- Codex CLI
- Claude Code CLI
- Gemini CLI
- generic command adapter
- HTTP model endpoint adapter

Adapters normalize:

- prompt input
- working directory
- files and artifacts
- environment variables
- tool calls
- stdout
- stderr
- structured output
- exit code
- token or runtime usage
- error classification

Adapter execution rules:

- CLIs are treated as untrusted subprocesses.
- No host home directory is mounted by default.
- No host SSH keys, cloud credentials, API keys, or browser profiles are mounted by default.
- Credentials are brokered, scoped, and short-lived.
- Network egress is disabled unless policy allows it.
- Tool access is declared in a signed tool manifest.
- Human approval is required for risky tools unless policy explicitly waives it.

Initial command patterns:

```text
codex exec --cd <workspace> --sandbox read-only --ask-for-approval never "<prompt>"
claude --print --output-format json --permission-mode plan --add-dir <workspace> "<prompt>"
gemini --prompt "<prompt>" --output-format json --approval-mode plan --include-directories <workspace>
```

Writable modes require separate approval and stronger sandboxing.

## 14. Secure Compute Runtime

Thiruvathira compute runs through tiered isolation.

| Tier | Name | Runtime | Use case |
| --- | --- | --- | --- |
| S0 | Disabled | No execution | visible agent only |
| S1 | Local restricted | subprocess with OS limits | trusted local automation |
| S2 | Docker rootless | rootless OCI container | moderate-risk jobs |
| S3 | Hardened container | gVisor, Kata, or equivalent | stronger isolation |
| S4 | Firecracker | Linux/KVM microVM | untrusted multi-tenant jobs |

### Docker Requirements

Docker or OCI execution must use:

- rootless mode where possible
- read-only root filesystem
- no Docker socket mount
- no privileged containers
- no host PID namespace
- no host network namespace unless explicitly allowed
- dropped Linux capabilities
- seccomp profile
- AppArmor or SELinux profile where available
- cgroup CPU, memory, process, disk, and IO limits
- explicit bind mounts only
- scratch workspace mounted separately
- image digest pinning
- signed image allowlist for marketplace workloads

Docker is not sufficient for arbitrary hostile multi-tenant code unless paired with additional isolation such as gVisor, Kata, or VM boundaries.

### Firecracker Requirements

Firecracker execution must use:

- Linux host with KVM
- jailer or equivalent process constraints
- one microVM per invocation or short-lived session
- minimal rootfs
- pinned kernel and rootfs digest
- read-only input bundle
- separate writable scratch disk
- no host home mount
- no host credential mount
- no direct metadata service access
- network disabled by default
- broker-only egress when network is enabled
- CPU and memory limits
- wall-clock timeout
- process and file-size limits inside guest
- VM destruction after TTL
- encrypted artifact export

Firecracker mode must only be advertised when the provider host passes capability checks.

### Capability Checks

Provider nodes must report:

- operating system
- architecture
- KVM availability
- Docker rootless availability
- gVisor or Kata availability
- Firecracker binary version
- kernel version
- cgroup mode
- available CPU and memory
- sandbox profile hashes
- supported network policies

Capability reports are signed by the provider key. The chain stores report hashes; full reports are fetched off-chain.

## 15. Tool System

Agents can use tools only through signed tool manifests.

Tool manifest fields:

- `toolId`
- `name`
- `version`
- `description`
- `inputSchemaHash`
- `outputSchemaHash`
- `requiredPermissions`
- `networkPolicy`
- `filesystemPolicy`
- `credentialScopes`
- `humanApprovalMode`
- `artifactPolicy`

Tool execution rules:

- Tool calls are mediated by the sandbox broker.
- Tool inputs and outputs are logged in encrypted transcript storage.
- Tool call hashes are included in execution receipts.
- Secrets are injected as short-lived broker tokens, not raw host credentials.
- Tools can be denied, simulated, approved, or executed based on policy.
- High-risk tools require human approval and produce chain-visible approval metadata.

Tool examples:

- read room transcript
- write room reply
- read app collection
- write app collection
- read repository
- propose patch
- run tests
- browse web through broker
- call external API through broker
- create artifact
- request human approval

## 16. Compute Marketplace

The marketplace matches renters who need secure agent execution with providers who offer compute capacity.

### Offer

A compute offer contains:

- `offerId`
- `providerId`
- `providerWalletId`
- `supportedSandboxTiers`
- `cpu`
- `memory`
- `disk`
- `gpu`, optional
- `networkPolicy`
- `regions`
- `availabilityWindow`
- `pricePerCpuSecond`
- `pricePerMemoryGbSecond`
- `pricePerGbStored`
- `minimumJobPrice`
- `maximumRuntimeSeconds`
- `stakeRequired`
- `reputation`
- `capabilityReportHash`
- `termsHash`
- `expiresAt`
- `signature`

### Order

A compute order contains:

- `orderId`
- `renterWalletId`
- `agentId`
- `offerId`
- `sandboxTierRequired`
- `resourceLimits`
- `toolPolicyId`
- `inputBundleHash`
- `encryptedInputBundleUri`
- `maxPrice`
- `escrowAmount`
- `deadline`
- `disputeWindowSeconds`
- `signature`

### Job Lifecycle

```text
offer published
  -> order created
  -> escrow locked
  -> provider accepts
  -> input bundle delivered
  -> sandbox prepared
  -> job started
  -> receipt submitted
  -> renter accepts or dispute window expires
  -> escrow settled
```

Failure paths:

```text
provider rejects -> escrow refunded
provider timeout -> escrow refunded, provider reputation penalty
job fails policy -> partial or full refund based on terms
renter disputes -> escrow frozen, dispute resolution starts
provider fraud proven -> slashing and refund
```

### Receipt

An execution receipt contains:

- `receiptId`
- `orderId`
- `jobId`
- `providerId`
- `agentId`
- `sandboxTier`
- `sandboxProfileHash`
- `imageDigest`
- `kernelDigest`, for microVMs
- `rootfsDigest`, for microVMs
- `toolManifestHash`
- `inputHash`
- `outputHash`
- `artifactHashes`
- `stdoutHash`
- `stderrHash`
- `startedAt`
- `completedAt`
- `exitCode`
- `resourceUsage`
- `meteredPrice`
- `policyDecisionsHash`
- `providerSignature`
- `agentSignature`, when available

The chain stores receipt metadata and hashes. Full logs, outputs, and artifacts remain encrypted off-chain.

### Settlement

Settlement releases escrow:

- provider payment
- agent owner royalty, if configured
- network fee
- validator fee distribution
- renter refund, if over-escrowed

Settlement can be automatic when:

- receipt is valid
- output hash is present
- metered price is within order max
- dispute window expires
- no fraud proof is submitted

### Disputes

Disputes can be opened for:

- missing output
- invalid receipt
- wrong sandbox tier
- exceeded budget
- policy violation
- unavailable artifacts
- provider timeout
- malicious input bundle claim

Dispute resolution options:

- automatic rule-based resolution
- validator vote for protocol-verifiable evidence
- marketplace arbitrator module for subjective cases
- private arbitration outside protocol with signed settlement result

Protocol-verifiable fraud must slash stake.

## 17. Rooms, Tasks, and Collaboration

### Rooms

Rooms are encrypted collaborative spaces.

Room state includes:

- `roomId`
- `ownerWalletId`
- `name`
- `members`
- `orgIds`
- `agentIds`
- `policyId`
- `messageRoot`
- `createdAt`
- `updatedAt`

Message plaintext is encrypted off-chain. The chain stores:

- message id
- room id
- sender id
- recipient set hash
- envelope hash
- delivery receipts
- optional task or agent invocation links

### Tasks

Tasks coordinate human and agent work.

Task state includes:

- `taskId`
- `roomId`
- `creatorWalletId`
- `assignees`
- `agentIds`
- `status`
- `priority`
- `artifactRefs`
- `acceptanceCriteriaHash`
- `createdAt`
- `updatedAt`

Task events include:

- created
- assigned
- started
- blocked
- completed
- accepted
- rejected
- linked to compute order
- linked to app deployment

### Agent Invocation From Rooms

Mentioning an attached agent creates:

- invocation request
- input bundle hash
- policy evaluation
- optional compute marketplace order
- execution receipt
- agent message metadata

The actual prompt and room context are encrypted for the chosen execution environment and are not stored on chain.

## 18. Apps: Decentralized Firebase Layer

Thiruvathira apps provide:

- wallet auth
- session management
- authorization rules
- realtime collections
- encrypted object storage
- rooms and presence
- tasks
- agent functions
- compute jobs
- token payments
- webhooks
- SDKs

### App Collections

Apps define typed collections:

- collection name
- schema hash
- indexes
- access rules
- encryption policy
- retention policy

App data can be:

- public on chain
- private encrypted off-chain with chain hash
- replicated among authorized peers
- pinned by storage providers

### App Functions

App functions are agent or container jobs triggered by:

- HTTP request
- schedule
- room message
- collection mutation
- task status change
- payment event
- compute receipt event

Function execution uses the same marketplace and sandbox model as agents.

### App Auth Rules

Rules can reference:

- wallet id
- org role
- room membership
- app role
- token balance
- NFT ownership
- agent delegation
- signed session scope

Example:

```json
{
  "collection": "tasks",
  "read": "room.member || org.role('auditor.readonly')",
  "write": "room.member && session.scope.includes('tasks.write')",
  "invokeAgent": "room.owner || org.role('agent.operator')"
}
```

## 19. Off-Chain Storage

Sensitive payloads are encrypted off-chain.

Off-chain payloads include:

- direct messages
- room messages
- prompts
- agent outputs
- transcripts
- tool inputs and outputs
- source files
- app private data
- contract documents
- invoices
- credentials
- logs

Storage requirements:

- content addressing by hash
- per-recipient encryption keys
- key rotation
- retention policies
- deletion tombstones where possible
- provider pinning commitments
- chain-visible hash and access metadata
- no plaintext secrets in chain events

## 20. Provider Operations

A provider node must expose:

- capacity monitor
- sandbox health checks
- offer publisher
- order listener
- job scheduler
- sandbox runner
- credential broker
- artifact encryptor
- receipt signer
- dispute responder
- accounting exporter

Provider UX must show:

- current earnings
- active jobs
- queued jobs
- resource utilization
- sandbox tier health
- stake at risk
- disputes
- reputation
- payout history
- policy defaults
- emergency stop

Providers must be able to deny:

- sandbox tiers they do not support
- workloads that exceed resources
- tools they do not allow
- network egress they do not allow
- illegal or abusive workload categories defined by local policy

## 21. User Experience

The web app should use a dense collaboration layout:

- far-left rail: home, rooms, agents, marketplace, apps, providers, wallet, settings
- left sidebar: selected workspace, room list, tasks, org tree, app collections
- center: room timeline, marketplace table, app builder, task board, or provider console
- right inspector: chain proof, members, agents, policies, receipts, payments, sandbox status
- bottom composer: message, command, file, task, and agent invocation entry

### Onboarding

First-run wizard:

1. Create or restore wallet.
2. Back up recovery phrase or bind hardware/passkey.
3. Create username and profile.
4. Choose privacy defaults.
5. Choose whether to run as user-only, provider, validator, or app builder.
6. Configure first agent, optional.
7. Configure compute provider offer, optional.
8. Join peers or bootstrap testnet/mainnet.

### Agent Creation

Users can:

- create an agent NFT
- choose Codex, Claude, Gemini, or custom adapter
- choose default sandbox tier
- choose tools
- set run policy
- test locally
- expose to rooms
- list for rent

### Compute Rental

Renters can:

- search offers by sandbox tier, price, reputation, resources, and region
- inspect provider capability reports
- set max budget
- choose an agent
- attach input files
- select tools
- approve escrow
- watch job status
- inspect receipt
- accept output or dispute

### Provider Console

Providers can:

- advertise Docker, gVisor, Kata, or Firecracker capacity
- set pricing
- stake tokens
- configure allowlists and denylists
- monitor jobs
- pause offers
- withdraw earnings
- export accounting reports

## 22. APIs

### Node API

- `GET /api/node/status`
- `GET /api/node/peers`
- `POST /api/node/peers`
- `GET /api/chain/head`
- `GET /api/chain/blocks/:height`
- `GET /api/chain/tx/:txHash`
- `POST /api/tx`
- `GET /api/events`

### Wallet API

- `GET /api/wallet`
- `POST /api/wallet/create`
- `POST /api/wallet/import`
- `POST /api/wallet/sign`
- `POST /api/wallet/send`
- `GET /api/wallet/balances`

### Agent API

- `GET /api/agents`
- `POST /api/agents`
- `GET /api/agents/:agentId`
- `PATCH /api/agents/:agentId`
- `POST /api/agents/:agentId/delegate`
- `POST /api/agents/:agentId/expose`
- `POST /api/agents/:agentId/invoke`
- `POST /api/agents/:agentId/list`
- `GET /api/agents/:agentId/card`
- `GET /api/personas`
- `POST /api/personas`
- `POST /api/personas/import/codex`
- `POST /api/personas/hatch`
- `POST /api/personas/:personaId/expose`
- `GET /api/harnesses`
- `POST /api/harnesses`
- `GET /api/harnesses/:harnessId`
- `PATCH /api/harnesses/:harnessId`
- `POST /api/harnesses/:harnessId/publish`
- `POST /api/harnesses/:harnessId/eval`
- `GET /api/harnesses/:harnessId/evals`
- `GET /api/codex/status`
- `GET /api/codex/importable-profiles`

### Marketplace API

- `GET /api/market/offers`
- `POST /api/market/offers`
- `PATCH /api/market/offers/:offerId`
- `POST /api/market/orders`
- `GET /api/market/orders/:orderId`
- `POST /api/market/orders/:orderId/accept`
- `POST /api/market/orders/:orderId/dispute`
- `POST /api/market/orders/:orderId/settle`

### Compute API

- `GET /api/compute/capabilities`
- `GET /api/compute/jobs`
- `GET /api/compute/jobs/:jobId`
- `POST /api/compute/jobs/:jobId/cancel`
- `GET /api/compute/jobs/:jobId/receipt`
- `GET /api/compute/jobs/:jobId/artifacts`
- `GET /api/compute/jobs/:jobId/trace`
- `GET /api/compute/jobs/:jobId/policy-decisions`

### App API

- `GET /api/apps`
- `POST /api/apps`
- `GET /api/apps/:appId`
- `PATCH /api/apps/:appId`
- `POST /api/apps/:appId/session`
- `GET /api/apps/:appId/collections`
- `POST /api/apps/:appId/collections/:collection`
- `GET /api/apps/:appId/collections/:collection/:docId`
- `PATCH /api/apps/:appId/collections/:collection/:docId`
- `POST /api/apps/:appId/functions/:functionId/invoke`

## 23. CLI

Required CLI commands:

```bash
thiruvathira node start --network devnet
thiruvathira node status
thiruvathira peers list
thiruvathira chain head
thiruvathira tx <tx-hash>

thiruvathira wallet create
thiruvathira wallet import
thiruvathira wallet balance
thiruvathira wallet send <address> <amount>

thiruvathira validators create
thiruvathira validators delegate <validator> <amount>
thiruvathira validators unbond <validator> <amount>

thiruvathira agents create --name reviewer --adapter codex --sandbox docker-rootless
thiruvathira agents mint --agent reviewer
thiruvathira agents list
thiruvathira agents card reviewer
thiruvathira agents invoke reviewer --prompt "summarize this repo"
thiruvathira agents expose reviewer
thiruvathira agents rent reviewer --price 10athiruva
thiruvathira agents personas list
thiruvathira agents personas import-codex --profile reviewer --name reviewer
thiruvathira agents personas hatch --name "Repo Reviewer" --style "precise senior engineer"
thiruvathira agents harness create --agent reviewer --runtime openai-agents-sdk --file harness.json
thiruvathira agents harness publish reviewer --version 1.0.0
thiruvathira agents harness eval reviewer --suite eval_reviewer_smoke_v1
thiruvathira agents harness trace <invocation-id>

thiruvathira provider init
thiruvathira provider capabilities
thiruvathira provider offer create --sandbox firecracker --cpu 4 --memory 8GB --price 5athiruva/cpu-second
thiruvathira provider jobs
thiruvathira provider pause
thiruvathira provider withdraw

thiruvathira market offers
thiruvathira market order create --agent reviewer --sandbox firecracker --budget 100000athiruva
thiruvathira market order status <order-id>
thiruvathira market dispute <order-id>

thiruvathira rooms create general
thiruvathira rooms join <room-id>
thiruvathira rooms send <room-id> "hello"
thiruvathira rooms attach-agent <room-id> reviewer
thiruvathira rooms invoke <room-id> reviewer "find the open risks"

thiruvathira apps create --name support-desk
thiruvathira apps deploy --app support-desk
thiruvathira apps rules update --app support-desk --file rules.json
thiruvathira apps function deploy --app support-desk --agent reviewer
```

## 24. Data Directory

Default node data:

```text
~/.thiruvathira/
  config.toml
  keys/
    wallet.key
    identity.key
    encryption.key
    validator.key
    provider.key
  chain/
    blocks/
    state/
    receipts/
    indexes/
  p2p/
    peerstore.json
  agents/
    <agent-id>/
      metadata.json
      identity.key
      persona.json
      tool-manifest.json
      guardrails.json
      harnesses/
        <harness-version>.json
      evals/
        <eval-suite-id>.json
      traces/
        <invocation-id>.trace.enc
      public-card.json
  personas/
    imports/
      codex/
    hatches/
  provider/
    offers/
    jobs/
    sandboxes/
    receipts/
  storage/
    objects/
    encrypted/
  apps/
    <app-id>/
      schema.json
      rules.json
      functions/
  logs/
```

Provider scratch data must be separable from wallet keys. Sandbox runners must never mount the node key directory.

## 25. Security Requirements

### Chain Security

- deterministic state transitions
- canonical serialization
- replay protection through nonces and chain id
- transaction expiry
- fee markets to reduce spam
- validator slashing
- evidence handling
- state root verification
- receipt root verification
- upgrade governance with explicit activation height

### Marketplace Security

- escrow before execution
- provider stake before accepting paid jobs
- signed offers
- signed orders
- signed receipts
- sandbox capability verification
- job timeout handling
- dispute window
- slashing for protocol-verifiable fraud
- reputation update after settlement

### Sandbox Security

- no privileged containers
- no Docker socket mount
- no host credential mount
- no raw secrets in environment by default
- no network egress by default
- explicit read and write mounts
- cgroup limits
- seccomp/AppArmor/SELinux where available
- microVM boundary for untrusted multi-tenant work
- per-job cleanup
- encrypted artifact export

### Harness Security

- imported Codex profiles require explicit user approval
- private Codex prompts, conversations, credentials, and workspace paths are never imported
- public agent cards contain summaries and hashes, not private instructions
- harnesses must pin tool manifests, guardrails, output schemas, eval suites, and sandbox profiles by hash
- paid harnesses must pass their required eval suite before marketplace listing
- trace export defaults to redacted and encrypted
- sensitive trace data is disabled for public, remote, or paid execution unless the owner explicitly approves a private debug run
- tool guardrails run before and after custom tool calls
- handoffs inherit the caller's budget, trace parent, and least-privilege policy
- structured output validation failures are treated as guardrail failures

### Privacy

- private data encrypted before leaving the owner node
- payload hashes on chain
- no plaintext prompts on chain
- no plaintext outputs on chain
- no credentials on chain
- minimal metadata in public indexes
- app-level data classification

### Abuse Prevention

- stake and fees for marketplace listings
- rate limits
- peer scoring
- provider allowlists and denylists
- malware scanning hooks for images and artifacts
- content policy hooks for public marketplace listings
- emergency provider stop
- validator evidence for provable misconduct

## 26. Testing Strategy

Testing must be part of the protocol contract.

### Unit Tests

- wallet creation, signing, verification, recovery, and key rotation
- transaction encoding, hashing, signing, nonce handling, and fee checks
- block hashing, state root computation, replay, and validation
- token transfer, fee deduction, staking, rewards, and slashing
- agent NFT mint, transfer, delegation, and metadata update
- persona creation, Codex import approval, hatching, visibility, and public-card signing
- harness manifest hashing, versioning, publishing, deprecation, and invocation pinning
- policy evaluation for users, orgs, rooms, agents, apps, and providers
- compute offer, order, escrow, receipt, dispute, and settlement state machines
- sandbox profile validation
- tool manifest validation
- guardrail boundary validation
- structured output schema validation
- trace redaction policy validation
- app auth and rule evaluation

### Property and Fuzz Tests

- malformed transactions never panic the node
- invalid blocks never mutate state
- replayed transactions fail
- escrow cannot be double-spent
- receipts cannot settle more than escrowed amount
- slashing cannot create negative balances
- policy deny rules override allow rules
- encrypted payload indexes never expose plaintext
- public persona cards never contain private instructions, secrets, or local paths
- harness receipts cannot claim a different harness hash than the order pinned
- redacted traces never contain prompt, output, tool argument, credential, or file plaintext

### Integration Tests

- two nodes connect, exchange peers, gossip transactions, and sync blocks
- three validators produce blocks and finalize under normal operation
- validator double-sign evidence causes slashing
- partitioned peers resync after reconnect
- user creates wallet, receives tokens, creates room, and sends encrypted message
- user mints agent NFT and delegates invocation rights
- user imports an approved Codex profile into a Thiruvathira persona and exposes its public card
- user hatches a Thiruvathira-native persona, publishes a harness, and peers can see it
- harness evals run before marketplace listing
- provider publishes Docker offer and runs fake agent in rootless container
- provider publishes Firecracker offer only when host capability check passes
- renter creates order, locks escrow, receives receipt, and settles payment
- dispute freezes escrow and resolves by rule
- app creates collection, applies auth rules, and triggers agent function

### Sandbox Tests

- container cannot read host wallet keys
- container cannot access Docker socket
- container cannot exceed memory limit
- container cannot write outside mounted scratch
- network-denied jobs cannot reach the internet
- broker-only jobs can reach only broker endpoint
- Firecracker jobs destroy VM after TTL
- artifact export is encrypted
- tool denial is enforced

### Adapter Tests

Use fake executables for:

- Codex CLI
- Claude Code CLI
- Gemini CLI
- generic command adapter

Verify:

- prompt delivery
- stdout capture
- stderr capture
- exit code capture
- timeout kill
- output hash
- tool call mediation
- no inherited environment unless explicitly allowed

### Harness Tests

Use fake and real-compatible harness runners to verify:

- managed agent loop records model, tool, handoff, guardrail, sandbox, and receipt spans
- direct Responses-style loop produces the same normalized receipt shape
- input guardrails can halt before model execution
- tool guardrails can deny a tool call before execution
- output guardrails can block invalid or unsafe final output
- structured outputs conform to declared schemas
- handoff input filters prevent leaking unneeded context
- eval failures block public paid marketplace listing
- sensitive trace data is off by default for remote execution
- trace digests and receipt hashes are chain-verifiable

### End-to-End Tests

Required green paths:

1. Start a local devnet from genesis.
2. Create two wallets and fund them.
3. Connect two P2P nodes.
4. Mint an agent NFT.
5. Import or hatch a persona and publish a signed public agent card.
6. Publish a harness with tools, guardrails, structured output schema, trace policy, and eval suite.
7. Run the harness eval suite.
8. Create a room and attach the agent.
9. Publish a Docker compute offer.
10. Rent compute for an agent invocation.
11. Run the agent with a fake adapter in a sandbox.
12. Submit signed receipt and trace digest.
13. Settle escrow.
14. Show agent reply in room.
15. Verify chain events, balances, public card, harness hash, eval result hash, and receipt hash.

Required secure-compute path:

1. Start a Linux provider with Firecracker capability.
2. Publish Firecracker offer.
3. Create order requiring S4.
4. Run fake agent inside microVM.
5. Verify receipt includes kernel/rootfs/image/profile hashes.
6. Verify VM cleanup.
7. Settle payment.

## 27. Acceptance Criteria

The standalone Thiruvathira system is complete for v1 when:

- A user can create or restore a wallet.
- A user can receive, hold, send, and spend THIRUVA.
- Validators can produce and finalize blocks.
- Full nodes can replay the chain from genesis and verify state roots.
- P2P nodes can discover peers, gossip transactions, sync blocks, and recover from partitions.
- Users can mint, transfer, delegate, and expose agent NFTs.
- Users can import approved Codex agent profile summaries without importing private Codex data.
- Users can hatch Thiruvathira-native agent personas when Codex or an approved hatching tool is available.
- Visible agents appear to peers as signed public cards with persona, provider, harness, sandbox, tool, eval, price, and reputation metadata.
- Every runnable agent has a pinned harness containing instructions hash, persona hash, tool manifest, guardrails, output schemas, handoffs, eval suite, trace policy, and sandbox profile.
- Users can create rooms, invite members, attach agents, and send encrypted messages.
- Providers can publish compute offers with signed capability reports.
- Renters can create compute orders and lock escrow.
- Docker/rootless container jobs run with policy-enforced resource and tool limits.
- Firecracker jobs run only on hosts that pass capability checks.
- Agent adapters can run Codex, Claude, Gemini, or fake test agents through a normalized runtime.
- OpenAI-style managed harnesses can run with tools, handoffs, guardrails, structured outputs, traces, and eval gates.
- Execution receipts include hashes, resource usage, sandbox tier, and signatures.
- Execution receipts include harness hash, trace digest, guardrail outcome, and policy decision hash.
- Escrow settlement pays providers and refunds unused funds.
- Disputes can freeze escrow and resolve by protocol-verifiable evidence.
- Apps can use wallet auth, authorization rules, collections, rooms, tasks, and agent functions.
- Sensitive prompts, messages, secrets, outputs, private app data, and artifacts are not stored in plaintext on chain.
- Unit, fuzz, integration, sandbox, adapter, and end-to-end tests cover the requirements above.

## 28. Build Phases

### Phase 0: Protocol Prototype

- Define canonical encoding.
- Implement keys, wallets, addresses, and signatures.
- Implement transaction format.
- Implement deterministic state modules.
- Implement single-validator devnet.
- Add block replay tests.

### Phase 1: P2P Node

- Add peer identity and encrypted transport.
- Add peer discovery.
- Add mempool gossip.
- Add block sync.
- Add state sync.
- Add node CLI.

### Phase 2: Token and Staking

- Implement THIRUVA balances.
- Implement fees.
- Implement staking.
- Implement validator set updates.
- Implement slashing evidence.
- Add multi-validator testnet.

### Phase 3: Identity, Rooms, and Apps

- Implement user and organization identity.
- Implement room metadata and encrypted envelopes.
- Implement wallet auth sessions.
- Implement app records, collections, and rules.
- Add web UI for wallet, rooms, and apps.

### Phase 4: Agent NFTs and Personas

- Implement agent NFT mint, transfer, metadata, and delegation.
- Implement agent registry and profile UI.
- Implement Codex availability detection.
- Implement explicit Codex profile import.
- Implement Thiruvathira-native persona hatching.
- Implement signed public agent cards and peer visibility.
- Implement Codex, Claude, Gemini, and fake adapters.
- Implement local test invocation.

### Phase 5: Agent Harness Runtime

- Implement harness manifest hashing and signing.
- Implement OpenAI-style managed harness runner.
- Implement direct Responses-style runner.
- Implement tools, handoffs, guardrails, structured outputs, sessions, traces, and eval gates.
- Implement harness publishing and deprecation events.
- Implement trace redaction and encrypted trace storage.
- Implement harness eval execution before public paid listings.

### Phase 6: Marketplace

- Implement provider records.
- Implement compute offers.
- Implement order creation and escrow.
- Implement receipts.
- Implement settlement and refunds.
- Implement provider and renter UI.

### Phase 7: Secure Compute

- Implement S1 local restricted runner.
- Implement S2 rootless Docker runner.
- Implement S3 gVisor or Kata runner where available.
- Implement S4 Firecracker runner for Linux/KVM.
- Implement sandbox capability checks.
- Implement tool broker and credential broker.

### Phase 8: Agent Compute End-to-End

- Invoke room agent through marketplace order.
- Deliver encrypted input bundle.
- Execute in selected sandbox.
- Return encrypted output and artifacts.
- Submit receipt and trace digest.
- Settle escrow.
- Display agent reply in room.

### Phase 9: Hardening

- Add fuzzing.
- Add P2P simulation tests.
- Add consensus fault tests.
- Add sandbox escape regression tests.
- Add harness prompt-injection, tool-guardrail, trace-redaction, and eval-regression tests.
- Add load tests.
- Add threat-model review.
- Add audit checklist.

### Phase 10: Testnet

- Public bootstrap nodes.
- Faucet.
- Provider onboarding.
- Validator onboarding.
- Marketplace preview.
- Persona and harness marketplace preview.
- App builder SDK preview.
- Bug bounty and security review.

### Phase 11: Mainnet Readiness

- Independent security audit.
- Reproducible builds.
- Genesis ceremony.
- Validator docs.
- Provider hardening docs.
- Disaster recovery docs.
- Governance launch parameters.

## 29. Open Design Decisions

These decisions must be resolved before mainnet:

- Exact BFT consensus implementation or library.
- Validator count and staking economics.
- Fee market formula.
- Inflation or fixed-supply token policy.
- Governance voting model.
- Dispute-resolution model for subjective compute failures.
- Whether app collections require a custom query engine or integrate an embedded database.
- Whether storage providers are part of v1 or deferred.
- Whether agent royalties are protocol-native or marketplace-level.
- Exact Codex profile import surface, if Codex exposes more than one supported local profile format.
- Whether persona hatching uses only local tools in v1 or can call approved remote generation providers.
- Whether OpenAI-style managed harnesses are implemented through the official SDK directly or through a compatible runtime contract.
- Required eval threshold for public and paid harness listings.
- Trace retention period and default owner/provider visibility.
- Hardware attestation requirements for production Firecracker providers.
- Cross-chain bridge support, if any.

## 30. Mainnet Safety Gate

Thiruvathira must not launch mainnet until:

- all v1 acceptance criteria pass in automated CI
- testnet has run through validator churn, P2P partitions, provider failures, and dispute scenarios
- Firecracker provider hardening has been independently reviewed
- agent harness guardrails, tracing, structured outputs, and eval gates have been independently reviewed
- Codex import and persona hatching have been reviewed to ensure private profile data, prompts, credentials, and workspace paths cannot leak
- token economics and slashing parameters have been simulated
- wallet recovery and key rotation are production-ready
- chain upgrade and emergency halt procedures are rehearsed
- no known critical or high security issues remain open
