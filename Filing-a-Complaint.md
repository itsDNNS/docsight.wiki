# Filing a Complaint (Beschwerde einreichen)

## Overview

Report faults to your provider promptly and keep the ticket reference. You can add DOCSight records as supporting technical context while the provider investigates. Do not wait to finish collecting measurements before reporting a fault.

The legal guidance below concerns consumer contracts in Germany. Elsewhere, use your provider’s complaint process and the rules and dispute services for your country.

## Step 1: Build the Evidence Package

Use DOCSight's **File Complaint** feature:

1. Open **Cases** → **File Complaint** in the navigation, or start from the [Evidence Journey](Features-Evidence-Journey)
2. Choose the evidence period you want to cover. If you start from **Evidence Journey**, DOCSight keeps that exact incident or custom time window fixed for the complaint letter and PDF package.
3. Review the visible problem window and evidence readiness before generating anything. Use **Change problem window** to return to Evidence Journey instead of silently switching to a rolling period.
4. Check the evidence readiness checklist: it shows which evidence DOCSight has for the window. The letter contains the signal summary and, if included, the BNetzA measurement and the before/after comparison. The PDF also contains the speedtests, a Connection Monitor summary per target (samples, packet loss, average latency) and the journal entries of the period, each only when there is data and its module is on. Image attachments stay in a case's own PDF (**Download PDF Report** in the Incident Journal), which also has the Connection Monitor summary of the incident window
5. If you already ran a **Before/After Comparison**, enable it in the complaint dialog to attach the active comparison period, deltas, and health distribution
6. Click **Build evidence package**
7. Copy the generated letter text for your ISP ticket or download the PDF package
8. Optionally attach screenshots from DOCSight when your ISP portal accepts extra images

You can also open the complaint flow directly from the **Before/After Comparison** view via **Use in Complaint Letter** when you want to highlight degradation between two periods.

Opening **File Complaint** directly keeps the rolling-day selector. Before/after comparisons and BNetzA measurements are optional supporting evidence; they do not replace the selected report window.

## Step 2: Contact Your Provider

Use the support channel shown on your bill, in your customer account, or on the provider’s official website. Ask how to submit attachments if the fault form does not accept them.

### Official Support Pages

