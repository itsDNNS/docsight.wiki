# Check Compensation for Outages or Missed Appointments

If your internet or telephone service failed completely, or your provider missed an agreed service appointment, German law may entitle you to compensation. DOCSight guides you through the details, calculates a possible amount, and creates an editable German letter for your provider. Your data stays on your DOCSight system.

> This is a calculation and documentation aid, not legal advice or a promise that a provider or court will accept a claim.

## What the Assistant Covers

The built-in **DE · TKG compensation** module supports two independent claim types:

- **Complete outage:** compensation for confirmed full local calendar days without the contracted service under § 58(3) TKG.
- **Missed service or installation appointment:** compensation under § 58(4) TKG, even when there was no complete outage.

It does **not** treat slow, unstable, or reduced service as a complete outage. For performance shortfalls, use the official [Bundesnetzagentur Breitbandmessung](https://www.breitbandmessung.de/) procedure and DOCSight's [BNetzA integration](Features-BNetzA).

## Before You Start

For a complete-outage claim, have the following information ready:

- the date on which the provider received your fault report
- the report channel and ticket/reference, if available
- the outage and restoration dates
- the contractually agreed monthly fee
- which local calendar days were complete outages
- whether the provider actually made a replacement solution available on any day
- any credit already shown by the provider

For a missed-appointment-only claim, you only need the monthly fee and the number of service or installation appointments the provider missed. Do not count an appointment that you failed to attend. Leave the outage window blank.

## Five-Step Workflow

### 1. Start with an Outage Period or Missed Appointment

Open **Check possible compensation** in the DOCSight sidebar. The first page explains the two supported situations and what DOCSight will do for you.

For a complete outage, you can:

- enter the outage period manually, or
- let DOCSight search enabled local data such as Connection Monitor or Incident Journal for a possible outage period.

For a missed-appointment-only claim, leave the outage period blank and continue to the details.

A detected outage period is never accepted as a legal fact automatically. Check the dates and continue only with a period you recognize. An open incident or timeout sequence remains marked as ongoing; DOCSight does not infer a restoration date.

### 2. Confirm the Facts

Select **complete outage** only when the service was unavailable for the entire local calendar day. Confirm each day individually.

Important details:

- The date on which the provider received the fault report is **day 0**.
- If the fault is not resolved within two calendar days after receipt, the entitlement can begin on the following day: the **third calendar day after receipt**, shown as day index 3.
- Include the restoration day only when it was also a complete-outage day.
- Confirm a replacement solution only for a day on which the provider actually made one available.
- User responsibility, force majeure, and a legally permitted interruption exclude the outage calculation when confirmed.

A provider credit is recorded and classified separately as unclear, goodwill, fee reduction, or compensation. DOCSight does not subtract it automatically.

### 3. Review the Calculation

The shipped ruleset shows a daily breakdown with date, day index, basis, amount, rule reference, and rules version.

For complete outages, the current built-in rules calculate:

| Day index, with receipt date = 0 | Prospective amount |
|---|---|
| Day index 3 and 4 | The higher of **€5.00** or **10%** of the contractual monthly fee per confirmed day |
| Day index 5 and later | The higher of **€10.00** or **20%** of the contractual monthly fee per confirmed day |

For each missed service or installation appointment, the current built-in rules calculate the higher of **€10.00** or **20%** of the contractual monthly fee.

Percentage results are calculated in integer cents and rounded to the nearest cent using `ROUND_HALF_UP`. This rounding mode is a documented DOCSight calculation rule, not quoted statutory wording.

There is no DOCSight claim-period cap. When supporting PDF reports cover more than 90 days, DOCSight creates separate report links in at most 90-day chunks; that technical report limit does not truncate the compensation calculation.

### 4. Generate and Edit the Letter

After checking the calculation, generate the German provider letter. You may add your name, address, and customer or contract number, then edit the complete text before export.

If you change a claim fact, DOCSight invalidates the prior calculation and letter. Recalculate and generate the letter again before exporting.

### 5. Copy or Download

You can:

- copy the letter to the clipboard
- download it as an editable `.txt` file
- mark the local draft as completed
- open supporting report links when the Reports module is enabled

DOCSight does not send the letter, contact the provider, scrape a provider portal, or submit anything to an authority. Review the final text and send it yourself through the provider portal, email, or post.

## Optional Supporting Modules

The core workflow remains available when Reports, Evidence Journey, Incident Journal, Connection Monitor, or BNetzA are disabled.

When enabled, these modules can provide detected outage periods or evidence links:

- **Connection Monitor:** possible outage windows from local timeout data
- **Incident Journal:** possible periods from user-created incidents
- **Reports:** PDF evidence links, split into report-sized chunks where necessary
- **BNetzA:** the separate path for documented performance shortfalls

Supporting data remains evidence context. It never confirms a complete-outage day or legal eligibility for you.

## Storage and Privacy

- Drafts are stored locally in DOCSight's `docsis_history.db`.
- Normal history retention does not delete them; delete a draft explicitly when you no longer need it.
- Non-demo drafts are included in normal backup and restore.
- Demo-created drafts are marked server-side and removed from demo backup copies and demo cleanup.
- Export filenames contain no personal data, but the letter itself may contain your name, address, customer number, ticket reference, and outage details.
- Claim drafts and letters are not added automatically to LLM exports or PDF reports. Supporting report links point to separately generated evidence reports.

Treat exported letters and evidence packages as private documents and review them before sharing.

## Rules and Sources

Every calculation records its rules version and displays the source links used by that version. The initial built-in ruleset is `de-tkg58-2026.1`.

Inside DOCSight, open **Glossary → Rights under TKG § 57 and § 58** for a plain-language summary followed by an expandable German appendix containing the complete § 58 and § 57 Abs. 4.

Primary sources:

- [§ 58 TKG](https://www.gesetze-im-internet.de/tkg_2021/__58.html)
- [§ 57 TKG](https://www.gesetze-im-internet.de/tkg_2021/__57.html)
- [Bundesnetzagentur: Störung](https://www.bundesnetzagentur.de/DE/Vportal/TK/InternetTelefon/Stoerung/start.html)
- [Verbraucherzentrale: Internet- und Telefonstörungen](https://www.verbraucherzentrale.de/infothek/was-tun-bei-stoerungen-von-internet-und-telefon-38208)

See also [Filing a Complaint](Filing-a-Complaint) for the broader evidence and escalation workflow.

For authenticated endpoint details, see [API Reference: German TKG Compensation](API-Reference#german-tkg-compensation).
