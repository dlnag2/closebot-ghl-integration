# CloseBot GHL Integration: What It Costs, How the OAuth Setup Works, and When It Beats Native Conversation AI (Full Plan Table + Real Cost Per Booking)

CloseBot is a separate platform that plugs into a GoHighLevel sub-account through OAuth. It is not a feature inside GHL, and it does not replace GHL. You pay CloseBot per message segment, plus your own AI provider costs, while HighLevel stays the CRM and calendar underneath. The connection takes a few minutes; building an agent that actually books calls takes considerably longer.

Below: the current plan structure and where the published numbers disagree, what the OAuth connection actually changes inside your sub-account, what a booking really costs, how it stacks up against HighLevel's own Conversation AI, and the setup mistakes that produce silent failures rather than error messages.

> **Short answer for most readers:** start on the free plan (100 AI replies a month, 1 seat) and build one agent on one channel. Move to the Business plan when a single sub-account is producing real conversation volume. The Agency plan only pays off if you are reselling AI setters to clients with your own markup. Skip both if all you need is FAQ deflection or voice.

👉 [See the current CloseBot plans and pricing](https://closebot.com/plans?fpr=li87)

## CloseBot plans and prices

| Plan | Price | What you get | Who it fits |
| --- | --- | --- | --- |
| Free | $0 | 100 AI replies/month, 1 seat, unlimited agents and source connections; $0.08 per message past the cap | Testing one sub-account before committing |
| Business | $97/mo list; about $81/mo billed yearly ($970/yr) | Monthly message ceiling you can raise; no per-message charge inside the ceiling; 2x overage drawn from a wallet | A business or small agency running its own agents |
| Agency | $397/mo as last published | White-label client portal, rebilling at your markup, $0.012 per message passed through | Agencies selling AI setters as a service |
| Growth | Custom | HIPAA support, SLAs, quarterly audits, priority uptime | Regulated or high-volume operations |

👉 [Compare the plans side by side](https://closebot.com/plans?fpr=li87)

Two things in that table need a caveat, because CloseBot's own pages have not been consistent.

**The entry price moves depending on where you read it.** A November 2026 tracker reading the plans page recorded $81/month on annual billing ($970/year), while citing a September 2026 CloseBot post at $97/month list. An October 2026 integration guide quoted $53/month on annual billing. Those are three different numbers for what is presumably the same tier. Check the checkout screen rather than any review, including this one.

**The Business plan's message ceiling is described differently in different places.** CloseBot's help docs describe a 500-message monthly ceiling that you raise by paying more, with overage billed at 2x from a wallet. Third-party trackers list up to 100,000 AI replies included. The gap is large enough that you should confirm the ceiling for the specific tier you are buying before you point live traffic at it.

The plan architecture itself is stable: Free, Business, Agency, and a custom Growth tier. Free exists mainly to let you build and test. Business is for one operation. Agency is for resellers, and its economics only work because you re-bill the $0.012 per message at whatever markup you set in the client portal.

## How the CloseBot GHL integration actually works

You connect a sub-account as a "Source." In CloseBot, open Sources, add a new one, choose HighLevel Sub Account, sign in through the pop-up, approve the app permissions, pick the sub-account, and click Add Source. You land back on the Sources list when it works.

That OAuth flow is the whole point. You are not building a custom API integration, writing authentication logic, or maintaining webhooks between the two systems. You authorize an app, and CloseBot can then read eligible conversations on supported HighLevel channels and reply according to what you configured.

Before you start, you need an active HighLevel account with at least one sub-account, permission to approve app access, a GHL calendar if the agent is going to book anything, and a browser that allows pop-ups, since the login opens in a new window.

Once connected, everything you build sits on three pieces:

- **Source** — where conversations come from. A HighLevel sub-account, HubSpot, LeadConnector, or a custom webhook.
- **Persona** — the name, role, and tone. A dental appointment coordinator should not sound like a SaaS sales rep.
- **Job Flow** — the logic: what gets asked, in what order, what tools are available at each step, and when the agent exits.

Uploads, meaning your scraped site pages, notes, and files, attach to the Source rather than to an individual agent. That detail matters for agencies: several clients in the same niche can share one job flow while each keeps its own knowledge base.

### Agent nodes are where the control lives

A job flow is a chain of agent nodes, and each node gives the AI three things: instructions, allowed tools, and exit conditions.

The permissions are the part most builds get wrong. A qualification node should collect information and nothing else. Once the lead clears your criteria, a "Qualified" node opens the tools that matter: check availability, book appointment, reschedule, update contact. An unqualified lead never reaches booking tools, which is exactly what you want when a lead is tyre-kicking or outside your service area.

You also do not need CloseBot to do everything downstream. It can add and remove GHL tags, and tags trigger GHL workflows. A common pattern: the agent decides a lead is qualified, applies `Qualified-AI`, and a HighLevel workflow takes over from there and creates the opportunity. CloseBot handles the conversation; GHL handles the pipeline mechanics it was already good at.

Booking queries the connected calendar for real availability rather than reading static times written into a prompt, and it prefers the contact's timezone when that information exists on the record. If you are deploying the same flow across multiple client sub-accounts, use the permanent calendar ID so you are not rebuilding the booking action per client.

There is also an AI-Off mechanism: when a specific state or tag is present, the contact is blocked from entering AI job flows. That is how you stop the bot and a human from replying to the same person at the same time after a handoff.

Two limits worth knowing up front. Custom Tools, which let the agent hit external APIs for inventory, order status, or coverage checks, are on paid plans only. And CloseBot is text-only. There is no voice agent here; HighLevel ships its own Voice AI if that is what you need.

## What a conversation actually costs

CloseBot bills per message segment. One message equals one segment, unless you unlock unlimited prompt size on an agent node, at which point that node is billed on tokens instead and a single message can cost you several segments.

The per-segment rate has been published inconsistently even within one article. CloseBot's own case study states "a flat 1.2 cent per message segment" in the body and "a flat 1 cent per message segment" in the FAQ on the same page. The agency rate is stated as $0.012 per message, which matches the 1.2-cent figure. Treat roughly 1 to 1.2 cents per segment as the working range and confirm the number you are actually billed.

Volume is smaller than most people expect. In the case study below, the account ran about 200 segments in its first week, which came to roughly $2. That is the honest scale for a single business: a few dollars a week, not a few hundred.

The free plan is a different story. Past 100 replies, overage runs $0.08 per message, which is six to eight times the agency rate. Free is for building and testing, not for running live lead flow.

Then there is the AI provider cost layered on top. CloseBot's plans page says the company does not allow bring-your-own-key because of the security risk. Its help documentation says V2 requires you to use your own API keys and that CloseBot does not cover provider costs. Those two statements cannot both be current. This directly changes your cost per conversation, so get it confirmed in writing before you commit to a paid tier.

Paid plans come with a 7-day trial before you are billed. CloseBot states plainly that there are no refunds, so the trial is your decision window, not a safety net after the fact.

👉 [Start on the free plan and test one agent](https://closebot.com/plans?fpr=li87)

## CloseBot vs HighLevel's native Conversation AI

|  | HighLevel Conversation AI | CloseBot |
| --- | --- | --- |
| Where it lives | Inside HighLevel | Separate platform, OAuth connected |
| Billing | Usage-based, or $50/mo for 1,000 responses and $97/mo unlimited (fair use) | CloseBot usage pricing plus AI model costs |
| Builder | Prompts and settings | Visual job flows with nodes and personas |
| Complex branching | Workable, but practitioners report limits | Built for multi-branch conversations |
| Voice | Voice AI available natively | Text channels only |
| Setup effort | Lower | Often several hours for a full build |
| Best for | Simple FAQs, basic qualification, single-location businesses | Agencies running complex qualification and booking across clients |

The reasons agencies give for adding a layer on top are consistent across community discussions: prompt length limits, thin follow-up behaviour inside automations, and difficulty separating new leads from existing customers. HighLevel ships AI updates often, so re-check what the native tool does today before you decide it cannot handle your flow.

For context on the base cost, HighLevel itself runs $97/month (Starter, one location), $297/month (Unlimited, unlimited sub-accounts), and $497/month (SaaS Pro, full SaaS Mode with rebilling). Email, SMS, calls, and AI usage are metered separately. HighLevel reports more than 1.4 million businesses on the platform and roughly 10,000 agencies reselling through SaaS Mode.

## The case CloseBot publishes: 800 messages, zero bookings

CloseBot's own blog documents Michael Charles, who runs RSC Credit Freedom Solutions, a credit repair and funding business he has operated for about three years. HighLevel is his CRM and calendar, and his leads arrive almost entirely through social. A video passed a million views, his Instagram and Facebook DMs filled up, and he turned on GoHighLevel Conversation AI to handle the replies.

Over roughly six weeks, that setup sent about 800 outbound messages and booked zero calls. He moved to CloseBot, and booked two calls in the first week, with about three of those seven days spent building the agent.

His build is worth copying structurally. The first agent node qualifies: what is hurting your credit, how long it has been going on, where you want your score to be. Those answers write straight into HighLevel custom fields (main credit issue, credit score, credit goal). The lead then routes to an Academy path or a booking path, each running a lighter prompt, which cuts the cost per message after the handoff.

The fixes CloseBot lists from that build are the useful part:

- **Follow-up states that actually switch.** Warm follow-up at 30 minutes, 4 hours, and 20 hours, plus Academy and Booking cadences. The agent had never been told when to switch, so everyone stayed in warm. The fix was an instruction to move to the Academy cadence after a clear yes.
- **Knowing when to stop.** If a lead gets upset or asks to stop, follow-ups switch off and the conversation goes to a human with a flag.
- **Choosing silence.** A "liked" message or a goodbye does not need a reply.
- **Collecting a phone number.** Instagram and Facebook only allow replies within 24 hours of the lead's last message, so the conversation has to move to SMS for anything longer.

Treat this as one documented case published by the vendor, not a benchmark. CloseBot is a HighLevel affiliate and a two-time Gold Sponsor at HighLevel Summit, and the article exists to sell the product. The setup time is real too: three days of the first week went into building, not booking.

## Mistakes that break the integration quietly

Most booking failures trace back to calendar configuration rather than the AI. Timezone mismatches and stale availability data are the usual culprits. The permanent calendar ID avoids a second class of problem when you reuse a flow across clients.

Do not ask for everything in one message. A bot that requests name, email, phone, address, service, budget, and preferred time in a single reply gets ignored. Split collection across nodes.

Only enable the tools a given node needs. CloseBot ships vertical-specific tools, and leaving them on for every node gives the agent options it should not have at that stage.

Test before you go live, specifically with the awkward inputs: price questions, angry leads, and requests that make no sense. Add a failure tag so your team catches bookings the bot dropped. Refresh your Uploads whenever prices or services change, because the agent will confidently quote whatever it last learned.

When something reads wrong, the reasoning and logs buttons show exactly what data the bot had in front of it. That is faster than rewriting prompts and guessing.

## Which one should you buy?

If you need FAQ deflection, basic qualification, a single location, or voice, stay on HighLevel's native Conversation AI. It is cheaper to start, it lives where your data already is, and adding a second vendor for a simple flow is overhead you will not recover.

CloseBot earns its cost when the conversation logic is genuinely multi-branch: qualify, route, handle objections, reschedule, hand off to a human, and keep following up across days. It also earns it for agencies deploying a templated agent across many sub-accounts, where one well-built job flow plus per-client knowledge beats rebuilding prompts every time.

Before you pay, confirm two things with CloseBot directly: whether you supply your own AI provider keys on the current version, and the exact price and message ceiling of the tier you are buying. Both have been published inconsistently, and both change what you actually spend.

Build on the free plan first. One channel, one lead source, one agent, tested against your worst-case conversations. Then decide whether the paid tier is worth it, using your own numbers instead of a vendor case study.

👉 [Check current CloseBot pricing and start with the free plan](https://closebot.com/plans?fpr=li87)
