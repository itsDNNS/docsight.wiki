# LLM Export

Generate a structured markdown report of your current connection status, optimized for analysis by AI tools like ChatGPT, Claude, or Gemini.

## How to Use

1. Go to **Data Export** in the sidebar
2. Click the LLM Export button
3. Copy the generated text
4. Paste it into your preferred AI tool

## What's Included

The export contains:
- Connection overview (ISP, tariff, health status, issues)
- Summary table with aggregated metrics
- Full downstream channel table (power, SNR, modulation, errors, DOCSIS version, health per channel)
- Full upstream channel table (power, modulation, multiplex, DOCSIS version, health per channel)
- DOCSIS reference values for context
- Analysis prompt asking the AI to assess health, identify problematic channels, analyze error rates, and provide recommendations

## Example Prompt

The export ends with specific questions for the AI:
1. Overall connection health assessment
2. Channels that need attention (with reasons)
3. Error rate analysis and whether it indicates a problem
4. Specific recommendations to improve connection quality

This gives you a second opinion on your connection data from an AI that understands DOCSIS parameters.
