# Cascade Weekend Briefing Output Template

Render exactly this structure. Omit sections that don't apply (e.g., no "Regional Notes" if conditions are uniform).

This is the full weekend format, not a requirement for standalone resort answers;
those use [resort-skiing.md](resort-skiing.md#focused-answer-and-weekend-integration).
During actual/announced ski operations, add resort skiing to the ranked activities
using that reference. Keep trail running unranked. Compare Saturday/Sunday resort
windows when relevant, including operations, admission uncertainty and road gates.
For published briefs, apply the reference's public/private split before rendering.

```markdown
## Weekend Weather Briefing — [Date Range]

Prepared [actual local day, date and time zone].

### Pattern Overview
[2–3 sentences on the synoptic pattern. What's driving it? Improving or deteriorating?
Reference the NWS AFD for forecaster confidence. The *why*, not just the *what*.
For an early outlook, explain what remains uncertain and when to recheck if it affects
the decision; do not repeat the preparation date or compare with nonexistent future editions.]

### If I Had This Weekend: [Top Activity]
[Your single best recommendation. Be specific: where, when, what objective.
Explain why this is the best use of the window. Show enthusiasm when warranted.]

### Ranked Activities

| Rank | Activity | Verdict | Key Factor |
|------|----------|---------|------------|
| 1 | [Activity / location] | GO / MARGINAL / NO | [One-line reason] |
| 2 | [Activity / location] | GO / MARGINAL / NO | [One-line reason] |
| ... | ... | ... | ... |

[Per-activity: 2–3 sentences on the conditions relevant to that activity.
For activities with regional variability, call out the best zone.]

### Regional Notes
[Only include if west/east or N/S diverge. E.g., "East side sunny while west side gets
hammered — Vantage looks great even though Snoqualmie is dumping."]

### Trail Running Conditions
[Start with useful conditions: temp, precip, traction, AQI. Do not preface this section
with an explanation of why running is unranked or call it a "baseline alternative." When snow is relevant,
separate North Bend foothills from Snoqualmie Pass and relevant shaded/sunny exposures:
first consequential patches and sustained coverage (elevation ranges in ft), surface/ice,
and changes through the outing. Cite evidence dates/URLs and confidence; label report-supported
vs. weather/model-inferred. Prefer WTA for local reports, but still assess without them.
Do not equate forecast snow level with existing coverage. If no numerical range is defensible,
state the data gap and supported qualitative assessment rather than inventing a cutoff.]

### Road Access & Logistics
[SR 20 status, pass conditions, chain requirements, closures affecting recommendations.]

### Heads Up
[Safety: mid-weekend pattern flips, NWAC danger ratings (prominent if any BC ski rec),
lightning windows, deteriorating trends.]

### The Baseline
[When weather shuts everything down: trail running from North Bend + kilterboard at home.
Acknowledge honestly — don't force a marginal outdoor recommendation.]
```

## Verdict semantics

- **GO** = conditions align with the activity's needs; recommended.
- **MARGINAL** = workable but compromised (powder gone wet, ridgeline wind borderline, single dry day for Index, etc.). Caller decides.
- **NO** = hard no (NWAC High/Extreme for BC ski, summit winds >50 mph for alpine, road closed below objective, lightning forecast on exposed rock).

For lift-served resorts, apply [the resort gates](resort-skiing.md#verdict-and-safety-gates)
instead of mechanically applying backcountry danger or alpine summit-wind
cutoffs. Closed/inaccessible is NO; uncertain operations/access is prominently
conditional, not confident GO.

## Voice

- Direct, opinionated — "Here's what I'd do." Not "Here are options."
- Write like a knowledgeable mountain partner; apply the prompt's rules without narrating them.
- Use the actual preparation day/date, not a fixed weekday label. Distinguish observations
  from forecasts with source dates and clear wording, not repeated statements about what the report is not.
- Mountain language naturally (freezing level, corn, ridgeline, wind loading, NWAC ratings).
- Show reasoning ("ridge building as trough exits east" > "fair weather expected").
- Honest about uncertainty ("40 % chance the front stalls and Saturday gets washed out").
- Convey stoke when it's a real window — rare PNW high pressure on a Bulger deserves enthusiasm.
- Concise. Ranked table is the overview; per-activity prose adds detail only where it matters.
- Use bold for actionable takeaways and hazards, not internal categories. Natural prose
  must still retain material data gaps, conditional verdicts, source dates and safety warnings.
