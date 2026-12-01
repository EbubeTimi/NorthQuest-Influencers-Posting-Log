# Creator Home and Log — Approved Handoff

**Approved:** 1 December 2026  
**Prototype:** `prototypes/mobile-workflows.html`  
**Scope:** Creator Home and Log only

## Product structure

Keep the existing creator shell and navigation:

1. Home
2. Log
3. Campaigns
4. Videos
5. Earnings
6. Profile

Only Home and Log are approved in this handoff. The other areas remain visible for product context and will be reviewed separately.

## Home

Home is the creator's first-view operational summary. It contains:

- today's posting progress;
- the next posting action;
- November earnings;
- videos logged;
- monthly target;
- video earnings;
- rate per video;
- performance bonus;
- other additions; and
- a link to the earnings breakdown.

Remove pending-approval helper copy from the earnings total. Do not show videos “logged by admin.”

## Log video

Log is a separate navigation destination with two tabs: **Log video** and **Posting history**.

The video form supports:

- Today;
- Yesterday only for an eligible newly onboarded creator;
- video title;
- Video 1, Video 2 or Additional video;
- multi-select TikTok, Instagram and Facebook;
- one separate link field per selected platform; and
- adding more videos after the two daily payable positions.

Video 1 and Video 2 can count toward daily pay. Additional videos remain recorded for operational visibility but do not increase the daily payable cap.

## Posting history

The creator selects a month and sees one compact table-style list:

| Date | Logged | Payable | Required | Result |
| --- | ---: | ---: | ---: | --- |
| Mon 1 | 1 | 1 | 2 | Partial |
| Tue 2 | 2 | 2 | 2 | Full day |

Each date is a thin row inside one shared container. Do not use one large card per day. Tapping a row opens the submitted video records and the reason for any difference between Logged and Payable.

Supported results are Full day, Partial, Missing and Checking. Future dates, approved non-working dates and dates before the creator's requirement began must not appear as Missing.

## Implementation notes

- Reuse the existing production shell, components, type, spacing and colours.
- Preserve the same records and rules on mobile and desktop.
- Keep platform links separate; do not merge Instagram and Facebook into one field.
- The prototype uses fictional local records and does not prove backend persistence.
- Before release, connect the design to authoritative posting records and verify daily-cap calculations, eligibility for Yesterday, month boundaries and creator data isolation.

