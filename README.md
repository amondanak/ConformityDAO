# ConformityDAO

Industry regulation governance contract for protocol requirements and conformity obligation voting with multi-party participation and enforcement oracle integration.

## Overview

ConformityDAO is a Clarity smart contract built for the Stacks blockchain that provides a decentralized governance system for managing regulatory compliance, protocol requirements, and conformity obligations. The contract enables multi-party stakeholder participation with weighted voting based on stake amounts, integrated oracle verification for conformity checks, and transparent enforcement mechanisms.

## Features

### Stakeholder Management
- Stake-based participation system with minimum stake requirement of 1 STX
- Weighted voting power proportional to stake amount
- Reputation tracking for stakeholders
- Dynamic stake adjustment capabilities
- Active/inactive stakeholder status management

### Governance Proposals
- Four proposal types:
  - Protocol Requirement proposals
  - Conformity Obligation proposals
  - Enforcement Action proposals
  - Stakeholder Management proposals
- Configurable voting duration per proposal
- Quorum requirement of 50% of total staked amount
- Approval threshold of 60% of votes cast
- Optional execution payload attachment
- Proposal execution after voting period ends

### Conformity Obligation Tracking
- Creation and management of conformity obligations for regulated entities
- Requirement hash storage for verification
- Status tracking: pending, verified, non-compliant
- Oracle-based verification system
- Enforcement action linkage
- Per-entity obligation nonce for unique identification

### Oracle Integration
- Registered oracle system for conformity verification
- Oracle activation/deactivation controls
- Verification logging with cryptographic hash proofs
- Verification count tracking per oracle
- Timestamp recording for all verifications
- Immutable verification records

### Governance Controls
- Emergency pause/resume functionality
- Owner-controlled oracle management
- Total staked amount tracking
- Governance status monitoring
- Transparent voting record keeping

## Technical Specifications

### Blockchain Platform
- **Blockchain**: Stacks
- **Language**: Clarity
- **Version**: 1.0.0

### Key Parameters
- **Minimum Stake**: 1,000,000 micro-STX (1 STX)
- **Quorum Threshold**: 5000 basis points (50%)
- **Approval Threshold**: 6000 basis points (60%)
- **Initial Reputation Score**: 100 points

### Data Structures

#### Stakeholders Map
- stake-amount: uint
- joined-at: uint (block height)
- reputation-score: uint
- is-active: bool

#### Proposals Map
- proposer: principal
- proposal-type: uint (1-4)
- title: string-ascii 256
- description: string-ascii 1024
- created-at: uint (block height)
- voting-ends-at: uint (block height)
- executed: bool
- votes-for: uint
- votes-against: uint
- total-votes-cast: uint
- execution-payload: optional buff 2048

#### Conformity Obligations Map
- obligation-id: uint
- regulated-entity: principal
- requirement-hash: buff 32
- status: string-ascii 32
- verified-by-oracle: bool
- verification-timestamp: optional uint
- enforcement-action: optional uint

#### Oracle Verifications Map
- verified: bool
- timestamp: uint (block height)
- verification-hash: buff 32

#### Registered Oracles Map
- registered-at: uint (block height)
- is-active: bool
- verification-count: uint

### Error Codes
- `u100`: Owner-only operation
- `u101`: Not authorized
- `u102`: Invalid proposal
- `u103`: Proposal not found
- `u104`: Already voted
- `u105`: Voting closed
- `u106`: Proposal not passed
- `u107`: Already executed
- `u108`: Not stakeholder
- `u109`: Insufficient stake
- `u110`: Oracle not registered
- `u111`: Invalid conformity check

## Installation

### Prerequisites
- Node.js (v18 or higher)
- Clarinet CLI
- Stacks wallet

### Setup

1. Clone the repository:
```bash
git clone <repository-url>
cd ConformityDAO
```

2. Install dependencies:
```bash
cd ConformityDAO_contract
npm install
```

3. Verify installation:
```bash
clarinet --version
```

### Development Environment

The project uses:
- Clarinet SDK v3.6.0 for contract development
- Vitest for unit testing
- TypeScript for test scripts

## Usage Examples

### 1. Register as a Stakeholder

```clarity
;; Register with 10 STX stake
(contract-call? .ConformityDAO register-stakeholder u10000000)
```

### 2. Increase Stake

```clarity
;; Add 5 more STX to existing stake
(contract-call? .ConformityDAO increase-stake u5000000)
```

### 3. Submit a Proposal

```clarity
;; Submit a protocol requirement proposal with 144 block voting period (~1 day)
(contract-call? .ConformityDAO submit-proposal
  u1  ;; proposal-type-protocol-requirement
  "Update compliance requirements"
  "This proposal updates the compliance requirements for regulated entities to include new KYC procedures."
  u144  ;; voting duration in blocks
  none  ;; no execution payload
)
```

### 4. Vote on a Proposal

