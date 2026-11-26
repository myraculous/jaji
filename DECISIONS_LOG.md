# DECISIONS_LOG.md · Jaji project decisions

26 November 2026 · Consolidated from office hours, CEO review, desktop design review, and engineering review. Checks below are acceptance criteria and remain pending unless stated otherwise.

**DEC-001 · Publish the static prototype as a public portfolio demo**

- **Why:** PRD-001 and ADR-001 choose bundled sample data. The existing fixture generates 60 listings across six regions, so local filtering meets the prototype’s data needs. Office hours selected the public GitHub repository and a playable GitHub Pages demo. The source is already on GitHub. Hosting is pending. [PRD](PRD_BM_jiji.md) · [ADR](ADR.md) · [Release plan](GITHUB_RELEASE_PLAN.md)
- **Check:** Before the demo, **Given** the hosted static app, **when** a reviewer follows the README link and selects a supported state with no narrower filters, **then** the page shows at least eight listings, all from that state, with images intact. Repeat for every supported region. Verify city filtering and a direct listing link.

**DEC-002 · Show sample pickup facts before seller contact**

- **Why:** CEO review D2 approved showing pickup area, inspection status, and availability so buyers can assess a listing and explain a pickup plan. This is a usability hypothesis from the review. [CEO scope summary](JAJI_CEO_SCOPE_SUMMARY.md)
- **Check:** During browser QA, **given** a listing with sample pickup facts, **when** a buyer opens it and reveals contact, **then** the three labeled facts are visible before contact and remain visible afterward. During the lab, record whether each buyer explains a pickup plan before the simulated call, including when no explanation is observed.

**DEC-003 · Place pickup facts below title and price on desktop**

- **Why:** Desktop design review D3 approved reusing the two-column detail layout and giving pickup information priority over the longer description. [Working plan](JAJI_PRD_REVIEW_PLAN.md#desktop-web-design-review)
- **Check:** During desktop browser QA, **given** a listing at the desktop breakpoint, **when** it renders, **then** the image is on the left and the right column presents title and price, pickup facts, and description in that order. **Show contact** is the primary action in the seller section. The PRD’s 360 px acceptance check still applies outside this desktop design decision.

**DEC-004 · Replace generated phone numbers with copyable demo contact IDs**

- **Why:** CEO review D6 superseded the conditional decision to keep generated numbers. The current values fall inside an allocated numbering range. A visibly non-dialable ID preserves the copy interaction. [Working plan](JAJI_PRD_REVIEW_PLAN.md#d6--preserve-the-copy-interaction) · [NCC numbering plan, row 36](https://ncc.gov.ng/sites/default/files/2024-11/Standards-National_Numbering_Plan_202210.pdf)
- **Check:** Before hosting, **given** a revealed contact panel, **when** the buyer selects **Copy demo ID**, **then** it copies the exact visible ID. With the clipboard unavailable or denied, the ID stays visible and feedback appears. **Call seller** gives simulation feedback without placing a call. Verify the panel displays no phone number.

**DEC-005 · Measure activation with an unprompted simulated call**

- **Why:** CEO review D3 aligned the metric with the prototype’s first-visit buyer journey. EXP-001 measures ad opens after a location prompt and requires a separate comparison to estimate lift. [ADR](ADR.md) · [Observation log](OBS_LOG_jiji.md#experiment-your-best-ice-idea)
- **Check:** In the usability lab, **given** 10 first-time buyers in fresh sessions with the same shopping instructions, **when** they explore without coaching, **then** activation passes if at least five participants independently tap **Call seller**. Count each participant once. Record ad opens, pickup comprehension, and drop-off separately in an anonymous tally.

---

## Open findings from the reviews

- **Design:** Choose whether missing pickup facts use a fallback in each row or a single message for the group. [Working plan](JAJI_PRD_REVIEW_PLAN.md#desktop-web-design-review)
- **Engineering:** Confirm the proposed fallback to the whole state if a saved city no longer belongs to it. [ADR](ADR.md)
- **Verification:** Check that both homepage guides lead to three to five actionable safety steps each. The seller guide’s current steps are mostly about selling mechanics. Browser acceptance, hosted-demo verification, and the usability lab remain pending. [ADR](ADR.md#engineering-findings-and-release-verification)
