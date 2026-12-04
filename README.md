# Invyte take-home: AI Engineer, Agent Systems

Thanks for taking the time to do this. It should take about **6–8 hours**, and you have **5 days** from the moment you pressed Start.

## The problem

A team wants to know what's happening at IT companies in Hyderabad and Bengaluru without reading the news every day. Build a **multi-agent system** that watches the companies in [`companies.json`](./companies.json) and tells the team what changed.

1. **Watch different signals.** Track each company across signals such as news, hiring, funding, partnerships and deals.
2. **Use several agents.** Give different signals to different agents, and design how they work together: what runs when, how findings are checked and merged (two sources often report the same event), and what happens when an agent or a source fails.
3. **Send a summary.** Deliver a digest of what changed by email or Slack.
4. **No repeats.** Running the system twice must not send the same alert twice.

## Ground rules

- **Any language, framework and model provider.** This folder is empty on purpose: the design is yours.
- **We don't provide API credits.** Free tiers or a local model are fine. You can use saved samples instead of live data, as long as your README says why.
- **We judge the architecture, not the amount of data.** A small, well-designed system beats a large, fragile one.

## Use AI

We expect you to use AI coding tools: Claude Code, Codex, Cursor, Copilot, whatever you like. We want to see how you direct them and how you check what they produce, so keep your session log.

## What to hand in

In Invyte, on the take-home step:

1. **Code repo:** a link to your repository, public or shared with us. Its README explains your architecture (a diagram helps), your decisions, and how to run it.
2. **Demo:** a 3–5 minute screen recording of a run.
3. **Sample digest:** one summary your system produced, as it was sent.
4. **AI session log:** exported from the tool you used.

## How we review it

| Area | What we look for |
| --- | --- |
| Agent design | Each agent has a clear job, clear inputs and outputs, and tools with clear contracts. |
| Working together | How agents hand work to each other and how findings from different sources are checked and merged. |
| Failures | One agent or source failing doesn't break the run, and you can see what failed and why. |
| No duplicates | A second run sends nothing already sent. |
| Cost and time | Each run's model calls, time and cost are bounded and visible. |
| Quality | The digest is useful to a person, and you have some way of checking that it's right. |
| Working with AI | Your session log shows you steering the tools and catching their mistakes. |

Shortlisted candidates walk us through their work in person, in Hyderabad.