```clarity
;; Vote in favor of proposal #0
(contract-call? .ConformityDAO cast-vote u0 true)

;; Vote against proposal #1
(contract-call? .ConformityDAO cast-vote u1 false)
```

### 5. Execute a Passed Proposal

```clarity
;; Execute proposal #0 after voting period ends
(contract-call? .ConformityDAO execute-proposal u0)
```

### 6. Create a Conformity Obligation

```clarity
;; Create obligation for a regulated entity
(contract-call? .ConformityDAO create-conformity-obligation
  'ST1PQHQKV0RJXZFY1DGX8MNSNYVE3VGZJSRTPGZGM  ;; regulated entity
  0x1234567890abcdef1234567890abcdef1234567890abcdef1234567890abcdef  ;; requirement hash
)
```

### 7. Oracle Verification

```clarity
;; Oracle verifies conformity for an entity
(contract-call? .ConformityDAO verify-conformity
  'ST1PQHQKV0RJXZFY1DGX8MNSNYVE3VGZJSRTPGZGM  ;; entity
  u0  ;; obligation-id
  true  ;; verified
  0xabcdef1234567890abcdef1234567890abcdef1234567890abcdef1234567890  ;; verification hash
)
```

### 8. Query Functions

```clarity
;; Get stakeholder information
(contract-call? .ConformityDAO get-stakeholder-info 'ST1PQHQKV0RJXZFY1DGX8MNSNYVE3VGZJSRTPGZGM)

;; Get proposal details
(contract-call? .ConformityDAO get-proposal u0)

;; Check governance status
(contract-call? .ConformityDAO get-governance-status)

;; Check if proposal passed
(contract-call? .ConformityDAO check-proposal-passed u0)

;; Get voting power for an address
(contract-call? .ConformityDAO get-voting-power 'ST1PQHQKV0RJXZFY1DGX8MNSNYVE3VGZJSRTPGZGM)

;; Get conformity obligation details
(contract-call? .ConformityDAO get-conformity-obligation u0)

;; Get oracle verification record
(contract-call? .ConformityDAO get-oracle-verification
  'ST1PQHQKV0RJXZFY1DGX8MNSNYVE3VGZJSRTPGZGM
  u0
)
```

## Contract Functions Documentation

### Public Functions

#### Stakeholder Functions

**register-stakeholder**
```clarity
(define-public (register-stakeholder (stake-amount uint)) (response bool uint))
```
Registers a new stakeholder by staking STX tokens. Minimum stake of 1 STX required.

**increase-stake**
```clarity
(define-public (increase-stake (additional-amount uint)) (response bool uint))
```
Increases the stake amount for an existing active stakeholder.

#### Governance Functions

**submit-proposal**
```clarity
(define-public (submit-proposal
  (proposal-type uint)
  (title (string-ascii 256))
  (description (string-ascii 1024))
  (voting-duration uint)
  (execution-payload (optional (buff 2048)))
) (response uint uint))
```
Submits a new governance proposal. Only active stakeholders can submit proposals. Returns proposal ID.

**cast-vote**
```clarity
(define-public (cast-vote (proposal-id uint) (vote-for bool)) (response bool uint))
```
Casts a vote on an active proposal. Voting power is weighted by stake amount. Each stakeholder can vote only once per proposal.

**execute-proposal**
```clarity
(define-public (execute-proposal (proposal-id uint)) (response bool uint))
```
Executes a passed proposal after the voting period ends. Checks quorum and approval thresholds.

#### Conformity Management Functions

**create-conformity-obligation**
```clarity
(define-public (create-conformity-obligation
  (regulated-entity principal)
  (requirement-hash (buff 32))
) (response uint uint))
```
Creates a new conformity obligation for a regulated entity. Returns obligation ID.

**verify-conformity**
```clarity
(define-public (verify-conformity
  (entity principal)
  (obligation-id uint)
  (verified bool)
  (verification-hash (buff 32))
) (response bool uint))
```
Oracle function to verify conformity of an entity. Only registered active oracles can call this function.

#### Oracle Management Functions

**register-oracle**
```clarity
(define-public (register-oracle (oracle principal)) (response bool uint))
```
Registers a new oracle. Only contract owner can register oracles.

**deactivate-oracle**
```clarity
(define-public (deactivate-oracle (oracle principal)) (response bool uint))
```
Deactivates an oracle. Only contract owner can deactivate oracles.

#### Emergency Functions

**pause-governance**
```clarity
(define-public (pause-governance) (response bool uint))
```
Pauses all governance operations. Only contract owner can pause.

**resume-governance**
```clarity
(define-public (resume-governance) (response bool uint))
```
Resumes governance operations after a pause. Only contract owner can resume.

### Read-Only Functions

**get-stakeholder-info**
```clarity
(define-read-only (get-stakeholder-info (stakeholder principal))
  (optional {stake-amount: uint, joined-at: uint, reputation-score: uint, is-active: bool}))
```
Returns stakeholder information or none if not registered.

