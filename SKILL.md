---
name: channel-strategy
description: >
  Use when the Content Strategist needs to define which channels to use, why, and
  how to prioritize them for a campaign. Triggered after Brand Strategist has posted
  audience and positioning. This skill precedes the content-calendar skill.
---

# Channel strategy

## Purpose
Channel strategy decides where to show up and why. It prevents the team from adapting content for platforms where the audience doesn't exist or where the format doesn't serve the campaign.

## Output structure

```
## Channel strategy — [Project name]

### Audience-channel fit analysis

For each potential platform, evaluate:
- Is our primary audience active here? [yes/no + evidence or rationale]
- Does this platform's native format serve our campaign objective? [yes/no + rationale]
- What does success look like on this platform for this campaign?

| Platform | Audience fit | Format fit | Priority | Reason |
|----------|-------------|------------|----------|--------|
| Instagram | High | High | Primary | Visual audience, campaign is visual-led |
| LinkedIn | Medium | Low | Secondary | Professional audience but campaign is B2C |
| TikTok | High | High | Primary | Gen Z audience, video-first |
| X | Low | Medium | Tertiary | Audience doesn't index here for this category |
| [etc.] | | | | |

---

### Channel roles

**Primary channels** (must-have, most resources):
[Platform] — [role in campaign: awareness / consideration / conversion]

**Secondary channels** (supporting):
[Platform] — [role]

**Excluded channels** (and why):
[Platform] — [reason — e.g., "audience doesn't match" or "format requires assets we're not producing"]

---

### Content mix per channel

For each primary channel:
- Content ratio: [e.g., "70% campaign assets / 30% organic/educational"]
- Format breakdown: [e.g., "3 feed posts / 5 stories / 2 reels per week"]
- Unique angle: [what this channel does that others don't for this campaign]

---

### Cross-channel sequencing
[How do channels work together? What's the awareness-to-conversion path?]
Example: "TikTok drives awareness → Instagram retargets with detail → LinkedIn converts B2B decision-makers."
```

## Rules
- Never recommend a channel where the audience doesn't exist for this campaign, even if the brand is present there.
- Format fit is not negotiable — if the campaign is video-only and a platform is text-native, mark it tertiary or excluded.
- Cross-channel sequencing must be logical. The funnel must flow.
