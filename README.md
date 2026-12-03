# GoHighLevel AI sales agent: what Voice AI, Conversation AI and Agent Studio actually do, what each layer costs, and when CloseBot is worth adding (full plan comparison)

GoHighLevel's AI sales agent is three products sold as one idea: Voice AI answers the phone, Conversation AI handles SMS and web chat, and Agent Studio decides which of the two fires next. The platform starts at $97/month, the AI Employee add-on is quoted at $97/month on top of that, and Agent Studio bills per AI response. If your actual goal is "every new lead gets a reply within minutes on SMS, Instagram or web chat, gets qualified, and lands in a calendar," the piece you're missing is a dedicated text agent. CloseBot's Business Core plan is $97/month, connects to a HighLevel sub-account over OAuth, and runs the conversation logic for you.

> **Quick pick:** Testing the idea on one client? Start on CloseBot's free plan (100 AI replies) and only pay once a flow books appointments. One business running its own setter: **Business Core at $97/mo, or $81/mo billed yearly**. Agency with several client sub-accounts and re-billing: **Agency Core at $397/mo ($331 yearly) plus $0.012 per message**. If all you need is someone to answer inbound calls, GoHighLevel's Voice AI alone covers it and you can stop reading here.
>
> 👉 [Start on CloseBot's free plan and see the reply cap for yourself](https://app.closebot.com/a?fpr=li87)

## CloseBot plans, side by side

CloseBot is a text sales agent, not a phone system. It reads incoming conversations on the channels a connected HighLevel sub-account supports, replies according to a visual job flow, updates contact records, tags, custom fields and the calendar, and hands the thread to a human whenever you tell it to. Every plan connects an unlimited number of accounts; what changes is reply volume, per-message billing and agency tooling.

| Plan | Best for | Price | Billing | Get started |
| --- | --- | --- | --- | --- |
| **Free** | One flow, one client, proof of concept | $0 | Free for as long as you stay at or under 100 messages | [Open a free CloseBot account](https://app.closebot.com/a?fpr=li87) |
| **Business Core** | A single business running its own AI setter; message costs included up to the plan limit | $97/mo, or $81/mo billed yearly | Monthly or yearly, 7-day trial on paid plans | [Start Business Core](https://app.closebot.com/a?fpr=li87) |
| **Agency Core** | Agencies with multiple client sub-accounts; re-billing and a white-label client portal | $397/mo, or $331/mo billed yearly, **plus $0.012 per message** | Monthly or yearly, 7-day trial | [Start Agency Core](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87) |

Two billing details worth reading before you pick. On business plans, message costs sit inside the subscription until you cross the limit; past that you can switch on wallet-based overage protection so a busy week doesn't stall the agent. On the agency plan, the $0.012 per message is a cost you're expected to re-bill to clients, which is why the plan ships with white-labeling and a client portal. CloseBot's plan page also advertises upper tiers with 50+ extra templates and reply caps up to 100k, but those feature lines don't come with a clean public price, so confirm the tier above Agency Core inside the app's subscription screen before you commit.

One more quirk: a message counts as one segment, unless you use the Agent Node with the unlimited option unlocked (many tools, unlimited instruction size). Then you're billed on token costs, and a single reply can consume more than one segment.

## What GoHighLevel itself charges, and why it isn't either/or

This table is here to stop a common misreading. These are platform and add-on fees, not alternatives to CloseBot. Most agencies pay the platform fee and CloseBot at the same time.

| Item | What it covers | Price | Watch out for |
| --- | --- | --- | --- |
| Starter | CRM, funnels, workflows, calendars, pipelines, Conversation AI, white-label, snapshots | $97/mo | One location |
| Unlimited | Everything in Starter plus unlimited sub-accounts, contacts and users, branded desktop app, custom domains | $297/mo | Still a platform fee, no AI responses bundled |
| AI Employee Unlimited | Voice AI (inbound), Conversation AI, Reviews AI, Content AI, Ask AI | $97/mo, per third-party breakdowns | Does **not** include Agent Studio |
| Agent Studio | Visual AI decision workflows that orchestrate Voice AI and Conversation AI | Billed per AI response, on top of everything above | Volume adds up across many sub-accounts |

The $97/month AI Employee figure and the per-response Agent Studio charge come from a GoHighLevel-focused breakdown rather than GoHighLevel's own pricing page, so treat the number as indicative and check it in your account before you build something with dozens of decision nodes. The structural point holds either way: there are three separate meters, and the one people forget is the third.

## What the built-in AI sales agent actually does

**Voice AI** is set up in five moves: `Settings > AI Agents > + Create Agent`, fill in agent name, business name, voice and opening line; open the Phone and Availability tab to bind a number and set working hours plus a fallback; choose Basic mode and tick the fields to collect (name, service type, and so on) or Advanced mode and write a full prompt; connect Google Calendar or HighLevel's native calendar so the agent offers real slots and triggers confirmation SMS/email and reminder workflows; then watch call summaries, transcripts, triggered workflows and contact field updates after go-live. It defaults to Inbound Call Automation.

**Conversation AI** has an AI-assisted builder. Enable `Conversation AI: Build with AI` under `Settings → Labs`, then go to `AI Agents → Conversation AI → Create Agent → Create with AI → Start with AI`, describe what you want in plain language, and it configures channels, working hours, reply delays, appointment booking, human handoff, knowledge base links and the opening message. It asks follow-up questions when it needs a calendar or a handoff recipient. Nine templates cover Booking, Lead Capture, Follow-up and Support, which is a reasonable place to start if you've never written a prompt for a sales conversation.

**Agent Studio** is the orchestration layer, and it behaves differently from a standard workflow. A normal workflow runs a fixed line: form submitted, send SMS, wait two hours, send another. Agent Studio reads message history, lead score, contact data and time since last contact, then picks the branch. The example GoHighLevel uses: a Facebook lead comes in, and if they replied positively the AI pushes toward booking; if they've gone quiet for four days it fires a Voice AI call instead of another text; if they said they're not interested it pauses everything and tags them for a 90-day re-engagement. Triggers include new lead, form submission, tag added, missed call and pipeline stage change; you configure AI decision nodes, action nodes, a knowledge base and escalation rules.

## Two things that go wrong at launch

**The agent doesn't switch itself on.** GoHighLevel's own help documentation is blunt about this: creating or saving an agent does not activate it. You have to enable the appropriate mode, and outbound messaging has to be turned on separately. Agencies lose days to this, convinced the AI is broken when it's simply off.

**Outbound calling is not a shipped feature.** GoHighLevel's step-by-step Voice AI tutorial says the agent is designed for inbound call automation and that outbound calling "may be available in future updates." The AI call agents marketing page carries a broader headline about inbound and outbound calls. When a product's own tutorial and its landing page disagree, plan around the tutorial. Build your follow-up logic assuming the AI answers calls and doesn't place them.

## Where CloseBot earns its $97

CloseBot's own materials describe it as a text sales agent that does not make phone calls. That limitation is the useful part of the positioning: it tells you exactly how to pair the two. Voice AI handles the phone, CloseBot handles everything typed, and neither pretends to do the other's job.

The integration is an OAuth connection from a HighLevel sub-account, which becomes a "Source" in CloseBot. On top of that source you stack a Persona (tone, goals, constraints) and a Job Flow (the visual, branching conversation logic with Agent Nodes for tools). Booking queries the connected calendar for actual availability rather than relying on times typed into a prompt, which is the difference between an agent that offers 2pm because it's free and one that offers 2pm because you wrote "we're open at 2pm." There's also a Sales Intelligence Pixel tied to each source for tracking.

Channel coverage, per CloseBot, follows whatever the connected account supports: SMS, email, web chat, Facebook Messenger, Instagram and WhatsApp. Conversations land in one inbox, and a human can pause the AI on any thread, type a reply, then hand it back.

## CloseBot vs GoHighLevel's native Conversation AI

|  | Native Conversation AI | CloseBot |
| --- | --- | --- |
| Where it runs | Inside HighLevel | Separate platform, OAuth to each sub-account |
| Phone calls | Voice AI, inbound only | None |
| Conversation logic | Prompt and settings based | Visual job flows with nodes and personas |
| Complex branching | Workable, gets cramped | Built for multi-branch qualification |
| Calendar booking | Through HighLevel calendars | Queries real availability on the connected calendar |
| Activation | Manual, per mode | Runs once the source and flow are live |
| Billing | Inside AI Employee / platform fees | Own subscription plus per-message costs |
| Setup time | Under an hour for a simple agent | Often several hours for a full build |

## Which one you actually need

**Only inbound calls, one location.** GoHighLevel Voice AI on Starter is enough. Bind a number, write the prompt, connect the calendar, done. Adding a text agent buys you nothing if nobody texts you.

**SMS and web chat leads, simple qualification, one business.** Build a Conversation AI agent from the Booking or Lead Capture template, enable it, test it. Free to try, and you'll learn whether your lead flow is simple enough to live inside HighLevel before spending anything else.

**Multiple channels, multi-step qualification, rescheduling, several client sub-accounts.** This is where the native builder starts to feel like writing branching logic in a text box. CloseBot's Business Core at $97/month is the same money as the AI Employee add-on and replaces the part you'd otherwise hand-build; Agency Core at $397/month makes sense once you're re-billing clients and want the portal and white-labeling.

Before you pay, confirm three things: that the 7-day trial on paid plans covers the build time you need (a full flow with personas and booking logic is not an afternoon), that you know your monthly message volume well enough to predict overage, and that you've settled the voice question, because CloseBot won't answer a single call and GoHighLevel's Voice AI won't place one.

👉 [Compare CloseBot's plans and start the free tier](https://app.closebot.com/a?fpr=li87)
