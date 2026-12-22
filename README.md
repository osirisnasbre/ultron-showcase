[Portfolio](https://github.com/osirisnasbre) / ULTRON

# ULTRON

ULTRON is a personal assistant with two interfaces. Discord brings updates into the conversations where people use them. A web interface supports text and voice interactions. Both connect to the same assistant, while each interface handles its own presentation and controls.

## A day with ULTRON

A morning briefing brings together the weather, upcoming commitments and approaching deadlines. During the day, a service dashboard tracks disruptions and a deal tracker compares prices. In the evening, a digest highlights what changed.

The timing depends on the event. An approaching registration deadline benefits from a reminder. A service outage needs a prompt update. A game that stayed at yesterday’s price can wait.

## Discord

| Area | What members can do |
| --- | --- |
| Community hub | Browse the day’s headlines, open offer rankings and check service availability. |
| News | Follow current affairs, technology, AI, digital security and entertainment across dedicated channels. |
| Opportunities | Find courses, admissions and public selection processes, with dates and links to organizers when available. |
| Offers | Compare games, PC components and peripherals, then follow a particular item. |
| Library | Find resources across forum posts using categories and tags. |
| Voice and music | Listen together and use voice-channel controls. |

### Reading a deal

A store’s advertised discount and a price comparison answer different questions. ULTRON identifies which comparison a card uses. For hardware, an offer can show the difference between two stores selling the same product under comparable payment terms. A separate price history helps put that difference in context.

For games, the distinction is about ownership. A permanent giveaway, a limited play period and a paid sale have different outcomes. When the terms are unclear, the card directs readers to the store for confirmation.

### Following a service incident

The dashboard keeps an overview at the top of the channel. Active incidents appear below it, with links to the provider’s status page. A missing report has its own state so readers can distinguish an unconfirmed reading from a confirmed outage.

| Indicator | Meaning |
| --- | --- |
| 🟢 | Operational |
| 🟠 | Degraded performance |
| 🔴 | Outage |
| 🔵 | Maintenance |
| ⚪ | Awaiting confirmation |

## Personal briefings

Private notifications cover calendar events, email, project activity, weather and system health. Each alert identifies its source. A recovery update gives the original warning a clear ending, and quiet hours let routine updates wait until morning.

## Web and voice

The web experience combines a conversation view with speech recognition and spoken responses. A simulator lets the interface be tested independently of a live conversation. A separate voice workspace supports experiments with recognition and playback.

## Engineering

ULTRON combines Python services, JavaScript and a browser interface. The project builds on Hermes Agent for assistant capabilities, Honcho for memory and Lavalink for music playback.

Much of the engineering work is in handling imperfect inputs. A feed can repeat a story with a different headline, a store can stop reporting a price, and an external service can return an old status. ULTRON checks freshness, tracks previously delivered events and separates confirmed changes from incomplete observations.

---

This repository is a public overview. The implementation and deployment remain private.
