[Portfolio](https://github.com/osirisnasbre) / ULTRON

# ULTRON

ULTRON is a personal assistant that I use through Discord and a private web interface. It organizes news and resources for a community, follows products and services over time, and brings my own calendar, messages and project updates into daily briefings. In the browser, I can read a reply, listen to it or interrupt playback while the task continues.

One of the hardest decisions in this project is **when to interrupt someone**. A retailer can change a price several times in a day. A provider can stop reporting its status in the middle of an incident. A long answer can arrive just as the assistant starts speaking. In each case, ULTRON has to remember what the person has already seen or heard before deciding what to do next.

```mermaid
flowchart TD
    accTitle: How people use ULTRON
    accDescr: Community members browse shared Discord channels and choose their own subscriptions. The owner receives private briefings and uses a web interface for conversation and voice.
    C["Members"] --> D["Discord hub"]
    D --> N["Headlines and rankings"]
    D --> L["Library"]
    C --> S["Subscriptions"]
    S --> M["Direct messages"]
    O["Owner"] --> M
    O --> W["Web chat"]
    W --> T["Text and voice"]
```

<details>
<summary><strong>Contents</strong></summary>

1. [Technical stack](#technical-stack)
1. [A day in Discord](#a-day-in-discord)
1. [What a price card can tell you](#what-a-price-card-can-tell-you)
1. [Following a service incident](#following-a-service-incident)
1. [News and application deadlines](#news-and-application-deadlines)
1. [Finding a resource again](#finding-a-resource-again)
1. [Personal briefings and delivery](#personal-briefings-and-delivery)
1. [Music in a voice channel](#music-in-a-voice-channel)
1. [A conversation in the browser](#a-conversation-in-the-browser)
1. [Testing the decisions](#testing-the-decisions)

</details>

## Technical stack

| Component | What it does |
| --- | --- |
| Hermes Agent and Honcho | Support conversation and memory across the assistant’s interfaces. |
| Python and discord.py | Collect observations, compare them with earlier readings and respond to Discord interactions. |
| SQLite | Stores price observations and the subscriptions used to follow offers. |
| JavaScript, HTML and CSS | Render the conversation, handle incoming events and coordinate audio playback in the browser. |
| WebSockets | Carry conversation events and support incremental speech synthesis. |
| Wavelink and Lavalink | Connect Discord playback controls to search, queue management and audio playback. |

## A day in Discord

When I open Discord in the morning, one message gives me a starting point. The community hub shows today’s headlines, counts active offers and links to the service dashboard. It also shows whether the scheduled updates are running on time. A quiet news channel means something different when the last collection is overdue.

The hub updates in place. A reader can return to the same message, open a weekly ranking or search the library without scrolling through a stream of automated posts. The individual channels still hold the details. For example, the hub might flag a disruption, while the service channel links to the provider’s account of the incident.

A member who follows technology news can select that topic for an evening digest. Someone shopping for a particular component can follow the item from its offer card. Subscription confirmations appear privately, so changing a preference leaves the shared discussion undisturbed.

The digest has to remember what it sent. If the delivery job runs twice, the second run can see the same stories and the same subscriber. One of the tests deliberately runs delivery twice with those inputs and checks that the member receives one message.

## What a price card can tell you

Suppose a store lists a monitor for **R$800**. Is that a good price? Two pieces of evidence help me decide. I want to know what another store would charge today and what this model has cost over the past few months. ULTRON keeps those comparisons separate.

### Comparing stores today

For a direct comparison, the tracker groups listings for the same product, keeps the lowest valid quote from each store and compares the two cheapest stores. On listings that use Pix, the Brazilian instant payment system, both prices refer to that payment method.

| Store | Illustrative price | Role in the comparison |
| --- | ---: | --- |
| A | R$800 | Lowest available quote |
| B | R$1,000 | Next cheapest alternative |
| C | R$1,500 | Higher quote, excluded from the calculation |

The difference is R$200, or 20% of the price at store B. If a fourth store offers the same model for R$900, the saving falls to about 11% even though store A has kept its price. I use the next cheapest quote because that is the alternative a buyer could reasonably choose.

Shipping remains a separate cost. Someone who lives close to store B may still get a better total there. The card gives the reader a starting price and a link to check the final terms.

### Comparing a product with its own history

The historical view records the lowest observed price for each day. This gives a busy day with dozens of readings the same weight as a day with one reading. Once enough days are available, the tracker can compare the current quote with the median and the lowest price observed over a 90-day window.

A product can be well below its usual price and still cost more than it did yesterday. The card can show both movements. It also identifies comparisons that cover a broader specification, such as memory kits from different brands. That distinction matters when a buyer needs a particular part.

If the original terms can no longer be confirmed, ULTRON can mark the existing card inactive. Someone following an old link can still see the last advertised price. The watch service considers active offers when choosing which price to send to a subscriber.

### What “free” means for a game

The games feed distinguishes a permanent giveaway, a free weekend and a paid sale. A weekend promotion can have a price of zero while granting access for only a few days. A permanent giveaway can have an equally short claim window, but the game stays in the player’s library afterward. The important detail on the card is what happens when that date passes. If the available description leaves ownership unclear, the reader can check the store’s terms before claiming the game.

## Following a service incident

The service channel has a pinned dashboard and individual incident posts. The dashboard answers a quick question about each provider. The posts below it explain what the provider has reported, when the report changed and where the reader can follow the original update.

| Indicator | What the latest observation supports |
| --- | --- |
| 🟢 Operational | The provider reports normal operation. |
| 🟠 Degraded | The provider reports instability or reduced performance. |
| 🔴 Disruption | The provider reports a partial or critical failure. |
| 🔵 Maintenance | The provider identifies maintenance activity. |
| ⚪ Unconfirmed | The reading is missing, stale or unusable. |

Imagine a provider reports a partial failure and then its status page stops responding. The dashboard can show an unconfirmed reading. The incident post still carries the last report about the failure. A timeout tells us something about the reporting channel and very little about the affected service.

```mermaid
sequenceDiagram
    accTitle: A reporting gap during an incident
    accDescr: A partial failure opens an incident post. A timeout changes the dashboard to unconfirmed. A matching resolution lets ULTRON remove the incident post.
    participant P as Provider
    participant U as ULTRON
    participant D as Discord
    P->>U: Partial failure
    U->>D: Update dashboard and post incident
    U->>P: Request latest status
    Note over P,U: Request times out
    U->>D: Show unconfirmed status
    Note over U,D: Keep incident visible
    P->>U: Confirm resolution
    U->>D: Remove matching incident post
```

Before removing a post, ULTRON checks the incident identity, the ordering of the reports and the link to the original source. It also checks that the Discord message belongs to the assistant and is in the expected channel. An older resolution arriving late should leave a newer update in place. The pinned dashboard has its own protection so routine incident cleanup leaves it available.

## News and application deadlines

The news channels cover current affairs, technology, AI, digital security and entertainment. Several outlets can pick up the same story in a few hours. One might rewrite the headline while another republishes it under a different link. The selection process considers the subject of the story and the publication history when deciding whether a candidate adds something new.

The opposite mistake is easy to make. Two headlines announcing a software update may differ by a single version number. A call for teachers in one city can look almost identical to an announcement from a neighboring city. Tests pair closely worded headlines and change a version, season or location to check that distinct events survive the comparison.

Opportunities have another complication. One announcement can describe two application periods. If the first deadline has passed and the second is still ahead, a reader needs to know which intake the date refers to. ULTRON extracts candidate deadlines and checks them against the date of the report. The card links to the organizer when available and asks the reader to verify the exact closing time in the original notice.

## Finding a resource again

A member remembers a Python guide shared in a forum months ago. The title has slipped their mind, but they remember the topic and that the guide was a PDF. The library lets them browse categories, narrow the list with tags and search for a post they have permission to open.

The index uses thread information, message text, links and selected attachment content. For an eligible PDF, the indexer reads a limited excerpt from the first five pages. That can be enough to show a useful preview of a guide whose filename says very little. A scan with no text layer has a clear limitation here. The indexer does not perform optical character recognition.

The library can recognize an identical link or two processed PDFs with identical contents. Different editions of the same book can still appear separately. A suspected dead link also needs more than one observation. The checker looks for repeated responses indicating that the page is missing or gone on separate days before flagging the link. A single network timeout leaves the reference alone.

## Personal briefings and delivery

My morning briefing brings together the weather, calendar events and approaching deadlines. Other private updates cover email, GitHub activity and system health. The evening summary is useful for a different reason. It lets me come back to the day’s events after spending several hours away from Discord.

For routine health checks, the monitor keeps the previous observation and the set of problems it has already reported. A short interruption can clear between checks. A persistent problem can produce a warning, followed by a recovery message when it clears. If the monitor knows when the problem began, the recovery can include its duration.

```mermaid
flowchart TD
    accTitle: A routine health check across several observations
    accDescr: One adverse reading prompts another check. A persistent problem produces a warning. Further failures keep it open until a healthy reading produces a recovery notice.
    A["First adverse reading"] --> B["Check again"]
    B -->|Clear| C["No alert"]
    B -->|Still failing| D["Queue warning"]
    D --> E["Monitor open problem"]
    E -->|Still failing| E
    E -->|Clear| F["Queue recovery"]
```

A second decision concerns delivery. Quiet hours can defer ordinary updates while urgent messages remain eligible. A reminder with a deadline can expire while it waits. Delivering it several hours later would give me a reason to open an event that has already finished.

ULTRON saves pending messages before attempting delivery. If Discord asks the sender to wait, the queue can retain the message and retry later. Keeping the observation and the delivery attempt separate also helps explain a late notification. The time ULTRON detected a problem and the time I received the message can differ.

## Music in a voice channel

The Discord music player handles queue and playback commands directly. When I pause a track or skip to the next one, the music plugin processes the command without waiting for a language model response. Regular messages continue to the conversational assistant. Playback controls are restricted to the owner.

A request can start with a song title or a supported link. The distinction matters for Spotify track links. ULTRON uses the title from the public metadata to search for a playable match on another source. That search can return a live performance, a cover or a different recording. The queue gives me a chance to check which result the player selected.

The player can keep alternate candidates and try another if playback fails. Availability still depends on the source. A track that appears in a search result may be unavailable when the player tries to start it.

## A conversation in the browser

The private web interface pairs written answers with spoken replies. It keeps the written conversation available while audio plays. Separate controls let me stop listening or interrupt the task itself. That distinction is especially useful when a long answer includes a table that I would prefer to read.

### Deciding what to say aloud

A reply that reads well on screen can sound awkward through a speaker. A link contains a readable label and a long destination. A table contains separators that help the browser organize its columns. A code block may be something I want to copy later. Reading every character aloud would bury the useful part of the answer.

The speech layer keeps link labels, removes formatting noise and can shorten a long response using words already present in the text. Tests in Brazilian Portuguese cover dates, proper names and technical terms. A table of holidays is a useful example. Removing the table syntax should still leave the listener with the dates and holiday names.

### Keeping speech in order

The assistant can start speaking before the written response is complete. If that first segment plays successfully, the final narration should continue with the remaining material. If the first attempt fails, skipping the same words would leave the listener halfway through a sentence they never heard.

The browser keeps track of the earlier attempt so it can choose what to play next. It can also cancel a pending acknowledgment when a quick answer arrives, and replay generated audio without requesting another synthesis. A separate voice workspace supports experiments with recognition and playback outside a normal conversation. For voice input, the project includes local speech recognition in Brazilian Portuguese and a wake word detector.

## Testing the decisions

The web simulator lets me exercise the interface with a scripted conversation. It is useful for reproducing timing problems, including an answer arriving while a previous utterance is still pending. Simulated task output is labeled so a demonstration cannot be mistaken for a report from a live system.

Some of the most useful tests change just one detail in an otherwise identical scenario.

| Change in the test | Expected result |
| --- | --- |
| A third store undercuts the comparison price | The advertised saving reflects the closer alternative. |
| An expired offer is cheaper than every active one | The subscriber receives the lowest eligible price. |
| A status response is too old | The dashboard shows an unconfirmed reading. |
| A headline names a different software release | Both stories remain eligible. |
| Early narration fails | The final attempt includes the opening text. |

These checks cover decisions ULTRON can make from the information it receives. The provider still determines service status, the retailer sets the checkout price and the organizer owns the application deadline. That is why links back to the original reports are part of the interface.

---

This repository is a public overview of ULTRON. The implementation, deployment and personal data remain private.
