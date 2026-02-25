# SynergyDAO – Decentralized DAO Merger Protocol

SynergyDAO is a governance smart contract written in Clarity that enables decentralized organizations (DAOs) to propose, vote on, and ratify merger agreements in a transparent and trust-minimized way.

The protocol provides a structured framework for:
- DAO representatives to propose merger agreements
- Delegates to compete with weighted support votes
- Governance fee calculation for treasury consolidation
- Controlled voting lifecycle management
- Post-merger administrative adjustments

---

## Overview

SynergyDAO introduces a structured on-chain merger process where:

1. A representative proposes a merger.
2. Delegates cast competitive weighted votes.
3. The leading delegate is determined by vote weight.
4. The representative may seal or withdraw voting.
5. Governance fees are computed automatically.
6. Protocol-level parameters can be adjusted by the facilitator.

---

## Core Features

### 1. Merger Proposal Creation

A representative submits:
- Merger title
- Charter hash
- Governance terms
- Voting duration
- Treasury pledge requirement

Each proposal receives a unique `proposal-index`.

---

### 2. Competitive Delegate Voting

Delegates cast votes with a specified weight.

Rules:
- Voting must be open.
- Voting must occur before the deadline.
- If no previous vote exists, vote weight must meet treasury pledge.
- If a leading delegate exists, new vote must exceed current top vote weight.

The highest-weight vote determines the leading delegate.

---

### 3. Voting Lifecycle Management

Representatives can:

**Seal Voting Early**
- Ends voting immediately.
- Locks in the current leading delegate.

**Withdraw Proposal**
- Only allowed if no votes have been cast.
- Closes voting permanently.

---

### 4. Governance Fee Mechanism

A governance fee is charged in basis points (BPS).

- Default: `100 BPS` (1%)
- Maximum adjustable limit: `1000 BPS` (10%)

Fee formula:

```
fee = (amount × governance-fee-bps) / 10000
```

Representative share:

```
representative-share = amount - fee
```

---

## Data Structures

### Merger Proposal Map

```
merger-proposals:
  proposal-index → {
    representative,
    merger-title,
    charter-hash,
    governance-terms,
    proposed-at-block,
    voting-deadline,
    treasury-pledge,
    top-vote-weight,
    leading-delegate,
    accepting-votes,
    ratified
  }
```

### Delegate Votes Map

```
delegate-votes:
  { proposal-index, delegate } → {
    vote-weight,
    voted-at-block
  }
```

---

## Read-Only Functions

| Function | Description |
|----------|------------|
| get-merger-proposal | Returns proposal details |
| get-delegate-vote | Returns delegate’s vote |
| proposal-registered | Checks if proposal exists |
| is-accepting-votes | Returns true if voting is active |
| is-merger-ratified | Returns true if deadline passed |
| get-next-proposal-index | Returns next proposal ID |
| get-governance-fee-bps | Returns current governance fee |
| compute-governance-fee | Calculates governance fee |

---

## Public Functions

### propose-merger

Creates a new merger proposal.

Parameters:
- merger-title
- charter-hash
- governance-terms
- voting-period
- treasury-pledge

Returns:
- proposal-index

---

### cast-delegate-vote

Allows a delegate to cast a weighted vote.

Requirements:
- Voting must be open.
- Deadline must not have passed.
- Vote must exceed current top vote weight.

Returns:
- true

---

### seal-voting

Ends voting early.

Requirements:
- Caller must be representative.
- Voting must still be open.

Returns:
- true

---

### withdraw-merger

Cancels a proposal before any vote is cast.

Requirements:
- Caller must be representative.
- No votes must exist.

Returns:
- true

---

### adjust-governance-fee

Updates governance fee.

Requirements:
- Caller must be merger facilitator.
- Fee ≤ 1000 BPS (10%)

Returns:
- Updated fee value

---

## Error Codes

| Code | Meaning |
|------|---------|
| u700 | Unauthorized caller |
| u701 | Merger already registered |
| u702 | Merger not found |
| u703 | Merger ratified |
| u704 | Merger still pending |
| u705 | Quorum not met |
| u706 | Not delegate |
| u707 | Not representative |
| u708 | Duplicate vote |
| u709 | Voting window expired |
| u710 | Invalid treasury amount |
| u711 | Facilitator only |
| u712 | Voting already closed |
| u713 | Empty merger title |
| u714 | Empty charter hash |
| u715 | Empty governance terms |

---

## Security Considerations

- Voting deadline enforced using block-height.
- Only representatives can seal or withdraw proposals.
- Governance fee updates restricted to facilitator.
- Vote weights must increase to replace leading delegate.
- Input validation prevents empty governance metadata.

---

## Governance Model Summary

SynergyDAO uses a competitive weighted voting structure rather than simple majority voting.

This ensures:
- Strong economic commitment to mergers
- Reduced spam proposals
- Transparent delegate competition
- Structured treasury consolidation
- Controlled administrative flexibility
