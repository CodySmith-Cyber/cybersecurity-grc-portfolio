# Case Study: Applying GRC Thinking to a Home Network Security Lab

> **Personal lab project.** This case study analyzes my own home lab environment using the same GRC process I would apply in an organization: inventory the assets, model the threats, map controls to a framework, and document the risk decisions. All technical details are intentionally generalized — no IP addresses, hostnames, credentials, or network specifics are published.

## Why This Case Study Exists

A home lab is a safe place to practice security engineering, but I wanted to practice something else as well: **governance**. Anyone can install tools. A GRC analyst has to answer harder questions — *What am I protecting? What could go wrong? Which controls treat which risks? What risk am I consciously accepting, and when will I revisit that decision?* This document is my attempt to answer those questions for the lab, in writing.

## The Environment (generalized)

The lab is built on a repurposed laptop (16 GB RAM, 1 TB storage) running **Ubuntu Server** with a **Docker**-based service stack:

- **AdGuard Home** — network-wide DNS filtering, with query logs for visibility into what devices are resolving
- **Suricata** — intrusion detection system (IDS) running in **detect-only** mode, generating alerts for review
- **WireGuard** — VPN for secure remote access to the home network

## Step 1 — Asset Inventory

| Asset | Type | Role | Sensitivity | Notes |
|---|---|---|---|---|
| Lab server (repurposed laptop) | Hardware / Server | Hosts all lab services | High — single point of failure | Older hardware; drive health checked before deployment |
| Ubuntu Server OS | Software | Host operating system | High | Kept patched; headless operation configured (lid/suspend) |
| Docker service stack | Platform | Runs the lab services | Medium | Service configuration managed per container |
| AdGuard Home | Security tool | DNS filtering + query logging | Medium | Logs reveal device behavior — treated as sensitive data |
| Suricata (detect-only) | Security tool | Network intrusion detection | Medium | Alerts reviewed manually; no blocking (by design decision, see Step 4) |
| WireGuard | Security tool | Remote access VPN | High | The only intended remote entry point into the network |
| Household devices (general) | Endpoints | Consumers of DNS/VPN services | Varies | Not individually inventoried — a known gap (see Step 4) |

**GRC takeaway:** The inventory immediately surfaced two facts that matter more than any tool setting: the lab has a **single point of failure** (one aging laptop), and the **logs themselves are sensitive assets** that need protection.

## Step 2 — Threat Model

| Threat | Scenario | Asset(s) Affected | Likelihood | Impact |
|---|---|---|---|---|
| Malware / malicious domains | A household device resolves a malicious domain and downloads malware | Household devices, DNS service | Medium | Medium |
| Unauthorized remote access | Attacker reaches the network through an exposed service or weak remote access | Lab server, whole network | Low–Medium | High |
| Credential compromise | Weak or reused password on a lab service admin interface | AdGuard Home, server OS | Medium | High |
| Undetected intrusion | Malicious traffic crosses the network with no visibility | Whole network | Medium | High |
| Hardware failure | Aging laptop drive or hardware fails; lab services and logs are lost | Lab server | Medium | Medium |
| Misconfiguration | A change I make breaks DNS for the whole household or locks me out | DNS service, VPN | Medium | Medium |

## Step 3 — Control Mapping (NIST CSF 2.0)

| CSF Function | Control in the Lab | How It Treats the Threat Model |
|---|---|---|
| **Govern** | This case study itself: documented inventory, threat model, and risk decisions with review points | Turns a hobby build into an accountable, reviewable system |
| **Identify** | Asset inventory (Step 1); drive health check before deployment | Establishes what exists and its condition before trusting it |
| **Protect** | WireGuard as the sole remote-access path (no direct exposure of admin interfaces); OS patching; unique credentials per service | Reduces unauthorized-access and credential-compromise risk |
| **Protect** | AdGuard Home DNS filtering (blocklists for malicious/advertising domains) | Reduces malware-domain resolution at the DNS layer |
| **Detect** | Suricata IDS in detect-only mode; AdGuard query logs reviewed | Provides visibility into suspicious traffic and device behavior |
| **Respond** | Manual response process: review alert → identify device → isolate or block → document outcome | Predefined thinking instead of improvising during an event |
| **Recover** | Documented rebuild path: the lab can be rebuilt from the step-by-step build guide if the hardware fails | Accepts that the aging hardware *will* eventually fail and plans for it |

## Step 4 — Risk Decisions (documented, with owners and review points)

As a one-person lab, I am the owner of every decision below — which makes writing them down *more* important, not less. Undocumented decisions get forgotten; documented ones get revisited.

| # | Decision | Type | Rationale | Review Trigger |
|---|---|---|---|---|
| 1 | Run Suricata in **detect-only** mode rather than inline prevention | Accept (with monitoring) | Inline blocking on a shared household network risks breaking legitimate traffic and locking out the household; detection plus manual response fits the lab's purpose — learning to read and triage alerts | Revisit if the lab is rebuilt on dedicated hardware with a mirrored port |
| 2 | Accept the **single point of failure** in one aging laptop | Accept | Phase 1 budget was $0 using hardware on hand; the documented rebuild guide is the compensating control | Revisit at any sign of drive/hardware degradation |
| 3 | Household endpoints are **not individually inventoried** | Accept (known gap) | Effort vs. value for a home environment; the risk is recorded here rather than ignored | Revisit if the lab expands to a managed switch / segmented network (planned phase 2) |
| 4 | **No lab admin interface is exposed directly to the internet** — remote access is VPN-only | Avoid | This is the highest-impact, lowest-cost decision in the design; there is no business need that justifies direct exposure | Standing rule — no review date, exceptions require re-doing this threat model |
| 5 | Treat DNS and IDS **logs as sensitive** and do not publish raw logs or screenshots with network details | Reduce | Logs reveal household device behavior; portfolio value comes from the analysis, not the raw data | Standing rule for all portfolio publications |

## Lessons Learned

1. **The governance work changed the technical work.** Writing the threat model is what made "VPN-only remote access" a hard rule instead of a preference, and what pushed the drive health check to the front of the build.
2. **"Detect-only" is a decision, not a default.** Being able to state *why* Suricata does not block — and what would change that answer — is the difference between a configuration and a control.
3. **Documentation is the recovery plan.** For a $0 lab on old hardware, the rebuild guide matters as much as any tool in the stack.
4. **Accepted risks need names and dates.** Three of the five decisions above are acceptances. They are defensible precisely because they are written down with review triggers.

## Planned Next Steps

- Add a managed switch with port mirroring for broader IDS visibility (phase 2).
- Formalize a weekly review routine: patch status, Suricata alert review, backup/rebuild readiness.
- Re-run this threat model after any architecture change — the document is versioned thinking, not a one-time exercise.

---

*Case study created for a GRC practice portfolio. The lab is a personal learning environment; all details are generalized and sanitized for publication.*
