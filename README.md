# JusticeDAO

A blockchain-based jury infrastructure smart contract for the Stacks blockchain, enabling transparent jury assembly, verdict recording, and immutable legal proceeding documentation on-chain.

## Overview

JusticeDAO provides a decentralized platform for managing legal cases with on-chain jury systems. The contract facilitates transparent case creation, juror registration, evidence submission, voting mechanisms, and verdict recording—all stored immutably on the blockchain.

## Features

- **Juror Registration**: Community members can register as jurors with permanent on-chain records
- **Case Management**: Create and manage legal cases with plaintiff, defendant, and judge roles
- **Jury Assembly**: Judges can assign registered jurors to specific cases
- **Evidence Tracking**: Submit and store evidence references (IPFS hashes) linked to cases
- **Secure Voting**: Jurors cast votes with optional notes, ensuring one vote per juror per case
- **Vote Tallying**: Automatic counting of guilty and not-guilty votes
- **Verdict Recording**: Judges can close cases and record final verdicts immutably
- **Transparency**: All proceedings, votes, and evidence submissions are publicly verifiable
- **Status Tracking**: Cases progress through defined states (pending, active, closed)

## Technical Specifications

- **Blockchain**: Stacks
- **Language**: Clarity
- **Clarity Version**: 3
- **Contract Name**: JusticeDAO
- **Version**: 1.0.0

### Data Structures

#### Cases
- Title and description
- Plaintiff, defendant, and judge addresses
- Status (pending, active, closed)
- Jury size and vote counts
- Verdict (optional, set upon closure)
- Creation timestamp

#### Jurors
- Unique ID and principal address
- Name and registration timestamp
- Cases served counter
- Active/inactive status

#### Evidence
- IPFS hash references
- Submitter address and timestamp
- Description metadata

#### Votes
- Vote choice (guilty/not-guilty)
- Voting timestamp
- Optional notes

## Installation

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) installed
- Node.js (optional, for additional tooling)

### Setup

1. Clone the repository:
```bash
git clone <repository-url>
cd JusticeDAO
```

2. Navigate to the contract directory:
```bash
cd JusticeDAO_contract
```

3. Verify the contract:
```bash
clarinet check
```

4. Run tests (if available):
```bash
clarinet test
```

## Usage Examples

### Registering as a Juror

```clarity
(contract-call? .JusticeDAO register-juror u"John Doe")
```

Returns the juror ID upon successful registration.

### Creating a Case

```clarity
(contract-call? .JusticeDAO create-case
  "Case Title"
  u"Detailed description of the case"
  'ST1PQHQKV0RJXZFY1DGX8MNSNYVE3VGZJSRTPGZGM  ;; defendant address
  u12  ;; jury size
)
```

Returns the case ID. The caller becomes both plaintiff and judge.

### Assigning a Juror to a Case

```clarity
(contract-call? .JusticeDAO assign-juror
  u1  ;; case-id
  u1  ;; juror-id
)
```

Only the judge can assign jurors. Case must be in pending status.

### Starting a Case

```clarity
(contract-call? .JusticeDAO start-case u1)
```

Changes case status from pending to active. Only callable by the judge.

### Submitting Evidence

```clarity
(contract-call? .JusticeDAO submit-evidence
  u1  ;; case-id
  "QmXxxx..."  ;; IPFS hash
  u"Evidence description"
)
```

Returns the evidence ID. Can be called by any party while case is active.

### Casting a Vote

```clarity
(contract-call? .JusticeDAO cast-vote
  u1  ;; case-id
  "guilty"  ;; or "not-guilty"
  (some u"Reasoning for the vote")
)
```

Only assigned jurors can vote. Each juror can vote only once per case.

### Closing a Case

```clarity
(contract-call? .JusticeDAO close-case
  u1  ;; case-id
  "guilty"  ;; verdict
)
```

Only the judge can close a case. Sets final verdict and changes status to closed.

### Reading Case Information

```clarity
(contract-call? .JusticeDAO get-case u1)
(contract-call? .JusticeDAO get-vote-tally u1)
(contract-call? .JusticeDAO get-evidence u1 u1)
```

## Contract Functions Documentation

### Public Functions

#### register-juror
```clarity
(register-juror (name (string-utf8 100)))
```
Registers a new juror with the provided name. Returns juror ID.

**Errors:**
- `err-already-exists (u102)`: Address already registered

#### create-case
```clarity
(create-case (title (string-ascii 100)) (description (string-utf8 500)) (defendant principal) (jury-size uint))
```
Creates a new legal case. Caller becomes plaintiff and judge. Returns case ID.

#### assign-juror
```clarity
(assign-juror (case-id uint) (juror-id uint))
```
Assigns a registered juror to a case. Only callable by judge.

**Errors:**
- `err-not-found (u101)`: Case or juror not found
- `err-unauthorized (u103)`: Caller is not the judge or juror is inactive
- `err-invalid-status (u104)`: Case is not in pending status

#### start-case
```clarity
(start-case (case-id uint))
```
Changes case status from pending to active. Only callable by judge.

**Errors:**
- `err-not-found (u101)`: Case not found
- `err-unauthorized (u103)`: Caller is not the judge
- `err-invalid-status (u104)`: Case is not in pending status

#### submit-evidence
```clarity
(submit-evidence (case-id uint) (ipfs-hash (string-ascii 100)) (description (string-utf8 200)))
```
Submits evidence reference for a case. Returns evidence ID.

