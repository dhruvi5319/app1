# Personas Document
## Weather App

| Field | Value |
|---|---|
| **Product Name** | Weather App |
| **Version** | 1.0 |
| **Date** | 2026-05-01 |
| **Status** | Draft |
| **Related PRD** | PRD-WeatherApp.md |
| **Derived From** | PRD Section 2 (Problem Statement), Section 3 (Vision), Section 7 (Success Metrics); PROJECT.md |

---

## 1. Persona Summary

| PER-ID | Name | Role | Primary Goal |
|---|---|---|---|
| PER-01 | Jamie Okafor | The Quick Checker — Casual Daily User | Get a fast, no-fuss answer to "what is the weather right now?" without friction |
| PER-02 | Priya Mehta | The Planner — Near-Term Decision Maker | Understand the next few days' weather well enough to make a practical plan |

> **Why 2 personas?** The PRD's target audience is the "general public wanting a quick, no-fuss weather check" (PROJECT.md). All five features serve a single class of user — an ordinary person with a browser. Two personas capture the key behavioural split: reactive lookups (PER-01) vs. forward-looking planning (PER-02), without overstating the product's scope.

---

## 2. Persona Profiles

---

### PER-01: Jamie Okafor

**The Quick Checker — Casual Daily User**

#### Role & Context

Jamie is a 28-year-old office worker who checks the weather on impulse — usually while getting ready in the morning, stepping out for lunch, or deciding whether to walk or take a cab. Jamie uses a smartphone browser most of the time but occasionally opens a laptop tab at work. Weather checks are short, habitual micro-interactions lasting under 30 seconds. Jamie does not want an app install, a login, or a dashboard full of air-quality indexes and radar maps. If the answer to "do I need a jacket?" is not immediately visible, Jamie closes the tab and asks a colleague instead.

Jamie represents the core use case the PRD was built around: the moment when friction between intent and information causes users to abandon otherwise functional tools. The PRD directly describes Jamie's frustration — "app downloads or account creation flows," "excessive data," and "ad-heavy or paywalled apps" (PRD Section 2).

#### Goals

- See the current temperature and condition for a searched city in a single glance, with no scrolling required (F0, F1)
- Return to the app on a new day and have the last searched location load automatically — no retyping (F4)
- Trust that the displayed location is correct (city name and country visible in results — PRD Risk: ambiguous search)

#### Pain Points

- Forced through account creation or app download flows just to see a temperature (PRD Section 2)
- Current weather buried under pollen counts, UV indexes, radar maps, and subscription prompts (PRD Section 2)
- Has to re-enter the same home city every single visit on existing tools (PRD Section 2)
- Ad-heavy or slow-loading pages make a routine 20-second check take 2 minutes (PRD Section 2)

#### Technical Expertise

**Low–Intermediate** — Fluent with smartphones and browser tabs; uses Google, social media, and utility apps daily. Does not manage browser settings, never uses developer tools, and will not troubleshoot broken functionality. Expects things to just work.

#### Top Tasks

1. **Search for a city and read current conditions** — several times per week, critical (F0, F1)
2. **Return to the app and see last location auto-loaded** — daily habit, high value (F4)
3. **Read condition icons at a glance** — every visit, used to confirm text descriptions quickly (F3)
4. **Recognise a clear error message when a city name is wrong** — occasional, avoids silent failures (F0)

#### Success Criteria

- Lands on weather results for a valid city search within 3 seconds (PRD Section 7: load time ≥ 90% of loads)
- Never sees a blank or broken screen without a human-readable explanation (PRD Section 7: 100% error visibility)
- Returns to the app the next morning and sees their city's weather loaded without typing anything (PRD Section 7: return user experience)
- Completes the full "open → search → read weather" flow in under 30 seconds on a mobile browser

---

### PER-02: Priya Mehta

**The Planner — Near-Term Decision Maker**

#### Role & Context

Priya is a 35-year-old project coordinator who thinks a few days ahead. She checks the weather not just for today but to make logistical decisions: "Should I schedule the outdoor team lunch on Thursday or Friday?", "Will it be raining on Saturday for the school run?", "Do I need to reorganise the weekend?" Priya opens a browser on her work laptop or home desktop, usually once in the morning or when a plan is forming. She is comfortable with more information than Jamie but still does not want noise — she needs a compact, scannable forecast, not a meteorologist's dashboard.

Priya's use of the product is slightly more deliberate than Jamie's. She represents users who land on the weather app with a specific question that current conditions alone cannot answer. The 5–7 day forecast (F2) is her primary value driver, while current conditions (F1) provide the confirming context she needs to trust the data.

#### Goals

