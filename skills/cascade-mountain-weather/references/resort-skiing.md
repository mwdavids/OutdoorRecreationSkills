# Lift-served resort skiing

Use for standalone resort questions and as an additional seasonal ranked activity
in a full weekend brief. Keep existing mountain activities and their relative
priorities; conditions and feasibility determine the top pick. Trail running is
the baseline, never a ranked substitute. Determine ski season from actual or
announced operations, not fixed calendar dates.

## Scope and private inputs

For a named comparison, analyze the requested resorts and dates, not the entire
range. Resolve relative dates explicitly, including year and local time zone.
For discovery, accept private origin, maximum one-way driving time, pass product
and season, tier, remaining days, and other constraints from the caller. Missing
details stay unknown; do not infer ownership, eligibility, departure, lodging or
companions.

A search from North Bend, WA with an eight-hour one-way limit can extend beyond
Washington into Oregon, Idaho and British Columbia. Non-exhaustive candidates:
Mt. Bachelor, Sun Peaks, SilverStar, RED Mountain, Schweitzer, Crystal Mountain
and Summit at Snoqualmie. These are candidates, not promises of drive time or pass
participation. Verify each against the actual route, winter conditions, border
delays, date and current pass terms. Distinguish day-trip practicality from
longer-weekend options without inventing lodging or departure plans. Flag any
option whose realistic travel time exceeds or may exceed the caller's limit;
do not label it within range based on a clear-road estimate alone.

Keep personal seasonal context in the private caller/automation, not this
reference. For public output, retain general resort/weather/road recommendations
and warnings, but exclude personalized drive calculations, pass ownership,
companions, intended itinerary, private links, and identifying an origin as the
user's home. Use a separate public-safe rendering; do not publish private inputs
inside source notes or copied comparison tables.

## Fetch evidence relevant to the question

Fetch independent sources in parallel. Record source URLs, issue/observation
times, valid dates and retrieval time in local time with zone. Distinguish
**observed now**, **announced plans** and **forecast for the requested date**.
Today's open lifts do not establish weekend operations; a planned opening is not
a confirmed opening. Assess freshness against intervening storms, not just age.
If official evidence is missing, inaccessible, stale or conflicting, name the gap,
explain its consequence and make the verdict conditional.

1. **Official resort snow report and mountain status:** recent snowfall totals
   with accumulation windows (do not add overlapping 24/48/72-hour totals), base
   depth and coverage limitations, open lifts/terrain, operating calendar,
   announced openings, delayed openings, storm closures, wind holds and
   avalanche-control delays. Identify what terrain is actually usable, not just
   advertised acreage. Webcams can corroborate, not replace operating status.
2. **Resort-specific weather:** use official US NWS point/hourly forecasts at
   representative base and upper-mountain locations, relevant forecast-office
   discussion, or Environment and Climate Change Canada forecasts for BC with
   resort mountain forecasts where available. Note elevations and limitations:
   a nearby town forecast is not an upper-mountain forecast. Compare recent and
   predicted snowfall amounts/timing, base versus upper-mountain snow/freezing
   levels, rain and rain-on-snow, wind/gusts, visibility, temperature and resulting
   snow quality. Account for warming/refreeze between snowfall and ski time; a
   large storm total alone does not mean good powder or operating lifts.
3. **Official admission/pass terms for the actual season:** verify resort
   participation and the caller's tier-dependent blackouts, day limits,
   reservations and parking requirements against both resort and pass-provider
   terms. Never assume a tier or remaining days; label eligibility conditional
   when unknown. No annual participation or entitlement is hardcoded here.
   If eligibility cannot be established, distinguish a weather recommendation
   from a pass-covered recommendation rather than inventing access or a ticket.