**Errors:**
- `err-not-found (u101)`: Case not found
- `err-case-not-active (u106)`: Case is not active

#### cast-vote
```clarity
(cast-vote (case-id uint) (vote (string-ascii 20)) (notes (optional (string-utf8 200))))
```
Allows assigned jurors to vote on a case. Vote must be "guilty" or "not-guilty".

**Errors:**
- `err-not-found (u101)`: Case not found
- `err-not-juror (u107)`: Caller is not assigned to this case
- `err-case-not-active (u106)`: Case is not active
- `err-already-voted (u105)`: Juror has already voted

#### close-case
```clarity
(close-case (case-id uint) (verdict (string-ascii 20)))
```
Closes a case and records the final verdict. Only callable by judge.

**Errors:**
- `err-not-found (u101)`: Case not found
- `err-unauthorized (u103)`: Caller is not the judge
- `err-case-not-active (u106)`: Case is not active

#### deactivate-juror
```clarity
(deactivate-juror (juror-id uint))
```
Deactivates a juror. Only callable by the juror themselves.

**Errors:**
- `err-not-found (u101)`: Juror not found
- `err-unauthorized (u103)`: Caller is not the juror

### Read-Only Functions

#### get-case
```clarity
(get-case (case-id uint))
```
Returns case details by ID.

#### get-juror
```clarity
(get-juror (juror-id uint))
```
Returns juror details by ID.

#### get-juror-id
```clarity
(get-juror-id (address principal))
```
Returns juror ID for a given address.

#### get-case-juror
```clarity
(get-case-juror (case-id uint) (juror-id uint))
```
Returns juror assignment details for a specific case.

#### get-juror-vote
```clarity
(get-juror-vote (case-id uint) (juror-id uint))
```
Returns a juror's vote for a specific case.

#### get-evidence
```clarity
(get-evidence (case-id uint) (evidence-id uint))
```
Returns evidence details by case and evidence ID.

#### get-evidence-count
```clarity
(get-evidence-count (case-id uint))
```
Returns the total number of evidence submissions for a case.

#### get-case-nonce
```clarity
(get-case-nonce)
```
Returns the current case counter.

#### get-juror-nonce
```clarity
(get-juror-nonce)
```
Returns the current juror counter.

#### get-vote-tally
```clarity
(get-vote-tally (case-id uint))
```
Returns vote counts (guilty, not-guilty, total) for a case.

## Deployment Guide

### Local Deployment (Devnet)

1. Start Clarinet console:
```bash
clarinet console
```

2. Deploy the contract:
```clarity
(contract-call? .JusticeDAO get-case-nonce)
```

### Testnet Deployment

1. Configure your testnet account in `Clarinet.toml`

2. Deploy to testnet:
```bash
clarinet deploy --testnet
```

### Mainnet Deployment

1. Review and audit the contract thoroughly

2. Configure mainnet settings in `Clarinet.toml`

3. Deploy to mainnet:
```bash
clarinet deploy --mainnet
```

**Important**: Ensure you have sufficient STX tokens for deployment costs.

## Security Notes

### Access Controls

- **Judge-Only Functions**: `assign-juror`, `start-case`, `close-case`
- **Juror-Only Functions**: `cast-vote` (must be assigned)
- **Self-Only Functions**: `deactivate-juror`
- **Public Functions**: `register-juror`, `create-case`, `submit-evidence`

### Security Considerations

1. **Immutability**: All votes, evidence, and verdicts are permanently recorded on-chain
2. **One Vote Per Juror**: Contract enforces single vote per juror per case
3. **Status Validation**: Operations are restricted based on case status (pending/active/closed)
4. **No Vote Modification**: Once cast, votes cannot be changed
5. **Evidence Integrity**: Evidence is stored as IPFS hashes, ensuring tamper-proof references
6. **Juror Privacy**: Vote details are public but linked only to juror IDs, not directly to names

### Recommendations

- **Audit**: Conduct a thorough security audit before mainnet deployment
- **Testing**: Extensively test all functions on devnet and testnet
- **Access Review**: Verify judge assignments and juror registrations carefully
- **IPFS Reliability**: Ensure evidence stored on IPFS is pinned and accessible
- **Governance**: Consider implementing dispute resolution mechanisms
- **Upgradeability**: This contract is not upgradeable; deploy with caution

### Known Limitations

1. No mechanism to remove or replace jurors once assigned
2. No built-in dispute resolution for contested verdicts
3. Jury size is set at case creation but not enforced during voting
4. No time limits or deadlines for case proceedings
5. Evidence can be submitted by anyone while case is active
6. No economic incentives or penalties for juror participation

## Error Codes

- `u100`: Owner-only operation
- `u101`: Resource not found
- `u102`: Resource already exists
- `u103`: Unauthorized access
- `u104`: Invalid status for operation
- `u105`: Juror has already voted
- `u106`: Case is not active
- `u107`: Caller is not a juror for this case
- `u108`: Case is closed

## License

This project is provided as-is for educational and experimental purposes. Review the license file for specific terms.

## Contributing

Contributions are welcome. Please submit pull requests or open issues for bugs and feature requests.

## Support

For questions or support, please open an issue in the repository.

## Disclaimer

This smart contract is experimental software. Use at your own risk. The contract has not been audited and should not be used for actual legal proceedings without proper review, testing, and legal consultation.
