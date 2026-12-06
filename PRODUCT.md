# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Members of the Solid Games Arma 3 community use public statistics to find a
player or squad, understand their performance, and inspect a match. They can
do this without signing in. The site must work on phones and still support
scanning and comparing many rows on desktop.

## Product Purpose

Make Solid Games statistics easy to find and understand. A visitor can go
from a ranking to a detailed profile or replay page, see what the numbers
mean, and return to the same point in the list with their search and sort
intact.

## Positioning

Solid Stats turns Solid Games replays into public rankings, detailed player
and squad statistics, and match records. Where the underlying evidence is
available, visitors can trace a statistic back to its calculation or source.

## Operating Context

Visitors browse the overview, search or sort a list, and open a profile or
replay detail. They also arrive directly at public details from search and
need a clear path to related statistics. Returning from a detail preserves the
list context and scroll position.

## Capabilities and Constraints

- The first release is public statistics. It includes a stats overview,
  player and squad lists with detailed profiles, and a replay catalog with
  replay details. Replay playback is outside this release.
- Explain how Score is calculated and what its four levels mean. Use verified
  formulas and thresholds before presenting them as product facts.
- Correction requests, moderation, administration, live updates, and elaborate
  caching are deferred beyond the first release.
- The browser UI consumes `server-2` APIs. Replay discovery, parsing, and
  canonical statistics belong to the backend services.
- Support Russian and English from the first release, including labels,
  number and date formatting, and public page metadata.

## Brand Commitments

The public product name is **Solid Stats**. The site serves the
[Solid Games community](https://sg.zone).

## Evidence on Hand

- The [Solid Stats web brief](https://github.com/solid-stats/plans/blob/34968b83a44f0f10f7517aa0435059a82c9c7ed1/web/briefs/web.md)
  describes the audience, public journeys, and quality requirements. The
  first-release boundary above reflects the later scope decision.
- The [Players prototype brief](.visual-prototypes/players-list/BRIEF.md)
  documents the list's job, responsive behavior, and illustrative fixtures.
  Use the fixtures to evaluate layout and label them as sample data when
  presenting them as examples.

## Product Principles

1. Make it easy to go from a ranking to the details behind it and back again.
2. Show what a statistic means, how fresh it is, and where evidence is missing.
3. Keep the essential numbers easy to scan on a phone while using desktop
   space for additional context.
4. Prioritize responsive interactions and continuity, then accessibility,
   search discoverability, and performance budgets before visual polish.

## Accessibility & Inclusion

Target WCAG 2.2 AA. Support keyboard navigation and visible focus, convey
meaning through labels or symbols alongside color, and announce changes and
errors without moving focus unexpectedly.
