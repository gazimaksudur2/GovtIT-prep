# Classification and the data life cycle

[Data security](README.md) · [Core resources](../README.md)

## Essential — classify by harm and purpose

Data security protects confidentiality, integrity and availability throughout the data's life. Privacy also asks whether collecting, using or sharing information about a person is appropriate for the purpose. An organization can restrict access carefully and still collect unnecessary personal information.

Classification assigns handling requirements based on impact. The following labels are illustrative. An organization defines its own scheme, owners and handling procedures.

| Example label | Example item | Appropriate handling for this exercise |
|---|---|---|
| Public | Approved branch opening hours | Permit public viewing and restrict editing |
| Internal | Staff training timetable | Limit distribution to staff |
| Confidential | Unpublished branch totals | Limit access to assigned reporting staff |
| Restricted | Customer identity documents | Limit fields, recipients, copies and retention to approved needs |

Even public data can have high integrity requirements. A false opening time may inconvenience visitors. An incorrect published service instruction can have much greater consequences. Classify the impact of disclosure and the impact of alteration separately.

## Essential — distinguish states of data

| State | Example | Protective measure |
|---|---|---|
| At rest | Database, backup or downloaded file | Restricted storage, encryption and controlled key access |
| In transit | Browser to application, or application to database | Authenticated protected transport on each required link |
| In use | A report being assembled in memory or shown on screen | Restrict the processing identity and limit what reaches the display |

Storage encryption can protect a lost drive. An authorized application may still read and export plaintext, so its permissions and output fields matter. Each report export creates another copy to manage.

## Worked example — reduce the report

An analyst needs the count and sum of account balances by branch. The original extract contains account ID, customer name, full address, contact number, branch ID and balance. The [practice database](../database-management/sql.md) permits joint ownership.

1. **Define the unit.** Count each account once. Customer and ownership rows are unnecessary for the aggregate.
2. **Minimize collection and use.** Query branch identifiers and the account facts needed for the calculation. Keep names and contact details out of the result.
3. **Authorize the scope.** Limit the query to approved branches and apply the same checks to downloads.
4. **Release the result.** Return branch label, account count and total. If the branch has only one account, the total reveals an individual value. Review the audience and the reporting policy before releasing small groups.
5. **Control copies.** Record the export decision without copying the entire report into logs. Limit retention and dispose of expired copies under the applicable schedule.

This design also avoids the [double-counting problem](../database-management/reports.md) caused by joining an account to each of its owners.

## Important — distinguish related controls

| Technique | What changes | What to remember |
|---|---|---|
| Masking | Suppress selected display characters or fields | The original may remain available elsewhere |
| Tokenization | Substitute a reference for a sensitive value | A mapping service may be able to recover the original |
| Pseudonymization | Replace direct identifiers with a separate reference | Records may remain linkable or identifiable with additional data |
| Aggregation | Combine records into counts or totals | Small groups may reveal individuals |
| Data loss prevention (DLP) | Apply policies to detect or restrict sensitive data movement | Classification, exceptions and authorized workflows still matter |

Removing names alone is insufficient evidence of anonymity. A combination of location, date and unusual amounts can identify an individual. For personal data handling principles see [NIST SP 800-122](https://csrc.nist.gov/pubs/sp/800/122/final).

## Important — retention and disposal

A data owner defines business purpose and approved access. A custodian implements storage, access and recovery controls. Follow applicable retention schedules and preservation holds across working copies, exports and backups. When retiring storage, choose an approved sanitization method appropriate to the medium and its intended reuse. Ordinary file deletion may leave underlying information intact. Verify and record the result. See [NIST SP 800-88 Rev. 2](https://csrc.nist.gov/pubs/sp/800/88/r2/final).

## Original written practice

**Question 1.** A masked dashboard displays only the final four characters of an identifier, but its spreadsheet download includes the full field. Is the display policy enough?

**Model answer.** The download is a separate disclosure path. Apply field and row permissions at the server to both outputs. Test the exported column list under each approved role and record the export event without logging the full identifier.

**Question 2.** A data set replaces staff names with codes and stores a lookup table separately. Is it anonymous?

**Model answer.** The codes permit re-identification using the lookup table, so this is a pseudonymized data set. Restrict and monitor the mapping separately. Assess whether combinations of remaining fields can reveal identities even without the mapping.