4. **Route-based access:** use a routed drive estimate, not straight-line
   distance. The existing
   [compute_drive_time.py](../../trip-briefing/scripts/compute_drive_time.py)
   accepts explicit origin/destination coordinates and uses Azure Maps or OSRM.
   It does not model live traffic, storms or border waits; disclose those limits
   and never substitute its default origin for the caller's. Otherwise use an
   available routing service and disclose limitations. Cross-check the
   actual route with official road authorities: [WSDOT](https://wsdot.com/travel/real-time/),
   [Oregon TripCheck](https://www.tripcheck.com/),
   [Idaho 511](https://511.idaho.gov/),
   [DriveBC](https://www.drivebc.ca/), and relevant crossing waits from
   [CBSA](https://www.cbsa-asfc.gc.ca/bwt-taf/menu-eng.html) /
   [US CBP](https://bwt.cbp.gov/). Cover closures, chains/traction, storm access,
   control work and border delays in each direction as relevant. Report routing
   timestamp, clear-road versus winter assumptions, and supported uncertainty,
   not a fabricated precise storm-adjusted duration.
5. **Regional avalanche information when relevant to access/control work:**
   use the current official forecast for that region (NWAC where covered,
   [Avalanche.org](https://avalanche.org/) for the appropriate US center,
   [Avalanche Canada](https://avalanche.ca/) for BC). It can explain road/control
   delays or closures. It is not proof that open controlled resort terrain is
   closed, nor a guarantee that such terrain is safe. If no current product
   exists, state that rather than quoting an old danger rating.

Find snow reports, operations and terms through each resort's official website:
[Mt. Bachelor](https://www.mtbachelor.com/),
[Sun Peaks](https://www.sunpeaksresort.com/),
[SilverStar](https://www.skisilverstar.com/),
[RED Mountain](https://www.redresort.com/),
[Schweitzer](https://www.schweitzer.com/),
[Crystal Mountain](https://www.crystalmountainresort.com/),
[Summit at Snoqualmie](https://www.summitatsnoqualmie.com/).
Use the official provider for the caller's pass, for example
[Ikon](https://www.ikonpass.com/) or [Epic](https://www.epicpass.com/).
These are source entry points, not evidence that a resort participates in a pass.
Open the relevant report/terms and cite its actual page, not merely a homepage.

## Verdict and safety gates

- **GO:** evidence supports usable open terrain, viable road access and weather
  for the requested window. State any unresolved admission condition separately;
  never imply pass eligibility without evidence.
- **MARGINAL / conditional:** uncertain future operations or access, stale or
  missing critical evidence, limited coverage/terrain, rain, wind or visibility
  compromises. Make the uncertainty prominent alongside the recommendation,
  with what must be confirmed and when. Do not present conditional as confident GO.
- **NO:** closed resort/required terrain, inaccessible route, or other confirmed
  hard constraint for the proposed window. Powder cannot override roads, lifts,
  terrain availability or a caller's hard travel limit.
- Recommend **open, patrolled in-bounds terrain only**; respect patrol closures.
  Never offer closed terrain, sidecountry or touring as an automatic fallback.
  A separate backcountry proposal requires its own safety analysis and the
  parent's unchanged avalanche rules. Regional danger and alpine summit-wind
  cutoffs do not mechanically decide resort status; official closures and
  lift/terrain exposure matter.

## Focused answer and weekend integration

Lead with the supported pick and dated ski window, or state that no option is
supported. For a standalone comparison, use a compact table:

| Resort / date | Snow and weather during ski window | Operations / terrain | Admission / parking | Access | Verdict / confidence |
|---|---|---|---|---|---|
| [Requested option] | [Observed baseline vs forecast, elevations/timing] | [Current vs planned] | [Verified or unknown] | [Route constraints] | [GO / MARGINAL / NO, conditions] |

Include dated source links and confidence tied to the critical evidence gaps.
Compare Saturday and Sunday when the weekend is requested; for a single-day
question focus on that date and discuss another day only as a relevant backup.
Identify a supported window/backup if one exists, not a forced fallback.
State the decisive tradeoff, checks needed before departure, and what would
change the pick. Skip unrelated activities, all-eight-point fetching and Bulger
context for resort-only questions.

In the full weekend template, insert a seasonal resort row in Ranked Activities
and a short comparison when it changes the pick. Put operational and road gates
in logistics/Heads Up, linking evidence without duplicating this playbook.
Apply the public/private split above whenever the brief is published.
