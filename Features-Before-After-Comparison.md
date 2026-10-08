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

> **Main branch (`latest`):** opening the view runs the default preset comparison right away, and choosing another preset runs it immediately; custom periods still use **Compare**. The start and end fields show and accept your browser's local time and are converted to UTC for the comparison.

## Output

The view highlights the differences between both periods with:

- summary cards for each period
- delta values for key metrics
- per-period health distribution
- responsive charts and tables that stay usable on mobile screens

This makes it easier to show that a problem is persistent, time-bound, or clearly worse than before.

> **Main branch (`latest`):** the uncorrectable-error chart shows new errors per interval for both periods, counted from each period's start so the bars line up, instead of the cumulative counter. The delta table still compares the totals.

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
