# AI / LLM Export

Generate a structured markdown report of your connection status for analysis by tools like ChatGPT, Claude, or Gemini. The export is prepared locally in DOCSight first, so you can review and redact it before copying or downloading anything.

## How to Use

1. Open **Cases** → **AI Export** in the navigation
2. Choose the export scope:
   - **Full**: wider context across data sources, recent events, and journal context
   - **AI analysis**: a smaller package focused on the data most useful for troubleshooting
3. Review the included and excluded data categories
4. Use the redaction controls for IP addresses, hostnames, and customer/account details
5. Check the approximate output size
6. Copy the redacted text or download it as a markdown file

The preview, clipboard copy, and downloaded file use the same redacted output. Closing the modal clears the generated preview state.

## What's Included

The export is a self-contained markdown document with tables and context an LLM can read without needing direct access to your DOCSight instance.

| Section | Content |
|---|---|
| **Overview** | ISP name, modem-reported connection speed, current health status, active issues |
| **Summary** | Aggregated downstream/upstream metrics: channel count, power, SNR, error totals |
| **Downstream Channels** | Per-channel table with frequency, power, SNR, modulation, DOCSIS version, error counters, and health |
| **Upstream Channels** | Per-channel table with frequency, power, modulation, multiplex type, DOCSIS version, and health |
| **Events** | Events from the last 48 hours in full mode or 6 hours in update mode, with severity, type, and message |
| **Speedtest Results** | Recent download, upload, ping, jitter, and packet-loss results |
| **Incident Journal** | Full mode can include documented entries and incident context |
| **Reference Values** | DOCSIS thresholds so the receiving tool understands what DOCSight considers good or bad |

Speedtest results and modem diagnostics remain independent observations. The export does not assign a nearby modem snapshot's health to a speedtest. The 48-hour and 6-hour windows apply to events, not to every source in the report. The `/api/export` response remains a JSON object with a `text` field.

## Privacy and Redaction

DOCSight does not send this export to an AI provider. It generates the text in your browser from your local DOCSight instance. You decide what to copy or download.

The modal can redact:

- IP addresses, including common IPv4 and IPv6 forms, shortened IPv6 addresses, and prefixes such as `2001:db8::/48`
- local hostnames
- customer, account, subscriber, and email-like values; a detected email address is replaced as a whole

Redaction is designed for sharing troubleshooting context, not for legal anonymization. Review the preview before pasting it into any external tool.

## Built-In Analysis Prompt

The export ends with practical questions for the receiving tool:

1. Overall connection health assessment
2. Channels that need attention, with reasons
3. Interpret reported error counts without inferring error rates unless a measurement interval and denominator are available
4. Specific recommendations to improve connection quality

Use the answer as a second opinion. DOCSight remains the source of truth for the raw local data.