- Scan a 5–7 day forecast at a glance to pick the best day for an outdoor activity (F2, F3)
- Confirm today's current conditions match her lived experience, so she trusts the forecast data (F1)
- Search quickly by city name without creating an account or installing anything (F0)
- Return mid-week and see the forecast for her city updated without re-searching (F4)

#### Pain Points

- Forecast data is either paywalled, hidden behind a tap/click, or spread across multiple screens on existing tools (PRD Section 2)
- Cluttered dashboards force her to hunt for the 7-day summary she actually wants (PRD Section 2)
- No quick way to compare day-by-day highs/lows in a single view without scrolling through hourly breakdowns (PRD Section 2)
- Re-entering her city every visit disrupts a quick planning check that should take under a minute (PRD Section 2)

#### Technical Expertise

**Intermediate** — Comfortable with web applications, uses productivity tools daily (calendars, spreadsheets, project management apps). Will notice if the UI is broken or inconsistent but won't diagnose it. Expects responsive layout across her work laptop and home tablet.

#### Top Tasks

1. **View a 5–7 day forecast to pick the best day for a planned activity** — several times per week, high value (F2, F3)
2. **Check current conditions as a trust anchor before relying on the forecast** — every planning session, medium (F1)
3. **Search for a different city** — occasionally (e.g., checking weather at a travel destination) (F0)
4. **Return and see forecast updated for last searched location** — regular mid-week check (F4)
5. **Read condition icons across forecast days for a fast visual comparison** — every forecast view (F3)

#### Success Criteria

- Can read the full 5–7 day forecast — day label, high, low, condition icon — without scrolling on a standard laptop browser (F2, F3)
- Can complete "open app → read 5-day forecast" in under 45 seconds, including auto-load of last location (F4)
- High/low temperatures and condition icons are scannable side-by-side per day, enabling a day-comparison decision in one pass
- No forecast data is hidden behind a click, modal, or paywall prompt

---

## 3. Persona Relationships

| Interaction | PER-01 Jamie (Quick Checker) | PER-02 Priya (Planner) |
|---|---|---|
| **Product entry point** | Types a city on impulse; expects instant results | Opens the app with a specific planning question; expects forecast to load |
| **Primary data consumed** | Current temperature and condition (F1) | 5–7 day forecast (F2) |
| **Forecast use** | Glances at it if visible; not the primary goal | Core reason for visiting the app |
| **Return visit behaviour** | Relies on auto-load (F4) as a daily habit | Relies on auto-load (F4) for mid-week updates |
| **Error tolerance** | Very low — abandons immediately on friction | Low — will retry once before leaving |
| **Device context** | Primarily mobile browser | Primarily desktop/tablet browser |

> **Note:** PER-01 and PER-02 do not interact with each other — this is a single-user, zero-account product. The table above shows how their usage patterns differ, not how they collaborate.

---

## 4. Feature–Persona Matrix

| Feature | Description | PER-01 Jamie | PER-02 Priya |
|---|---|---|---|
| **F0** | Location Search | **Primary** — entry point for every visit | **Primary** — required to reach any data |
| **F1** | Current Weather Display | **Primary** — core value delivery; answers "what's it like now?" | **Secondary** — trust anchor before relying on forecast |
| **F2** | Short-Term Forecast (5–7 days) | **Secondary** — useful if visible, not the reason for the visit | **Primary** — main reason for opening the app |
| **F3** | Weather Icons & Condition Visuals | **Primary** — enables at-a-glance reading without parsing text | **Primary** — enables fast visual day-comparison across forecast |
| **F4** | Last Searched Location Persistence | **Primary** — removes the daily retyping friction that causes abandonment | **Primary** — enables mid-week planning check without re-searching |

**Legend:**
- **Primary** — This persona is the main user of this feature; feature design should optimise for their needs
- **Secondary** — This persona uses this feature but it is not their primary driver; design must not break their experience
- **None** — Feature is not relevant to this persona (no features score None for this product — all five features serve both personas)

---

## 5. Traceability Notes

| Persona Attribute | PRD Source |
|---|---|
| Friction at moment of need | PRD Section 2: Problem Statement |
| No accounts, no installs | PRD Section 1: Executive Summary; PRD Section 4: Auth = None |
| Load within 3 seconds | PRD Section 7: Success Metrics |
| 100% error visibility | PRD Section 7: Success Metrics |
| Auto-load on return | PRD Section 7: Success Metrics; F4 description |
| Ambiguous location trust | PRD Section 8: Risks — "Springfield" ambiguity mitigation |
| Responsive on mobile + desktop | PRD Section 6: Non-Functional Requirements |
| Accessible icons | PRD Section 5: F3 Capabilities; PRD Section 6: Accessibility |

---

*Document generated: 2026-05-01*
*Next documents: UserStories-WeatherApp.md · FRD-WeatherApp.md · TechArch-WeatherApp.md*
