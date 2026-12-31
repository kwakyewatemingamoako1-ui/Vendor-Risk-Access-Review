# Vendor Risk Assessment — ClearClaim Billing

> **Simulated environment — fictional training data only.**
> ClearClaim Billing is an invented vendor. This is one completed
> assessment from the December 2026 review, kept here so
> the format is easy to reuse for the next vendor.

| Detail | |
|--------|---|
| Vendor ID | V-04 |
| Service | Billing and insurance claims |
| Tier | High |
| Business owner | Practice Manager |
| Assessor | Kwakyewa Teming Amoako |
| Date | 12 December 2026 |
| Decision | In review, not approved yet |

## 1. What the vendor does

ClearClaim prepares and submits insurance claims for the clinic. To do
that it receives patient names, dates of birth, diagnosis and procedure
codes, and insurance details. Files move from the EHR to ClearClaim once a
day through a secure upload. Two billing staff at the clinic log in to the
ClearClaim portal to fix rejected claims. ClearClaim support staff can see
claim data when the clinic raises a ticket.

## 2. Evidence reviewed

| Document | Date or expiry | Reviewed by | Result |
|----------|---------------|-------------|--------|
| Contract | Signed March 2025 | Practice Manager | In place, but no BAA attached |
| BAA | Not signed | Assessor | Missing. This is the main finding |
| Security questionnaire | November 2026 | Assessor | Complete and answers look consistent |
| SOC 2 Type II | Period ended September 2026 | Assessor | No exceptions noted |
| PCI attestation | Valid to August 2027 | Assessor | In date |
| Insurance certificate | Valid to June 2027 | Office Administrator | In date |

## 3. Control review

- **Access control and MFA.** Portal MFA is available and both clinic
  billing staff have it turned on. ClearClaim could not yet confirm MFA
  for its own support team.
- **Encryption.** Data is encrypted in transit and at rest, based on the
  questionnaire and the SOC 2 report.
- **Logging.** Portal logins are logged. The clinic cannot see those logs
  without asking, which is not ideal.
- **Backup and uptime.** Daily backups are in place. The contract promises
  99.5 percent uptime, which is fine for billing.
- **Incident response.** The contract says ClearClaim will tell the clinic
  about a security incident, but it does not give a timeframe. We asked
  for 72 hours in writing.
- **Subprocessors.** One cloud host in the United States. No surprises
  there, and the list was shared without a fight.

## 4. Findings and conditions

| # | Finding | Severity | What needs to happen | Due |
|---|---------|----------|----------------------|-----|
| 1 | No signed BAA even though patient data is shared daily | High | Sign the BAA before any new patient files are sent | 7 December 2026, now overdue |
| 2 | No timeframe for telling the clinic about an incident | Medium | Add a 72-hour notice clause | 16 January 2027 |
| 3 | MFA not confirmed for vendor support staff | Medium | Send written confirmation or a settings screenshot | 16 January 2027 |

## 5. Risk rating and decision

Inherent risk is **High** because the data is sensitive and it moves every
day. Residual risk stays **High** until the BAA is signed, even though the
technical controls look reasonable. Paperwork is part of the control set,
not an afterthought.

**Decision:** In review. Not approved yet.
**Approver:** Practice Manager
**Next review:** December 2027, or sooner if the BAA is still unsigned in
January.

My recommendation to the Practice Manager was simple. Pause new file
transfers, chase the BAA daily, and if it is not signed by mid-January,
start looking at other billing vendors. The clinic should not carry this
risk just because the service itself works well.
