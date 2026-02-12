# Signal Trends

Interactive charts showing your connection quality over time, with DOCSIS reference zones for context.

## Views

Three time ranges available as tabs:
- **Day**: Last 24 hours (most detailed)
- **Week**: Last 7 days
- **Month**: Last 30 days

## Charts

| Chart | What it shows |
|---|---|
| **DS Power** | Downstream power level over time with good/marginal/poor zones |
| **US Power** | Upstream transmit power with threshold zones |
| **SNR** | Signal-to-noise ratio with warning and critical thresholds |
| **Errors** | Correctable and uncorrectable error counts |

All charts include DOCSIS reference zones as colored background areas so you can immediately see when values crossed a threshold.

## Chart Zoom

Click the expand icon (⛶) in the top-right corner of any chart to open a full-screen modal with a re-rendered, larger chart. Same reference zones apply. Close with Escape or clicking outside the modal.

## Powered by Chart.js

Trend charts use [Chart.js](https://www.chartjs.org/) for interactive rendering with hover tooltips showing exact values at any point in time.
