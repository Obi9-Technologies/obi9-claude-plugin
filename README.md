# Obi9 for Claude

Obi9 gives biotech investors and analysts sourced answers about public biotech and pharma companies, directly in Claude.

## What it does

This plugin connects Claude to the Obi9 MCP server and adds a skill that tells Claude when and how to use it. Ask about:

- Upcoming catalysts: readouts, PDUFA dates, and data presentations
- Clinical trials: design, status, endpoints, and changes over time
- What a company said in its SEC filings, press releases, and investor decks
- FDA approvals and drug labels
- Medical conferences and live earnings calls

Answers come from the Obi9 database and cite the source document.

## Requirements

You need an Obi9 account. Request access at [obi9tech.com](https://obi9tech.com).

## Use it

1. Install the plugin. On claude.ai, find **Obi9** under **Customize > Plugins**. In Claude Code:

   ```
   /plugin install obi9 --marketplace Obi9-Technologies/obi9-claude-plugin
   ```

2. Open the plugin's **Connectors** tab and connect **Obi9**. Sign in with your Obi9 account and select **Allow**.
3. Ask a question, for example:
   - "What are the upcoming catalysts for Vertex?"
   - "Summarize the phase 3 trials for tirzepatide."
   - "What did Moderna say about its pipeline in its latest 10-Q?"

## Data and privacy

The plugin contains only instructions and the connector address. It runs no code on your computer.

When Claude uses Obi9, it sends your question details (such as company names, tickers, and search terms) to the Obi9 server at `https://obi9tech.com/mcp`, signed in as your Obi9 account. Obi9 returns research data. Some tools read or change your own Obi9 settings (watchlists, alerts, Slack settings), and Claude changes them only when you ask.

Sign-in uses OAuth. Claude never sees your Obi9 password. You can disconnect at any time in Claude, or in Obi9 under Settings, Connections.

- Privacy policy: https://obi9tech.com/privacy-policy
- Terms of service: https://obi9tech.com/terms

## Limits

Obi9 provides research data. It does not give personal investment advice, and it does not place trades.

## Support

Email [info@obi9tech.com](mailto:info@obi9tech.com).

## License

MIT. See [LICENSE](LICENSE).
