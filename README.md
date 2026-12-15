![Omar — IT operations and monitoring](./banner.svg)

## Hi, I’m Omar 👋

I build tools for on-call engineers. The moment I care about most is the shift change. Someone opens a queue full of tickets and has to figure out what changed while they were away.

### SentinelDesk AI

**Two critical disk tickets. Same server. Which one is new?**

I built a browser simulator to make that question easy to check. It uses a fictional Kayako queue, simulated Icinga alerts and a local set of rules. You can try it without an account or an API key.

**[Try the simulator →](https://sentineldesk-ai.netlify.app/)** · [Watch the 76-second walkthrough](https://sentineldesk-ai.netlify.app/walkthrough.mp4) · [English subtitles](https://sentineldesk-ai.netlify.app/sentineldesk-demo-en.srt)

[![SentinelDesk demo showing ticket SD-0501 matched to alert MON-005](https://sentineldesk-ai.netlify.app/cover.webp)](https://sentineldesk-ai.netlify.app/)

### A shift handoff you can verify

| What the next engineer asks | What the demo shows |
| --- | --- |
| What just came in? | `SD-0501` is new. `SD-0001` was already open. Both still need attention. |
| Which alert matches? | Only `MON-005` matches the server and issue type within ±5 minutes. |
| What if the AI service fails? | Local rules keep the ticket and alert IDs together in the [Markdown report](https://sentineldesk-ai.netlify.app/verified-shift-report.md). |

<details>
<summary><strong>Reproduce the result in your browser</strong></summary>

1. Open the [demo](https://sentineldesk-ai.netlify.app/) and select **Try the simulator**.
2. Choose **Simulate a full disk**. Leave the default time window at ±5 minutes.
3. Select **Simulate API failure** and check that the local fallback still cites only `MON-005`.
4. Close the ticket, open **Shift report** and download the Markdown. Look under **Detected arrivals** for the new ticket.

You can also paste CSV or JSON into the simulator for local testing. The [integration notes](https://sentineldesk-ai.netlify.app/#integrations) explain which connections are simulated or experimental.

</details>

### Technologies I use

| Area | Tools | What I use them for |
| --- | --- | --- |
| Application | **Next.js · React · JavaScript · Tailwind CSS** | Build the ticket queue, filters and incident details. |
| Testing | **Node.js · jsdom · Playwright** | Check matching rules, keyboard navigation and mobile layouts. |
| Delivery | **esbuild · Netlify** | Package the standalone demo and host the public walkthrough. |

### Architecture of the browser demo

![Simulated Kayako and Icinga data feed local matching rules. The shift report keeps both IDs independently of the optional simulated analysis.](./sentineldesk-architecture.svg)

The browser decides which alerts match before analysis starts. You can turn on **Simulate API failure** and still export the same evidence. No live help desk or monitoring account is connected.

### Where AI could help

The demo simulates AI analysis. In [one separate live test](https://sentineldesk-ai.netlify.app/nemotron-run.json) with fictional data, NVIDIA Nemotron via OpenRouter suggested checking which volume had grown. My local checklist already covered that.

My next question for Grok is whether it can suggest a useful check I missed and explain why it matters using only the matching alert. I’ve tested the adapter with mock responses. I haven’t received a live Grok answer yet.

### Roadmap

| Stage | Goal | How I’ll check it |
| --- | --- | --- |
| **Done** | Keep shift reports available during an outage. | Verified that the same ticket and alert IDs survive a simulated failure and appear in the export. |
| **Next** | Compare Grok with the local checklist on the same fictional incident. | Look for one useful new check grounded in `MON-005`. Reject extra citations and unsupported claims about the cause. |
| **Planned** | Test more cases with the local webhook simulator. | Replay duplicate alerts and alerts outside the time window, then check which ones reach the report. |
| **Exploring** | Add read-only connectors for ticketing and monitoring tools. | Start with sample data and compare the results with the simulator before connecting a live system. |

[See which integrations are simulated, experimental or planned →](https://sentineldesk-ai.netlify.app/#integrations)
