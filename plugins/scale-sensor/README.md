# Scale Sensor

Ask questions about your app business in plain words: reviews, refunds, revenue and ad returns. The answers come from your own [Scale Sensor](https://scalesensor.com) workspace.

This plugin can only view data. It cannot refund, reply, delete, report or change a campaign.

## What you need

- A Scale Sensor account, with at least one Sensor set up. You can [start free](https://scalesensor.com).
- The connection comes with every Scale Sensor plan. Some detail, such as revenue by country, depends on your plan.

## Connect

1. Install the plugin.
2. Sign in to Scale Sensor when you are asked. You do not need an API key.
3. Check what you share, then allow the connection.

## What you can ask

- How did my business do last month compared with the month before?
- What are people complaining about in my reviews this week?
- Which app has the most refunds, and what are the latest requests?
- Which countries bring in the most revenue?
- Are any of my ad campaigns losing money?

## Tools

All nine tools only read data.

| Tool | What it answers |
|---|---|
| `scalesensor_get_overview` | Headline figures from every Sensor you use |
| `aireview_get_insights` | Ratings, topics, and what people praise or complain about |
| `aireview_search_reviews` | Reviews that match your question |
| `refund_get_overview` | Refund totals by app |
| `refund_search_requests` | Recent refund requests |
| `revenue_get_summary` | Revenue totals |
| `revenue_get_breakdown` | Revenue by app, country and more |
| `roas_get_performance` | Ad spend and what it brought back |
| `roas_list_alerts` | Ad alerts that need attention |

## MCP server

```json
{
  "mcpServers": {
    "scale-sensor": {
      "type": "http",
      "url": "https://core.scalesensor.com/mcp/read"
    }
  }
}
```

Sign-in uses OAuth. There is no key or secret to fill in.

## Help

- Guide: [scalesensor.com/mcp](https://scalesensor.com/mcp)
- Email: [hello@scalesensor.com](mailto:hello@scalesensor.com)
- [Privacy policy](https://scalesensor.com/privacy) and [terms](https://scalesensor.com/terms)