| Country | Provider support |
|---|---|
| Germany | [Vodafone](https://www.vodafone.de/hilfe/stoerung.html), [PŸUR](https://www.pyur.com/privat/service/stoerungshilfe), [eazy](https://eazy.de/support), [O2](https://www.o2online.de/service/), [1&1](https://hilfe-center.1und1.de/), [Telekom](https://www.telekom.de/hilfe/hilfe-bei-stoerungen), [NetCologne](https://www.netcologne.de/privatkunden/hilfe/) |
| Austria | [Magenta](https://www.magenta.at/hilfe-service) |
| Switzerland | [Sunrise](https://www.sunrise.ch/de/support) |
| United Kingdom | [Virgin Media](https://www.virginmedia.com/help) |
| United States | [Xfinity](https://www.xfinity.com/support), [Spectrum](https://www.spectrum.net/support) |

For other providers, start with their official support website or your account portal. Confirm current contact details there before sending personal documents.

### What to Include

- Customer or contract number and the affected service
- Dates, times, symptoms, and whether service failed completely or was slow or unstable
- Fault-report receipt, ticket references, agreed appointments, and previous replies
- Relevant contract speed information and the original Breitbandmessung protocol, if available
- A short DOCSight report or selected observations covering the problem period
- The action you want the provider to take, such as investigation, repair, or assessment of a claim

Keep copies of what you send and notes of calls. If you request a reply or set a deadline for repair, choose a reasonable period for the circumstances. A requested response deadline is not a statutory waiting period or a reason to delay fault reporting.

## Step 3: Understand Your Rights in Germany

### Performance Shortfalls: § 57(4) TKG

For significant, continuous or regularly recurring internet performance deviations established through a Bundesnetzagentur-provided or certified monitoring mechanism, § 57(4) TKG provides consumer rights to reduce the agreed fee or terminate early without a notice period. For fixed-line speed complaints, follow the official Breitbandmessung procedure and submit its protocol to your provider. See [BNetzA Integration](Features-BNetzA#how-to-get-a-measurement-protocol).

A reduction must reflect the difference between actual and agreed performance. The protocol does not calculate the reduction amount. Discuss the amount with your provider; a disputed claim may need civil enforcement. Sources: [§ 57(4) TKG](https://www.gesetze-im-internet.de/tkg_2021/__57.html) and [Bundesnetzagentur speed guidance](https://www.bundesnetzagentur.de/DE/Vportal/TK/InternetTelefon/Internetgeschwindigkeit/start.html).

Extraordinary termination is subject to § 314(2) BGB through § 57(4) TKG. Generally, the provider must first have an unsuccessful opportunity to remedy the breach within a deadline, or receive an unsuccessful warning. Statutory exceptions can dispense with that requirement, including circumstances justifying immediate termination after weighing both parties’ interests. A poor speed result alone does not automatically end the contract. Sources: [§ 314(2) BGB](https://www.gesetze-im-internet.de/bgb/__314.html) and [Bundesnetzagentur fault guidance](https://www.bundesnetzagentur.de/DE/Vportal/TK/InternetTelefon/Stoerung/start.html).

### Complete Outages and Missed Appointments: § 58 TKG

Report a fault to the provider first and cooperate with troubleshooting. § 58 addresses fault repair and, subject to its conditions and exclusions, compensation for complete service outages or service or installation appointments missed by the provider. This is separate from the speed-shortfall procedure. See [§ 58 TKG](https://www.gesetze-im-internet.de/tkg_2021/__58.html) and the [Bundesnetzagentur fault guidance](https://www.bundesnetzagentur.de/DE/Vportal/TK/InternetTelefon/Stoerung/start.html).

DOCSight’s [German TKG Compensation](Features-TKG-Compensation) assistant accepts your confirmed facts, calculates a prospective claim under § 58(3) or § 58(4), and prepares an editable German letter. It does not cover slow or reduced service. Compensation and fee reductions for the same outage are subject to statutory offsetting; do not assume they can be added together in full.

## Step 4: Escalation and Advice

### Regulatory Complaint

If the issue remains unresolved, use the contact form linked from the [Bundesnetzagentur fault guidance](https://www.bundesnetzagentur.de/DE/Vportal/TK/InternetTelefon/Stoerung/start.html) for help with provider obligations. Include your fault report, correspondence, timeline, and relevant attachments. This regulatory route does not grant termination or enforce your individual reduction or money claim.

### Voluntary Conciliation

After trying to reach agreement with the provider, you can apply to the [Bundesnetzagentur telecommunications conciliation service](https://www.bundesnetzagentur.de/DE/Vportal/Schlichtung/Schlichtung_TK/start.html), subject to its admission conditions. Participation is voluntary for both parties. The service proposes a settlement; it cannot compel payment or acceptance of its proposal.

### Individual Claims and Civil Enforcement

If no agreement is reached, disputed individual claims may need to be decided by a civil court. A [Verbraucherzentrale](https://www.verbraucherzentrale.de/beratung) or a lawyer can advise on the facts, procedure, and costs. Check the scope and price of advice with the service you choose.

DOCSight reports document technical observations as supplemental context. Their relevance and evidentiary weight depend on the facts and the decision-maker. Neither a DOCSight report nor an official measurement protocol binds a court or guarantees a reduction, compensation, or termination.

Outside Germany, consult your local consumer advice service or telecommunications regulator for the applicable complaint and dispute procedures.

## Protect Your Data

Review the generated letter, PDF, screenshots, and logs before sharing. Remove unrelated personal information and include only records needed for the complaint. Keep originals and your correspondence privately. Use the provider’s verified submission channel; avoid posting customer numbers, addresses, or unredacted reports in public discussions.

For help using DOCSight, visit [GitHub Discussions](https://github.com/itsDNNS/docsight/discussions). Questions about your legal claim should go to a suitable advice service.
