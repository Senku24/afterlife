# AFTERLIGHT • AI handoff • 19 December 2026

**Checkpoint** — iPhone Life RPG in preproduction. V1 is the intended product release. V2 denotes a second visual study. No iOS application, production 3D assets, working backend or user-test results accompany this handoff.

## Paste this into a new chat

> Continue AFTERLIGHT as my critical product, game design and iOS architecture partner. Read START-HERE and the decision register before making recommendations. If you received only AFTERLIGHT-Context.md, the same material is embedded there. Treat the latest owner directions and D01–D18 as binding. Identify assumptions explicitly. Keep the conversation practical, challenge weak ideas, and avoid repeating choices I already made. Stay in design review until I explicitly request implementation.
>
> Start with the rooftop and the first week. Walk a student who never trains and a lifter through the same story milestone. Show the real action, the exact feedback, the visible change to the survivor and rooftop, and the next available mission route. Reference the relevant screen IDs. Flag any missing states and propose one concrete improvement per path. Distinguish what you actually inspected from what was described. Ask only questions that materially affect the next design decision.

## Transfer instructions

- **ZIP support** — extract the folder and give the new assistant this file first. Use the PDF index to inspect a flow. Open individual PNGs only for screens under review.
- **Text only** — upload AFTERLIGHT-Context.md separately. It combines this brief, the active product spec, design notes, screen copy and archived research. Use it as a snapshot. The archive is last and can be omitted for a smaller context.
- **Small context window** — send this file, Product/01-Decisions.md and DESIGN.md, then the relevant Product chapter. For visual critique add AFTERLIGHT-Home.png, Art/Cast-and-paths.png and the two rooftop paintings. A text file cannot show composition or lighting.
- **After each decision** — update Product/AFTERLIGHT.md first, then affected design notes, examples and screen references. Record date, old and new choice, owner, rationale, affected systems and validation. Numbered chapter extracts and the standalone text export are read-only snapshots. Regenerate or discard outdated copies. Keep a single editable product authority.

## What changed since the product document

The owner moved from a fitness-first concept to a Life RPG from day one. A student must be able to finish the same main story as a lifter. Daily discipline drives the fiction. Narrative leads, with an increasingly comfortable home and long-term personal comparison as supporting rewards. The target is 7/10 immersion with 3/10 effort. Use authored scenes and fast logging.

The original product header and history predate the concept art. Visual exploration has since reached study 02. The owner liked the amber and charcoal direction, requested a wider perspective with useful rooftop props, realistic human proportions, an ordinary untrained starting body, clearer long-term growth, better type and a premium interface. They rated the earlier UI 7/10. There is no recorded approval of the revised mockups. The specific fonts, presets and layouts are candidates. The old request for documentation only described that earlier task.

## Evidence and decisions

1. Apply newer explicit owner choices first. Preserve D01–D18 unless explicitly changed. Read sections 2–11 for reasoning and proposals.
2. DESIGN.md and the atlas illustrate the second study. The 90 states are independent examples across 30 flows. They do not form one continuous account record. A linked PDF index navigates pages. Buttons inside the phone pictures are static.
3. Historical inspiration, Setborne research and the first six concepts are evidence of exploration. Exclude gym-only gates, franchise likenesses, permanent stat loss, calorie-driven appearance penalties, mandatory ads, free roaming and V1 PvP from the working baseline. Recovery ads remain an open idea. The proposed default is off.
4. Verify dated claims, public name availability, pricing, market data, platform rules and asset rights before commercial use. Preserve the research distinctions between public evidence, inference and unavailable private community discussions.

## Review before committing engineering time

| Question | Current direction | Test or next decision |
|---|---|---|
| Is progress readable without a gym? | Same story, different approaches | Compare a week of study with a week of training. Require a persistent visual reward for each. |
| Can Home stay immersive and fast? | Elevated wide shot with a compact sheet | Compare S10–12 with S13–15. Show where a player taps if the scene is still loading. |
| Does the survivor visibly grow? | Ordinary base, optional regional changes and a study path | Produce an intermediate stage with the same camera, face and clothes. Separate posture from muscle changes. |
| Is the story achievable? | Roughly 90 days across smaller chapters | Decide the launch chapter budget. Evaluate S55–60 against section 6 including single-track fallback, locked routes and failure. |
| Can users trust logging? | Manual fallback and optional Apple Health | Check S28–39 and S88–90. A correction or retried import must never double credit. Test timer recovery independently. |
| What does absence cost? | Temporary condition and twice-speed recovery | Set grace, pause and cap rules. Protect records, mastery and companions. |
| What can people buy? | Optional cosmetics and subscription hypothesis | S73–78 prices are examples. Clarify access after expiry and distinguish purchase restore from journal recovery. |
| What is feasible on iPhone? | SwiftUI, RealityKit, SQLite/GRDB and deterministic local rules proposed | Once authorized, test a clothed, shape-changing rig, a single rooftop and a logger on the oldest candidate device before ordering more art. |

## Files and scope

- Product/AFTERLIGHT.md preserves the complete original decision register, market comparison, story, game rules, system architecture, data model, production estimates, release checks and research appendix. Product/00 through 11 are topical extracts.
- DESIGN.md contains layout guidance and the S01–S90 inventory. Screen-catalog.json contains the design copy, sample values and action labels. It does not define actual transitions.
- AFTERLIGHT-V2.pdf, AFTERLIGHT-Home.png, Art/ and Screens/ contain the current visual study. Archive/ contains early concepts only. The two painted roof views vary slightly in geometry. Lock camera and landmarks before producing animation.
- Atlas-source/ contains the existing illustration layout utility, editable rows and font licenses. This is design tooling only. No Figma layers, rigs, models, executable app, accounts or secret keys are needed to review the package.
- SHA256SUMS lists the files in the ZIP except itself. The separate text export duplicates the written material. This is a curated project handoff, not a verbatim transcript.
