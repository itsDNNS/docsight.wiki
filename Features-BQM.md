# BQM Integration

DOCSight can fetch and archive daily broadband quality graphs from [ThinkBroadband BQM](https://www.thinkbroadband.com/broadband/monitoring/quality).

## What is BQM?

ThinkBroadband's Broadband Quality Monitor is an external service that measures your connection's latency, packet loss, and jitter from outside your network. This complements DOCSight's internal DOCSIS monitoring by showing what your connection looks like from the internet's perspective.

## Setup

1. Create a free BQM account at [thinkbroadband.com](https://www.thinkbroadband.com/broadband/monitoring/quality)
2. Get your BQM share URL (the `.png` graph link)
3. In DOCSight Settings, expand **ThinkBroadband BQM**
4. Enter your BQM share URL
5. Save

DOCSight fetches the graph daily and stores it for historical browsing.

## Gallery View

The BQM view in the sidebar shows archived graphs with date navigation. Browse back to see how your external quality looked on any given day.
