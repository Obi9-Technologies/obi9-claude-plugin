# Obi9 for Claude

Obi9 gives biotech investors and analysts sourced answers about public biotech and pharma companies, directly in Claude.

## What it does

The plugin allows full users of the Obi9 platform to access the data via Claude.

## Requirements

You need an Obi9 account. Request access at [obi9tech.com](https://obi9tech.com).

## Use it

1. Install the plugin:
   - **claude.ai:** go to **Customize > Plugins**, find **Obi9**, and select **Install**.
   - **Claude Code:** run

     ```
     /plugin install obi9 --marketplace Obi9-Technologies/obi9-claude-plugin
     ```

2. Open the plugin's **Connectors** tab and connect **Obi9**. Sign in with your Obi9 account and select **Allow**.
3. Ask a question, for example:
   - "Did anything material happen today to my stocks?"
   - "Summarize the phase 3 trials for tirzepatide."

## What the Obi9 tools can change, send, or delete

Most Obi9 tools only read research data. These tools act on your own Obi9 account, and all of them are marked as writing data:

- **Watchlists (`update_watchlist`):** create, rename, copy, and **delete** your watchlists, and add or remove companies. A deleted watchlist can be restored.
- **Shortlist (`update_shortlist`):** star or unstar trials and drugs. This changes what your daily emails lead with, and an unstar cannot be undone from Claude.
- **Metric alerts (`update_metric_alerts`):** create, update, and **delete** your price, market cap, and enterprise value alerts.
- **Email alerts (`update_alert_settings`):** turn alert emails on or off, set how often digests are **sent**, and choose where alerts are delivered, including Slack.
- **Slack (`update_slack_settings`):** choose the Slack channels where your Obi9 sessions and alerts are **posted**, and turn session sync on or off.
- **Reset settings (`settings_reset_defaults`):** reset your Obi9 settings to the defaults. A snapshot is saved, so a reset can be undone.
- **Live calls (`live_calls`):** set or cancel a watch on a live call, which **sends** you an email or a Slack message when a topic is mentioned.
- **Support (`contact_support`):** **sends** a message to the Obi9 support team. It creates a support ticket, which emails Obi9 staff and you. This cannot be undone.

These tools act only on your own account. No tool makes payments, moves money, places trades, publishes content, or changes who can access your account.

## Data and privacy

The plugin contains only instructions and the connector address. It runs no code on your computer.

When Claude uses Obi9, it sends your question details (such as company names, tickers, and search terms) to the Obi9 server at `https://obi9tech.com/mcp`, signed in as your Obi9 account. Obi9 returns research data. Some tools read or change your own Obi9 settings (watchlists, alerts, Slack settings). Tools that change your Obi9 settings are marked as writing data, so Claude can ask for your approval before using them.

Sign-in uses OAuth. Claude never sees your Obi9 password. You can disconnect at any time in Claude, or in Obi9 under Settings, Connections.

- Privacy policy: https://obi9tech.com/privacy-policy
- Terms of service: https://obi9tech.com/terms

## Limits

Obi9 provides research data. It does not give personal investment advice, and it does not place trades.

## Support

Email [info@obi9tech.com](mailto:info@obi9tech.com).

## License

MIT. See [LICENSE](LICENSE).
