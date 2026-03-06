# Requesting Modem Support

Before opening a modem support request, please follow this guide to collect the data we need. Building a driver for a new modem requires understanding how its web interface communicates -- every manufacturer and even every ISP firmware variant can use completely different APIs. A HAR capture gives us that information without guesswork.

## Step 1: Access Your Modem's Web Interface

Open a browser and navigate to your modem's management page. Common addresses:

- `http://192.168.0.1`
- `http://192.168.100.1`
- `http://192.168.178.1`
- `https://192.168.0.1` (some modems use HTTPS)

If you run your modem in bridge mode, the address might be different. Check the label on your modem or your ISP's documentation.

Log in with your credentials. Default credentials are usually printed on the modem label.

## Step 2: Find the DOCSIS Status Page

Navigate to the page that shows your **downstream and upstream channel data**. This page typically shows a table with columns like frequency, power level, SNR/MER, modulation, and error counts. The exact location varies by modem:

- Arris: Status -> Connection
- Netgear: Cable Connection
- Sagemcom: Internet Connectivity -> DOCSIS -> RF Parameters
- Technicolor/Compal: Status -> DOCSIS WAN

## Step 3: Capture a HAR File

A HAR (HTTP Archive) file records all network traffic between your browser and the modem. This shows us the exact API endpoints, authentication flow, and response format.

### Chrome

1. Press **F12** to open Developer Tools
2. Click the **Network** tab
3. Make sure recording is active (red dot in the top left)
4. Check **Preserve log** so navigation doesn't clear the list
5. Refresh the DOCSIS status page (F5)
6. Wait for the page to fully load
7. Right-click anywhere in the request list -> **Save all as HAR with content**

### Firefox

1. Press **F12** to open Developer Tools
2. Click the **Network** tab
3. Check **Persist Logs** (gear icon)
4. Refresh the DOCSIS status page (F5)
5. Wait for the page to fully load
6. Click the gear icon -> **Save All As HAR**

## Step 4: Redact Sensitive Data

**This is important.** The HAR file may contain passwords, session tokens, MAC addresses, serial numbers, or IP addresses. Open the `.har` file in a text editor and search for:

- Your modem password (replace with `REDACTED`)
- MAC addresses like `AA:BB:CC:DD:EE:FF` (replace with `00:00:00:00:00:00`)
- Serial numbers (replace with `REDACTED`)
- Your public IP address if visible (replace with `0.0.0.0`)

Session tokens and cookies are fine to leave in -- they expire quickly and only work on your local network.

## Step 5: Take a Screenshot

Take a screenshot of the DOCSIS status page showing the channel table. This helps us understand the visual layout and verify our parsing matches what you see.

Again, redact any MAC addresses, serial numbers, or public IPs visible in the screenshot.

## Step 6: Find Your Firmware Version

Look for a "Device Info", "About", or "Status" page in the modem's web interface. Note down:

- **Model number** (e.g., F@st 3896, CM3000, TC4400)
- **Firmware/software version** (e.g., `LG-RDK_6.9.35`, `V1.02.06`)
- **Hardware version** if shown

The firmware version matters because ISPs ship custom firmware builds that can change the API entirely. The same modem model from two different ISPs might need completely different drivers.

## Step 7: Open the Issue

Go to [New Modem Support Request](https://github.com/itsDNNS/docsight/issues/new?template=modem_support.yml) and fill in the form. Attach your redacted HAR file and screenshot.

## Why We Need All This

Cable modem web interfaces are not standardized. Some use REST APIs with JSON, some embed data as JavaScript variables in HTML pages, some require encrypted authentication with device-specific keys. The same modem model can behave differently depending on which ISP's firmware it runs. Without a HAR capture, we'd have to guess how the API works, and there are too many possible variations to get it right without seeing the actual traffic.

## Troubleshooting

**"I can't access the modem web interface"**
If your modem is in bridge mode, it might only be reachable on a secondary IP (often `192.168.100.1`). Some modems need you to be connected directly via Ethernet rather than Wi-Fi.

**"The HAR file is very large"**
That's normal. Modem web interfaces sometimes load many small resources. Just upload it as-is.

**"My modem doesn't show a DOCSIS status page"**
Some ISP firmware hides the detailed DOCSIS channel data from users. Mention this in the issue -- there might be alternative ways to access the data (SNMP, hidden pages, etc.).
