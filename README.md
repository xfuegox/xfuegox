![Omar — IT operations and monitoring](./banner.svg)

## Hi, I’m Omar 👋

I build tools for on-call engineers. I’m especially interested in the few minutes around a shift change, when the next person needs to know what just happened and what to check first.

### Currently building · SentinelDesk AI

Two critical disk tickets are open on the same server. **Which one just arrived, and which alert goes with it?**

I built a browser demo with a simulated Kayako queue and Icinga alerts. Trigger a full disk and you’ll see one new ticket, `SD-0501`, matched to one alert, `MON-005`. Both IDs stay in the Markdown shift report even if the simulated AI service fails.

**[Try the interactive demo →](https://sentineldesk-ai.netlify.app/)** · [Read the sample shift report](https://sentineldesk-ai.netlify.app/verified-shift-report.md)

### What I’m testing next

In a separate test with fictional data, NVIDIA Nemotron suggested checking which disk volume had grown. My local checklist already covered that. I want to find out whether Grok can suggest a useful check I missed and explain it using only the alert at hand.

The demo uses fictional data and simulated AI analysis. The Grok adapter has been tested with mock responses.
