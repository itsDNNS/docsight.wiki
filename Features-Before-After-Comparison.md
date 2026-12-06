# Before/After Comparison

Compare two time periods side by side to show whether your line quality improved or degraded after a change, outage, technician visit, or modem reboot.

## What It Does

The comparison view uses the same signal history as Signal Trends, but evaluates two explicit periods at once instead of one rolling day/week/month window.

Use it when you want to answer questions like:

- Did my line get worse after a maintenance window?
- Are evenings consistently noisier than mornings?
- Did a technician visit actually improve the connection?
- Do I have stronger evidence for an ISP complaint than a single screenshot?

## Inputs

You can compare:

- preset ranges such as yesterday vs today or last week vs this week
- two fully custom start/end periods

Each period is analyzed with the same DOCSIS metrics used elsewhere in DOCSight, including downstream power, upstream power, SNR/MER, and error counters.

A row of chips picks the comparison (a list on phones): **Yesterday vs Today**, **Last Week vs This Week**, **Peak vs Off-Peak Today** (18:00 to 22:00 against 02:00 to 06:00), **Around a case**, and **Custom**. Opening the view runs the default comparison right away, and choosing a chip runs it immediately. Below the chips, **Period A** and **Period B** show their dates and times; **Adjust times** switches to **Custom** with the date fields, which use **Compare**. The start and end fields show and accept your browser's local time and are converted to UTC for the comparison.

**Around a case** appears when the [Incident Journal](Features-Incident-Journal) has cases with a start date. Pick the case from the list: Period A is the 7 days before the case, Period B the case window (up to now for an open case).

The chosen comparison is part of the address, for example `#comparison?preset=last_this_week`, so a link reopens it. **Around a case** is not kept in the link.

## Output

The view highlights the differences between both periods with:

- summary cards for each period
- delta values for key metrics
- per-period health distribution
- responsive charts and tables that stay usable on mobile screens

This makes it easier to show that a problem is persistent, time-bound, or clearly worse than before.

The uncorrectable-error chart shows new errors per interval for both periods, counted from each period's start so the bars line up, instead of the cumulative counter. The delta table compares how much the counter grew within each period; a period with a single reading shows `-`, because growth needs two readings.

## Use It as Evidence

The comparison view is directly integrated with the complaint workflow.

When a comparison is active, use **Use in Complaint Letter** to open the complaint dialog with the selected comparison attached. The generated letter and technical PDF can include:

- the compared time ranges
- the measured deltas
- the per-period health distribution

That is useful when you need to document a before/after change instead of just attaching isolated screenshots.

## Related Features

- [Signal Trends](Features-Signal-Trends) for rolling ranges from 1 hour to 90 days
- [Correlation Analysis](Features-Correlation-Analysis) to line up signal changes with speedtests and event log entries
- [Filing a Complaint](Filing-a-Complaint) to generate the final ISP letter and PDF evidence package
