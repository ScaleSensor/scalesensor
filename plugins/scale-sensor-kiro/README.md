# Scale Sensor power for Kiro

Bring your app reviews, refunds, revenue and ad results into [Kiro](https://kiro.dev). Ask what users complain about, find the cause in your code, and see how your apps are doing. The answers come from your own [Scale Sensor](https://scalesensor.com) workspace.

This power can only view data. It cannot refund, reply, delete, report or change a campaign.

## What you need

- A Scale Sensor account, with at least one Sensor set up. You can [start free](https://scalesensor.com).
- The connection comes with every Scale Sensor plan. Some detail, such as some revenue splits, depends on your plan.
- ROAS Sensor is in beta. The other Sensors in this power are not.

## Install

1. In Kiro, open **Kiro Settings** in the left bar, then **Powers**, and choose **Add Custom Power**.
2. Choose **Import power from a repository URL** and paste `https://github.com/ScaleSensor/scalesensor/tree/main/plugins/scale-sensor-kiro`.
3. Under **MCP Servers**, choose **Authenticate** next to the Scale Sensor connection, then **Open**. If you see **Retry** instead, trust the project folder first.
4. Sign in to Scale Sensor in your browser, check what you share, then allow the connection. You do not need an API key.

## What you can ask

- What are users complaining about this week, and where is it in this code?
- Why did our App Store rating drop?
- How did my apps do last month compared with the month before?
- Which app has the most refund requests, and why?
- Which ad campaigns are losing money?

## What is inside

| Part | What it does |
|---|---|
| `mcp.json` | Connects to `https://core.scalesensor.com/mcp/read`, which has nine tools that only read data |
| `skills/fix-review-complaints` | Finds the main complaints in your reviews and the code behind them |
| `skills/app-business-report` | Writes a short report for a period |
| `dev.kiro/INSTRUCTIONS.md` | Tells Kiro which tool answers which question |

## Your data

Sign-in uses OAuth. Kiro gets the data it asks for from your workspace, within the access you allow. Emails and phone numbers in review text are masked. You can disconnect at any time on the AI connections page in Scale Sensor.

- [Privacy Policy](https://scalesensor.com/privacy)
- [Terms](https://scalesensor.com/terms)

## Support

- Guide: [scalesensor.com/mcp](https://scalesensor.com/mcp)
- Email: [hello@scalesensor.com](mailto:hello@scalesensor.com)