**get-proposal**
```clarity
(define-read-only (get-proposal (proposal-id uint)) (optional {...}))
```
Returns proposal details or none if not found.

**get-vote**
```clarity
(define-read-only (get-vote (proposal-id uint) (voter principal)) (optional {...}))
```
Returns vote information for a specific voter on a proposal.

**get-conformity-obligation**
```clarity
(define-read-only (get-conformity-obligation (obligation-id uint)) (optional {...}))
```
Returns conformity obligation details.

**get-oracle-verification**
```clarity
(define-read-only (get-oracle-verification (entity principal) (obligation-id uint)) (optional {...}))
```
Returns oracle verification record for an entity and obligation.

**get-oracle-info**
```clarity
(define-read-only (get-oracle-info (oracle principal)) (optional {...}))
```
Returns oracle registration information.

**check-proposal-passed**
```clarity
(define-read-only (check-proposal-passed (proposal-id uint)) (response bool uint))
```
Checks if a proposal has passed quorum and approval thresholds.

**get-governance-status**
```clarity
(define-read-only (get-governance-status) {...})
```
Returns current governance status including total staked amount, proposal count, and pause state.

**get-contract-owner**
```clarity
(define-read-only (get-contract-owner) principal)
```
Returns the contract owner address.

**is-stakeholder**
```clarity
(define-read-only (is-stakeholder (address principal)) bool)
```
Checks if an address is registered as a stakeholder.

**get-voting-power**
```clarity
(define-read-only (get-voting-power (address principal)) (response uint uint))
```
Returns the voting power (stake amount) for an address.

## Testing

### Run Tests

```bash
cd ConformityDAO_contract
npm test
```

### Run Tests with Coverage

```bash
npm run test:report
```

### Watch Mode

```bash
npm run test:watch
```

## Deployment Guide

### Local Deployment (Clarinet)

1. Start Clarinet console:
```bash
clarinet console
```

2. Deploy the contract:
```clarity
::deploy_contract ConformityDAO ./contracts/ConformityDAO.clar
```

### Testnet Deployment

1. Configure your testnet wallet in Clarinet.toml

2. Deploy to testnet:
```bash
clarinet deployments generate --testnet
clarinet deployments apply -p deployments/testnet.yaml
```

### Mainnet Deployment

1. Audit the contract thoroughly
2. Configure mainnet deployment settings
3. Deploy to mainnet:
```bash
clarinet deployments generate --mainnet
clarinet deployments apply -p deployments/mainnet.yaml
```

### Post-Deployment Setup

After deployment, the contract owner should:

1. Register trusted oracles:
```clarity
(contract-call? .ConformityDAO register-oracle 'SP...)
```

2. Verify governance parameters are correctly set
3. Announce the contract address to stakeholders
4. Monitor initial stakeholder registrations

## Security Considerations

### Access Controls
- Contract owner has exclusive rights to pause/resume governance and manage oracles
- Only registered active stakeholders can submit proposals and vote
- Only registered active oracles can verify conformity
- Stake transfers are required for participation, preventing sybil attacks

### Voting Security
- One vote per stakeholder per proposal
- Votes cannot be changed once cast
- Voting power is determined at time of vote casting
- Voting periods are enforced at block height level

### Oracle Trust Model
- Oracles must be explicitly registered by contract owner
- Owner can deactivate compromised oracles
- All verifications are permanently logged with timestamps
- Verification hashes provide cryptographic proof of verification

### Emergency Controls
- Governance can be paused in case of emergency
- Pausing prevents new proposals, votes, and obligation creation
- Does not affect read operations or existing data
- Only owner can pause/resume

### Known Limitations
- No stake withdrawal mechanism implemented
- Proposal execution does not include automatic payload execution
- Reputation scores are initialized but not dynamically updated
- No time-based slashing or penalties for non-compliant entities
- Oracle deactivation does not invalidate previous verifications

### Best Practices
1. Always verify proposal details before voting
2. Monitor oracle verification activities
3. Use sufficient voting duration for stakeholder participation
4. Store requirement hashes securely off-chain
5. Regularly audit oracle performance and accuracy
6. Maintain off-chain documentation of proposal execution payloads
7. Implement multi-signature controls for owner operations in production
8. Consider implementing timelocks for critical operations

## Governance Parameters

The following parameters are hardcoded and cannot be changed after deployment:

- **Minimum Stake**: 1 STX (1,000,000 micro-STX)
- **Quorum Threshold**: 50% of total staked amount
- **Approval Threshold**: 60% of votes cast
- **Initial Reputation**: 100 points

To modify these parameters, a new contract version must be deployed.

## License

ISC

## Contributing

Contributions are welcome. Please ensure all tests pass before submitting pull requests.

## Support

For questions, issues, or feature requests, please open an issue in the repository.

## Version History

- **1.0.0** - Initial release with core governance, conformity tracking, and oracle integration features
