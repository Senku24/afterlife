# AFTERLIGHT • AI handoff • 19 December 2026

**Checkpoint** — iPhone Life RPG in preproduction. V1 is the intended product release. V2 denotes a second visual study. No iOS application, production 3D assets, working backend or user-test results accompany this handoff.

See [toolkit.md](toolkit.md) for local skills and MCP availability. D19 confirms a grounded opening, a reclaimed city as the dominant identity and subtle supernatural signs.

## Paste this into a new chat

> Continue AFTERLIGHT as my critical product, game design and iOS architecture partner. Read START-HERE and the decision register before making recommendations. If you received only AFTERLIGHT-Context.md, the same material is embedded there. Treat the latest owner directions and D01–D58 as binding. Identify assumptions explicitly. Keep the conversation practical, challenge weak ideas, and avoid repeating choices I already made. Stay in design review until I explicitly request implementation.
>
> Continue from ASSET-BRIEF.md. Group only essential questions and handle routine design decisions autonomously. Start with R01 after owner direction. No app coding yet.

## Transfer instructions

- **ZIP support** — extract the folder and give the new assistant this file first. Use the PDF index to inspect a flow. Open individual PNGs only for screens under review.
- **Text only** — upload AFTERLIGHT-Context.md separately. It combines this brief, the active product spec, design notes, screen copy and archived research. Use it as a snapshot. The archive is last and can be omitted for a smaller context.
- **Small context window** — send this file, Product/01-Decisions.md and DESIGN.md, then the relevant Product chapter. For visual critique add AFTERLIGHT-Home.png, Art/Cast-and-paths.png and the two rooftop paintings. A text file cannot show composition or lighting.
- **After each decision** — update Product/AFTERLIGHT.md first, then affected design notes, examples and screen references. Record date, old and new choice, owner, rationale, affected systems and validation. Numbered chapter extracts and the standalone text export are read-only snapshots. Regenerate or discard outdated copies. Keep a single editable product authority.

## What changed since the product document

The owner moved from a fitness-first concept to a Life RPG from day one. A student must be able to finish the same main story as a lifter. Daily discipline drives the fiction. Narrative leads, with an increasingly comfortable home and long-term personal comparison as supporting rewards. The target is 7/10 immersion with 3/10 effort. Use authored scenes and fast logging.

The original product header and history predate the concept art. Visual exploration has since reached study 02. The owner liked the amber and charcoal direction, requested a wider perspective with useful rooftop props, realistic human proportions, an ordinary untrained starting body, clearer long-term growth, better type and a premium interface. They rated the earlier UI 7/10. There is no recorded approval of the revised mockups. The specific fonts, presets and layouts are candidates. The old request for documentation only described that earlier task.

## Evidence and decisions

1. Apply newer explicit owner choices first. Preserve D01–D58 unless explicitly changed. Read sections 2–11 for reasoning and proposals.
2. DESIGN.md and the atlas illustrate the second study. The 90 states are independent examples across 30 flows. They do not form one continuous account record. A linked PDF index navigates pages. Buttons inside the phone pictures are static.
3. Historical inspiration, Setborne research and the first six concepts are evidence of exploration. Exclude gym-only gates, franchise likenesses, permanent stat loss, calorie-driven appearance penalties, mandatory ads, free roaming and V1 PvP from the working baseline. Recovery ads remain an open idea. The proposed default is off.
4. Verify dated claims, public name availability, pricing, market data, platform rules and asset rights before commercial use. Preserve the research distinctions between public evidence, inference and unavailable private community discussions.

## Review before committing engineering time

| Question | Current direction | Test or next decision |
|---|---|---|
| Is progress readable without a gym? | Same story, different approaches | Compare a week of study with a week of training. Require a persistent visual reward for each. |
| Can Home stay immersive and fast? | Elevated wide shot with a compact sheet | Compare S10–12 with S13–15. Show where a player taps if the scene is still loading. |
| Does the survivor visibly grow? | Ordinary base, optional regional changes and a study path | Produce an intermediate stage with the same camera, face and clothes. Separate posture from muscle changes. |
| Is the story achievable? | Roughly 90 days across smaller chapters | Budget the full season and verify chapter downloads. Evaluate S55–60 against section 6 including single-track fallback, locked routes and failure. |
| Can users trust logging? | Manual fallback and optional Apple Health | Check S28–39 and S88–90. A correction or retried import must never double credit. Test timer recovery independently. |
| What does absence cost? | Up to 25% of current stats and active XP, 2× recovery | Set grace, timing and pause rules. Protect records, mastery and companions. |
| What can people buy? | Seven days free without payment authorization, then monthly or annual Premium | Study 02 prices are examples. Apply D46 and distinguish purchase restore from journal recovery. |
| What is feasible on iPhone? | SwiftUI, RealityKit, SQLite/GRDB and deterministic local rules proposed | Once authorized, test a clothed, shape-changing rig, a single rooftop and a logger on the oldest candidate device before ordering more art. |

## Files and scope

- Product/AFTERLIGHT.md preserves the complete original decision register, market comparison, story, game rules, system architecture, data model, production estimates, release checks and research appendix. Product/00 through 11 are topical extracts.
- DESIGN.md contains layout guidance and the S01–S90 inventory. Screen-catalog.json contains the design copy, sample values and action labels. It does not define actual transitions.
- AFTERLIGHT-V2.pdf, AFTERLIGHT-Home.png, Art/ and Screens/ contain the current visual study. Archive/ contains early concepts only. The two painted roof views vary slightly in geometry. Lock camera and landmarks before producing animation.
- Atlas-source/ contains the existing illustration layout utility, editable rows and font licenses. This is design tooling only. No Figma layers, rigs, models, executable app, accounts or secret keys are needed to review the package.
- SHA256SUMS lists the files in the ZIP except itself. The separate text export duplicates the written material. This is a curated project handoff, not a verbatim transcript.


---

# AFTERLIGHT

**Product and engineering source of truth · v1.0 · 19 December 2026**  
Owner — Nixon Paul · iPhone first · Preproduction · No implementation or visual assets yet

> The world has fallen. Rebuild it by rebuilding yourself.

AFTERLIGHT is a life RPG. Workouts, focused study and ordinary habits change a human character, restore a rooftop sanctuary and unlock a story about a signal in a ruined city. A player who never enters a gym must be able to reach the highest overall level and finish the entire main story.

## 0. Instructions for a development agent

Read the decision register first. For a specific feature, read its corresponding design section, the architecture and the release checks. The research appendix preserves older ideas in their original context. If an older idea conflicts with the register, follow the register. Record later owner decisions here with date, reason, affected systems and migration implications. Keep this file portable and self-contained.

| Label | Meaning |
|---|---|
| DECIDED | Explicit owner choice or reaffirmed direction. Preserve unless the owner changes it. |
| PROPOSED | Recommended implementation, creative detail or scope. A useful starting point, subject to validation. |
| EXAMPLE | Illustrative content, names, arithmetic or tuning. Keep configurable. |
| OPEN | Requires a decision, evidence or feasibility test. |
| LATER | Outside the initial release. |
| ARCHIVE | Historical research or superseded concept. Never import its requirements automatically. |

Unmarked design details outside the register are proposals unless they directly restate a decision. This is a design record, not evidence of a working build. The current request covers documentation only. Visual development, coding, purchases and deployment are separate work.

**Navigation** — [Decisions](#decisions) · [Business and market](#market) · [World](#world) · [Activities](#activities) · [Progression](#progression) · [Missions](#missions) · [Experience](#experience) · [Architecture](#architecture) · [Production](#production) · [Roadmap](#roadmap) · [History](#history) · [Research archive](#archive)

<a id="decisions"></a>
## 1. Decision register

| ID | DECIDED | Consequence |
|---|---|---|
| D01 | Life RPG from release one, with some digital companion qualities | Fitness, knowledge work and everyday routines are equally legitimate. No mandatory workout, food log, wearable or body measurement to complete the main game. |
| D02 | 7/10 immersion, 3/10 effort | Enjoyable even when opened just to see the character. One-handed logging and fast exits have priority over cinematics. |
| D03 | Hopeful post-apocalyptic modern urban fantasy | Beautiful overgrown ruins, a worn apartment rooftop, zombies, stylish action and occasional intense survival horror in selected missions. Home remains a sanctuary. |
| D04 | Evolving narrative, quests, enemies and bosses lead progression | Increasing comfort, possessions, new locations and historical self-comparison support the story. Player competition waits. |
| D05 | Human avatar with realistic proportions and stylized detail | Users can resemble themselves or choose a fictional persona. V1 supports faces, hair, complexion, frames and clothing. Advanced sliders and tattoos later. |
| D06 | Change character and clothes after onboarding | All earned progress moves with the player. Offer original free and premium presets and compatible clothing. No progress fragmentation. |
| D07 | Enhanced human abilities with restrained supernatural effects | Keep their origin ambiguous initially. Later reveal an unexplained phenomenon gradually manifesting through development. No early commitment to a mutation or technology explanation. |
| D08 | Predominantly silent avatar | Occasional prewritten dialogue tied to achievement, story, context or return. No need for a conversational AI in V1. |
| D09 | No initial companion | Unlock through earned progress and a rescue or discovery. An idle pet at account creation would undermine the milestone. |
| D10 | Stat-gated missions with stat-gated approaches | Preview eligibility, select among qualifying approaches, then watch the outcome. Alternative routes protect non-gym players. No free roaming or manual combat. |
| D11 | No player death | Failure produces a different outcome, clue or next step. No loss of real records, permanent progress or ability to log. |
| D12 | Hybrid tracking | Apple Health where available and authorized, trusted manual logging everywhere, startable timers such as a 25-minute study session. |
| D13 | Deep workout logging and focus sessions, lighter general habits and food | Exercise-specific visual development matters. Intellectual activities require comparable visible consequences. |
| D14 | Meaningful, recoverable deterioration after long absences | Recover previously attained condition at twice the regular rate. Preserve long-term accomplishments. Exact thresholds and ad-based bypass remain unresolved. |
| D15 | Full-screen reactive 3D home with native expandable sheets | Scene changes automatically. Players can inspect, select and customize without walking an avatar around. |
| D16 | Apartment customization within predefined positions | Choose upgrades, furniture styles and compatible placements. No arbitrary object positioning or physics editor. |
| D17 | First substantial arc targets roughly 90 days of consistent use | Divide into smaller monthly chapters. D52 requires all chapters ready at launch. Avoid calendar locks and overdue story debt. |
| D18 | iOS first, production quality, sustainable subscription business | Explore optional cosmetics and character sales. No multiplayer in V1. Validate willingness to pay and recurring content costs. |
| D19 | Progressive reveal with a reclaimed city as the dominant visual identity | Begin grounded. Greenery, inhabited rooftops and repaired infrastructure dominate. Keep early supernatural signs subtle and open to interpretation. D23 sets the eventual ceiling. The cause remains open. |
| D20 | Ordinary survivor and former messenger | A delivery explains the notebook and rooftop. One shared history across presets. |
| D21 | Original fictional city with global architectural influences | Give districts a coherent local identity. Name still provisional. |
| D22 | Start isolated, discover small communities, then wider settlements and factions | Introduce people gradually. No faction management required in V1. |
| D23 | Enhanced human to extraordinary abilities with selective spectacular exceptions | Preserve subtle beginnings and human identity. No requirement for transformations in Season One. |
| D24 | Consistent goal tracking comes first. Keep setup and story light | Reach a real goal quickly. Progress the avatar and world through ordinary logging. Finish planning the 90-day V1 story before asset production. |
| D25 | Moderate deterioration after prolonged inactivity | Current stats and active XP can fall by at most 25%. Preserve lifetime mastery, records, completed achievements, possessions and companions. Recover losses at 2× up to the prior peak, then resume normal gains. |
| D26 | Hybrid XP | Reward planned commitments, effort with diminishing returns, and weekly consistency. Develop specialized attributes through relevant activities. Exact weights remain open. |
| D27 | Protected level milestones | Every fifth overall level reached becomes a permanent floor. Inactivity can reduce intervening levels within D25 limits. Recovery runs at 2× to the previous peak. |
| D28 | Seven primary attributes with specialized subskills | Show Strength, Endurance, Intelligence, Focus, Wisdom, Vitality and Discipline on the character overview. Open each attribute for specialization details. |
| D29 | Earnable, interchangeable classes | Activities unlock classes permanently. Players choose any earned class, with distinctive poses, abilities, animations and cosmetic details. No onboarding choice or mandatory class for the main story. |
| D30 | All seven classes at V1 launch | Vanguard, Architect, Monk, Ranger, Strategist, Guardian and Polymath are standard earnable classes. No secret or deferred classes in this roster. |
| D31 | Hybrid class benefits | Equipped classes offer distinctive mission approaches, signature abilities, modest passive bonuses and exclusive cosmetic progression. No class bonus increases real-world activity XP. Every main mission retains a class-independent route. |
| D32 | Hybrid class unlocks | Meet attribute and consistency requirements, then experience a distinct awakening event for each class. Unlocks are permanent. Exact thresholds and rewards remain open. |
| D33 | Essential V1 avatar customization | Four face presets, six hairstyles, six skin tones, two body frames, two starting physiques, preset eye and hair colors, basic facial hair, complete outfits and limited accessories. Share one skeleton and compatible body geometry wherever feasible. Expand presets later. |
| D34 | Six independent visual regions in V1 | Shoulders, chest, back, arms, legs and core develop according to logged movements. The workout catalog can track finer muscle detail independently. |
| D35 | Six visual stages with gradual interpolation per region | Each region progresses independently from baseline through emerging, active, athletic, advanced and elite. Exact thresholds and timing remain open. |
| D36 | Full non-physical progression | Show growth through the environment, survivor behavior, wearables and tools. Advanced attributes gradually reveal supernatural manifestations at significant milestones. Keep everyday Home behavior grounded. |
| D37 | Hybrid rooftop progression | Story milestones transform the home, relevant activities develop stations, and players spend earned resources on optional furniture, equipment and customization at predefined positions. |
| D38 | Season One ends at Stage 4, Comfortable Apartment | Progress from Survival Camp through Basic Shelter and Established Base. Reserve Luxury Rooftop and Sanctuary housing for later seasons. |
| D39 | Cinematic hybrid Home camera | An elevated wide view opens into predefined close views when players tap stations. Use smooth transitions and contextual survivor actions. Preserve direct logging and avoid free roaming. |
| D40 | Twelve progressively unlocked V1 stations | Start with simple essentials. Achievements, shelter upgrades and story milestones unlock additional interactions. All tracking stays accessible from day one. |
| D41 | Three V1 resources | Earn scrap from missions and achievements for furniture, construction and equipment. Discover blueprints to unlock designs. Earn energy through real activities for optional expeditions and side missions only. |
| D42 | Activity-linked expeditions only in V1 | Completing a linked real activity resolves the expedition. Workouts, focus sessions, ordinary habits and manual entries qualify. No idle countdown or instant energy-only payout. |
| D43 | Smart expedition assignment | Recommend an eligible expedition alongside the next activity. Players can accept, change, ignore or assign immediately after logging. Show the energy cost and require explicit acceptance. Logging never depends on assignment. |
| D44 | Seven-day trial, then monthly or annual Premium | Both plans cover Season One and all subsequent seasons while active. Annual access lasts one year per paid term. No Lifetime offer or permanent free tier. |
| D45 | Automatic trial without payment authorization | Start seven free days on first use. No automatic charge or conversion. The player must explicitly purchase a plan to continue tracking and playing after expiry. |
| D46 | Read-only access after expiry, with 30 days of protection | After trial or paid access ends, allow inspection of the avatar, rooftop, achievements and history. Suspend deterioration for 30 days. From day 31 apply ordinary inactivity rules while access remains expired. |
| D47 | Accelerated seven-day Premium trial with optional future previews | Give full feature access, faster early progression through real actions and labeled previews of future avatar, housing, class and mission milestones. Previewing grants no rewards. |
| D48 | Accelerated introductory chapter | Front-load meaningful earned milestones in First Light. Keep normal XP rates throughout trial and paid play. No login rewards, calendar gates or skipped story on expiry. |
| D49 | India launch pricing target | ₹299 monthly or ₹1,999 annually. Validate locally. Set other storefronts separately using competition, costs and paid demand. |
| D50 | Optional one-time cosmetic purchases | Premium includes a substantial earnable collection and all gameplay features and abilities. Extra outfits, character looks and housing themes are permanently owned and purely aesthetic. |
| D51 | US launch pricing target | US$4.99 monthly or US$29.99 annually. Other storefronts beyond India and the US remain open. |
| D52 | Complete Season One before public V1 launch | Bundle introductory content and progressively download later chapter assets. All roughly 90 days of story must be finished, tested and available at launch. No calendar locks. |
| D53 | Smart chapter downloads | Automatically preload upcoming chapters over Wi-Fi. Require permission before cellular downloads. Offer Download All for offline access to the full season. |
| D54 | Optional accounts with automatic cloud backup and device migration | Start locally without registration. Offer Sign in with Apple and Google Sign-In (OAuth 2.0 / OpenID Connect). Continuous multi-device synchronization is outside V1. |
| D55 | Selective encrypted cloud backup | After consent, automatically back up game progress, goals and routines. Workout history, study history, nutrition and private journal entries each require separate opt-in. Exclude HealthKit-derived records by default pending privacy review. |
| D56 | Account-based recovery for V1 | Sign in with the linked Apple or Google account to recover an encrypted cloud backup. AFTERLIGHT manages encryption keys. No personal recovery key or end-to-end encryption in V1. |
| D57 | Adaptive hybrid navigation | Floating Home dock for Home, Activities, Missions, Character and Journey. Use expandable native activity sheets and standard iOS navigation for details. Hide the dock during immersive scenes and active sessions. |
| D58 | Adaptive cinematic Home with balanced default | Show portrait, level, XP, today’s progress, next activity and dock by default. Adapt for active sessions, completion, rest and return. |

**Name.** AFTERLIGHT is the current project and document name. App Store, domain and trademark clearance remain open. The proposed public line is “Rebuild your world. One day at a time.”

<a id="market"></a>
## 2. Customer, market and commercial thesis

The product serves people who enjoy progression systems and repeatedly lose momentum with personal goals. Recruit across three groups, including inconsistent gym-goers, students or developers with no gym routine, and people balancing both. Include experienced loggers as a usability benchmark. A user with limited mobility, a late schedule or no connected device must have an independent route.

| Direction considered | Strength | Main disadvantage | Outcome |
|---|---|---|---|
| Fitness RPG | Clear outcome and familiar workout loop | Excludes non-lifters and faces strong direct substitutes | Keep the detailed tracker |
| Life RPG | Several ways to build a meaningful identity | Harder content balance and larger scope | Core from day one |
| Digital companion | Attachment, personality, continuity | Conversation and pet care could overshadow the user | Adopt quiet behavioral cues and an earned companion |

**Why this might work.** Two people who complete the same number of commitments should solve the same problem differently. A reader restores a terminal. A lifter moves debris. A meditation-focused player detects a signal. The outcome remains recognizable months later in the apartment. Users should be able to explain what they did to cause each change.

**Why it might fail.** Users may enjoy the first reveal and return to Hevy. Intellectual work may look less impressive than muscle development. Poor logging, overwhelming navigation, expensive clothing variants, game chores and punitive recovery can erase the benefit. A good first chapter proves little about subscription renewal.

### Competitive position

| Reference | Borrow | Risk to avoid |
|---|---|---|
| Levla | Useful tracker, linked skills, playable onboarding, anticipation and optional community | Its idle economy, social moderation and content burden are costly to reproduce |
| GTA VI | Distinct feedback for reps, sessions and sustained effort, shared animation systems and ambient life | Never treat game schedules as medical guidance or assume a universal +2 per rep |
| Muscle Meteor and Bodyverse | Regional transformations, timeline, simulated body and food links | Visual growth alone is already available. Avoid presenting fiction as a body scan |
| Ossa, FitVerso and QuestFit AI | Ranks, bosses, import and evolving classes | A collection of similar features is easy to imitate |
| Hevy and Healthify | Low-friction fitness and meal logging | Trying to match two mature databases at launch could consume the entire product budget |

See Appendix A for the complete earlier research, direct sources, Indian prices, founder disclosures, Discord evidence, public review samples, store figures, comparisons, studies and their limitations. These are prior research snapshots retained from this session. No current revenue, retention, ranking or demand claim has been independently audited. Market size, acquisition costs for AFTERLIGHT and actual willingness to pay are unknown.

### Business model and experiments

**D44–45 · Access model.** Seven free days begin automatically on first use without a purchase prompt. Show the trial end date. After expiry, require explicit selection and purchase of monthly or annual Premium. Both include all available story seasons during the paid term. A season released during the term becomes available immediately without a separate fee or extension of the term. Access ends at expiry unless renewed. Starter content is included during valid access.

**D46 · Expiry.** Protection begins when access actually ends, including after cancellation at the end of a paid term. No logging or new progression while expired. Export, deletion and purchase restoration remain available. Restoring purchases and recovering a journal remain separate operations. Exclude the protected interval from deterioration calculations. After 30 full days resume the ordinary schedule, grace rules, 25% cap and five-level floors without retroactive losses or an extra payment penalty. Renewal restores logging. Recover any losses through activity at 2× to the previous peak.

**D47 · Trial.** Keep earned milestones and apply D46 at expiry. Full feature access respects earned unlocks. Preview examples never alter the journal, inventory or story. **D48** accelerates First Light through frequent early rewards. The trial clock determines access only. Continue unfinished milestones after purchase without resetting or replaying grants. D14 recovery remains separate.

**D49 · India.** ₹299 monthly or ₹1,999 billed annually. Save ₹1,589 against twelve monthly payments. See [international pricing research](INTERNATIONAL-PRICING.md) for provisional tests.

**D50–51 · US and cosmetics.** US$4.99 monthly or US$29.99 billed annually saves US$29.89 against twelve monthly payments. Cosmetics remain owned and restorable after expiry. D46 still limits interaction to read-only until access resumes. No sold abilities, class unlocks or stat bonuses.

**Open.** Other storefront prices, milestone thresholds, cosmetic catalog and item prices.

**Commercial test.** Measure first-week use, conversion and renewals by plan. Compare revenue with content and support costs. Avoid selling XP, recovery, energy and mission odds. Recovery ads remain unresolved, default off.

Recruit in permitted communities and local gyms or study groups, initially including Gurugram and remote English-speaking iPhone users. Compare a short training transformation, a late-night desk restoration and a mixed week. Offer optional private previews of a shareable 15-second recap. The default share contains the fictional world only. Validate the audience before treating India as the only market or iOS as the permanent platform boundary.

<a id="world"></a>
## 3. World bible and narrative

**DECIDED · D19.** Nature reclaiming a modern city defines everyday life. Progress is visible in places people make habitable again. Strange events begin at the edge of perception. Preserve D07’s ambiguity.

**D20–24 · Season One planning.** An ordinary messenger begins alone in a fictional city with its own mix of global influences. Contact expands from one person to small communities. Larger factions and exceptional powers can develop later. See [the compact season outline](WORLD-AND-STORY.md). Month labels describe progression within the launch season.

**D25 · Lapses.** Moderate deterioration applies to current stats and active XP. Grace, timing, evidence of absence and category scope remain open.

### Season one — The Signal

PROPOSED — Seven years after a mysterious collapse, isolated survivors inhabit a city reclaimed by nature. The hostile infected are called the Hollow. The protagonist awakens on an apartment rooftop with a damaged radio, backpack, mattress, broken solar panel, a few personal belongings and a notebook of coordinates. Each night, an emergency broadcast repeats and a distant building lights up for exactly sixty seconds. Someone may still be alive.

Restore a shelter, trace the transmission and reconnect survivors. Keep the cause of the catastrophe uncertain. Biological origins appeared in an early pitch. The player's extraordinary abilities must remain ambiguous even if characters speculate about the infection. Reveal clues through recovered messages, changing surroundings and unusual feats.

| Story beat | Place | Objective | Proposed pacing |
|---|---|---|---|
| Prologue | Rooftop | Create a sanctuary and witness the light | Month 1 |
| 1. First Light | Apartment building | Restore power | Month 1 |
| 2. Dead Frequency | Nearby rooftops | Repair the radio | Month 1 |
| 3. Below | Basement | Secure street access | Tease in month 1, expand in month 2 |
| 4. Empty Streets | Residential district | Find a survivor | Month 2 |
| 5. The Crossing | Metro | Reach another district | Month 2 or 3 |
| 6. Sanctuary | Hospital | Establish a settlement | Month 3 |
| 7. The Signal | Broadcast tower | Investigate the source and open the next mystery | Month 3 |

Potential bosses include the Warden in the basement, the Echo in the metro, the Collector in a shopping district, the Behemoth near industrial machinery and the Shepherd at the tower. These are candidates. Do not silently commission all five.

### Shelter and world state

**D37 · Hybrid progression.** Apply major story transformations and activity-driven station improvements automatically. Preserve compatible player-selected furnishings. Grant essential story functions even if the player saves all resources. Example — First Light restores power, study adds a circuit chart, and the player can spend scrap on a workbench or keep the crate.

**D38 · Housing sequence.** Season One covers Survival Camp, Basic Shelter, Established Base and Comfortable Apartment. Days 1, 14, 45 and 90 are pacing examples only. Story milestones trigger the upgrades. Later release timing for Luxury Rooftop and Sanctuary remains open.

| Area | Starting state | Developing state | Long-term reward |
|---|---|---|---|
| Housing | Torn tent and mattress | Repaired cabin | Rooftop penthouse |
| Power | Flashlight | Solar array | Independent power |
| Physical training | Rusty weights | Working gym | Training facility |
| Study | Crate and notebook | Desk and books | Research lab |
| Kitchen | Camping stove | Functional kitchen | Fully equipped kitchen |
| Garden | Empty planters | Small garden | Greenhouse |
| Communications | Damaged radio | Transmitter | Communications center |
| Defense | Barricade | Reinforced entry | Automated defenses |
| Transport | Broken bicycle | Motorcycle | Armored vehicle |
| Household | Alone | First companion | Survivor community |

The mirror compares previous selves. The wardrobe previews outfits. The balcony hosts reflection. A trophy wall and dated keepsakes connect milestones to actual weeks. A reader can live in a luxurious shelter without lifting. Specializations change the route, details and optional rewards.

**D40 · Station roster.** Training area, study desk, kitchen, bedroom, garden, radio station, mirror, wardrobe, trophy wall, workshop, companion corner and balcony. The companion corner activates only after rescue. Keep appearance editing available before the wardrobe station unlocks. Specific triggers remain open.

**D39 · Home camera.** Preserve the wide view for comparisons. Station inspection is optional. Keep a text alternative and a direct return to Home.

Use predetermined camera views, modular furniture anchors, compatible item variants, occupancy rules and character interaction points. A desk upgrade must preserve seated animation alignment. Ambient changes include local daylight, seasons, rain, birds, moving cloth, distant infected silhouettes, rare transmissions, helicopters and city lights. Prefer local scripted weather over requiring location. Keep horror in selected missions with a skip or summary option. Test intensity, accessibility and rating before distribution.

### Character and companion

Allow a self-inspired human or an independent fictional persona. V1 options include name, compatible body frame, face presets, skin tone, starting build, hair and color, eyes, facial hair and outfits. LATER — detailed sliders, body proportions, tattoos and richer accessories. Use original art and documented commercial rights. Real franchise characters such as Lucia and Jason and trending anime characters were early references, never cleared assets.

Starter examples were Axel, Mira, Kai and Ren. Premium concepts were Dante, Nyx, Viktor and Raven. Contemporary, streetwear, manga-inspired, tactical, cyberpunk and gothic looks were explored. Treat these as naming and styling sketches. Prioritize a coherent survivor collection. D33 fixes four face presets for launch. Named looks can reuse those faces. Final free/paid split is open.

Switching looks changes appearance and compatible equipped clothes. It preserves ownership, mastery, condition, activity records, world, mission outcomes, achievements, recipes and companion. Remember outfits per preset. Use a fallback outfit if incompatible and retain the item. Decide whether historical shots display the original or current look. Preserve enough snapshot data for either.

EXAMPLE — “A Sound in the Rain.” The protagonist hears scratching at a rooftop door during a storm. At level 5, 20 completed commitments, Discipline 5 and an established basic shelter, a short rescue unlocks a dog. Test when a normal non-gym user qualifies. The player can name it. It sleeps nearby, greets the player and joins selected missions. No harm from inactivity. A cat, raven, drone, wolf or anomaly creature were later possibilities. Budget for one companion at most in V1.

### Dialogue and behavior

A small state machine chooses idle movement by context, time, recent activities and available furniture. Reading moves a bookmark, study activates a workstation, meditation changes breathing, training prompts stretching, rest can show sleep. Trigger rare gestures at first records or return. Give a story beat priority over ambient chatter. Suppress repeats, respect quiet mode and store the last shown event. Prewrite roughly 150–250 lines only if the production budget permits.

| Trigger | Example line |
|---|---|
| First workout | “Let's see what we can still do.” |
| Personal best | “That used to feel heavier.” |
| Night study | “The city's quiet. Good time to think.” |
| Meditation | “For a moment, everything stopped.” |
| Week completed | “Wasn't pretty. Still counts.” |
| Short absence | “There you are.” |
| Long absence | “I've kept the lights on.” |
| Power restored | “I missed that sound.” |
| Shelter milestone | “Almost starting to feel like home.” |

Keep motivational lines rare. No guilt, pleading companion, constant congratulations or required LLM calls.

<a id="activities"></a>
## 4. Activity product and everyday flows

### Onboarding

PROPOSED · Choose one goal and confirm an editable target and schedule. Start with a changeable default survivor. Open Home with the relevant action ready. Offer customization, more goals and permissions in context. Keep S01–09 as optional or combined states. No mandatory cinematic, account, demo record or paywall. Test whether a new player can start a real activity within 30 seconds. A timer start is not a completed goal.

An optional alternative for existing users is a local review of up to 90 days of Hevy workout exports, producing a personal origin story. Show matched and unmatched exercises and units. Allow correction, cancellation and safe reimport. Provide equivalent newcomer and non-lifter experiences. Import is a proposed acquisition experiment, not a release dependency.

### Four input paths

| Mode | Examples | Behavior |
|---|---|---|
| Connected | Authorized workout summaries, steps, compatible sleep or dietary records | Show provenance. Missing data is unknown. Never guess detailed lifts. |
| Timed | Study, coding, reading, meditation | Start, pause, resume, finish, cancel, review elapsed time and award once. |
| Quantitative | Weight, reps, pages, servings, hydration, protein | Explicit units, repeat last, edit, undo and deduplicate. |
| Check-off | Routine, task, journal or custom habit | One tap. Allow skip and reschedule. Trust the user. |

**Workout target.** Templates and custom routines, searchable catalog with muscle maps, custom exercises, previous-value autofill, kg/lb and per-side semantics, bodyweight and timed exercises, normal/warmup/drop sets, supersets, rest timer, swaps, notes, partial finish, personal records, volume, history, muscle distribution, export and offline continuity. Candidate initial catalog of 40–60 exercises. Prioritize repeat-set speed and correctness over catalog size. Test import compatibility before promising it.

A returning lifter sees 18 kg per dumbbell × 8, adjusts if needed and confirms one-handed. Save, haptic, regional flash and timer begin immediately. Full reactions can wait until rest or finish. Attach a matching external summary to this session. An external summary without movements earns general attendance only. Offer movement selection to earn specific region progress.

**Focus target.** Presets of 15, 25, 45, 60 and 90 minutes, custom duration, stopwatch, project labels, breaks, pause, optional sound, background continuation, Lock Screen timer, session history and summaries. DSA, Swift, writing, interview practice and language study can be separate projects. At 25 minutes, finish once and show the recovered transmission. Preserve actual elapsed work for partial sessions. Completion documents a logged session, not proven learning. Leave blocking and AI coaching for later.

**Habit target.** Checkbox, counter, duration and numeric quantity. Define category, goal, schedule, frequency, reminders, unit, related scene and sensible attribute defaults. Example — Spanish, 30 minutes five days weekly, Intelligence with Focus support, study desk. Users choose meaningful habits without choosing arbitrary XP. Offer pause, skip, weekly targets and a return path. Pins, bulk snooze and multiple reminders are useful usability candidates from Levla.

**Nutrition target.** Optional kcal, protein, carbohydrate and fat totals, saved meals, quick entry, repeat/copy, custom portions and recipes, daily and weekly summaries. Example — save an actual dal, roti and paneer meal with editable portions. Pick one source per relevant interval to prevent doubling. Distinguish unknown, incomplete and complete days. Rich food search, regional database, barcode and photo recognition are deferred.

**Food safety default.** Earlier ideas linked excess kcal to fat, deficits to thinness and exceeding protein targets to faster muscle growth. Do not implement these mappings. A target is not a measurement of tissue change. Offer private neutral summaries, optional fictional kitchen or cooking reactions and a fixed-body mode. No under-eating rewards, compensatory workouts, diet leaderboards or stories locked behind food. See the evidence in the archive.

<a id="progression"></a>
## 5. Game rules and progression architecture

Separate player level, permanent skill mastery, visible regional development, temporary condition and settlement reputation. A player can be intellectually specialized and reach the same overall level as a balanced player. Count a real action once toward general progression even when it grants multiple skill contributions. Derive Discipline from honoring plans, realistic weekly goals and returning after a setback. It cannot be logged as a standalone action.

**D28 · Confirmed structure.** Seven primary attributes open into specialized subskills. Proposed examples include regional development under Strength and knowledge areas under Intelligence. Exact subskills and scoring remain open. Derive progress from existing logs without requiring extra check-ins.

| Code | Skill | Representative activities | Visible consequence |
|---|---|---|---|
| STR | Strength | Resistance work, calisthenics | Regional development, lifting a gate |
| END | Endurance | Walks, running, cycling, swimming | Scouting, traversal, movement |
| INT | Intelligence | Reading, learning, courses | Plans, devices, research and terminals |
| FOC | Focus | Coding, uninterrupted work | Precision, workstation and security |
| WIS | Wisdom | Reflection, meditation, journaling | Calm posture, noticing clues and distractions |
| VIT | Vitality | Chosen food, hydration and sleep routines | Fictional energy, kitchen and shelter life |
| DIS | Discipline | Sustained adherence to one's own plan | Leadership, emblems, settlement milestones |

These fictional attributes represent recorded investment. They do not measure actual intelligence, health or readiness. Use repeated active weeks for lasting mastery. Time off never deletes history. Completing all main chapters must not require maxing each attribute.

**D26 · Proposed tuning.** Test 60% planned commitments, 25% effort and 15% weekly consistency as shares of a weekly XP budget. Compare equivalent adherence across schedules. Splitting a session into extra logs must not increase its payout. D27 sets the overall level floor.

### EXAMPLE balancing values

| Activity | Skill award | Energy example |
|---|---|---:|
| Read 30 minutes | 10 INT, 3 FOC | TBD |
| Study 25 minutes | 12 INT, 8 FOC | 15 |
| Code one hour | 15 FOC, 5 INT | TBD |
| Meditation 10 minutes | 8 WIS, 4 FOC | 10 |
| Planned gym session | 15 STR, 5 END | 25 |
| Walk 30 minutes | END | 15 |
| Swim 30 minutes | 15 END, 3 STR | TBD |
| Optional nutrition check-in | 5 VIT | 10 |
| Journal | 10 WIS | 10 |
| Daily priorities | Adherence credit | 15 |
| Planned week | 25 DIS | TBD |

These are independent examples from brainstorming. Do not stack session, set, import and daily awards without a tested ceiling. Other illustrative values included 15 INT + 5 FOC for mathematics and 10 WIS + 5 FOC for 15-minute meditation. Tune equitable earning rates across schedules. Separate work duration from game payout caps.

Candidate next-level cost in XP is **50 + 8L + 0.4L²**, with L the current level. Round consistently. Costs at levels 1, 10, 20, 50 and 99 are 58.4, 170, 370, 1,450 and 4,762.4. Candidate mastery cap 100. The formula and sample gates have not been reconciled. Starting at 1, reaching 20 costs 3,458 XP before rounding. At 12 INT per study session, that takes 289 such sessions without other awards. A daily learner would miss the proposed 90-day window. Rebalance the curve, mission gates or awards in simulation before locking any of them.

Test specialist equivalence with the earlier 345-point examples in STR/END/INT/FOC/WIS/VIT/DIS order. Athlete 85/65/20/35/15/55/70, engineer 12/20/85/75/40/43/70 and mixed 45/40/50/45/35/60/70. Overall level calculation remains open.

**D29 · Classes.** Earn through activity and equip by choice. Losing condition or changing survivors never removes an earned class. Switching leaves XP, skills, journal and story intact. Recent activity may suggest a class without auto-equipping it.

**D30 · Launch roster and primary attributes.** Vanguard (STR/END), Architect (INT/FOC), Monk (WIS/DIS), Strategist (INT/WIS), Ranger (END/FOC), Guardian (STR/VIT), Polymath (balanced). Unlock thresholds, recommendations and individual effects remain open.

**D32 · Proposed delivery.** Evaluate permanent attribute mastery and adherence to the player’s own plan. Offer the awakening after logging, with a skippable summary and replay. Award once even if interrupted. Architect INT 10, FOC 8 and 14 sessions is an untested example. Raw session count alone does not establish consistency.

**D31 · Proposed implementation.** Use signature abilities inside authored approaches. Preview the benefit before selection and save the equipped class with the outcome. Switching later cannot stack bonuses or repeat rewards. Test passive benefits on optional expeditions first. A shared destination limits the number of separate scenes required.

### Regional avatar model

**D34 · Six independent regions.** For V1, combine lats and upper back into back, and glutes into legs. Keep the exercise taxonomy independent of render channels. D35 defines stages 0–5 as Baseline (selected build), Emerging, Active, Athletic, Advanced and Elite. Interpolate gradually between milestones for each region. Blend within safe bounds. Preserve chosen frame, offer no-morph mode and separate temporary effects from underlying development.

| Movement | Example game contribution |
|---|---|
| Shoulder press | 65% shoulders, 25% arms, 10% core |
| Bench press | 60% chest, 25% arms, 15% shoulders |
| Pull-up | 70% back, 30% arms |
| Squat | 90% legs, 10% core |
| Deadlift | 70% legs, 30% back |
| Curl | 100% arms |

Earlier alternatives included primary +2 and supporting +1 per working set, six points per region per session, twelve weekly and a first visual change after eight points on two separate occasions. These are competing models. Pick one after testing. Do not add the two together. Warmups remain in training history. Unknown movements need mapping. Extra sets, edits and imports cannot bypass caps. No UI should urge exercise just to fill an XP bar.

**D36 · Non-physical development.** Everyday growth should remain readable without effects. Respect the player’s outfit choices and D33’s limited accessory scope. Specific tools, animations, manifestations and unlock thresholds are proposals.

For intellectual parity, test a desk evolution at INT 1/5/10/15/20/30/40/50/65/80/100 covering notebook, reading corner, repaired radio, laptop, electronics bench, workstation, drone station, research lab, automation, unusual technology and a landmark facility. Where an item is also a story prerequisite, provide a general route to the basic item and make the skill version an enhancement.

### Condition, absence and recovery

Permanent — lifetime progress, achieved mastery, equipment, purchases, rescued companions, milestones, historical snapshots and completed chapters. Temporary — condition, recent movement effects, momentum, dust, lights and active bonuses. Daily — current commitments and reactions.

**D27 · Level floor.** Protect level 1 until level 5, then the highest multiple of five earned. Proposed calculation — stop active XP loss at the higher of 75% of pre-lapse XP and the XP threshold for the protected level. Level 28 can fall no lower than 25 and may stop higher. Level 30 stays at least 30. Restore lost XP at 2× until the previous peak, then apply ordinary gains. No second level penalty or duplicate milestone awards.

D25 example — Strength 80 and active XP 1,000 can fall no lower than 60 and 750 from absence alone. Apply the cap to the total decline, including any effect of XP on stats. Never compound it on a reduced balance.

EXAMPLE — mastery 80 and condition 90% can display an effective value of 72. Base main mission eligibility on achieved mastery so that one absence cannot relock an earned chapter. Use temporary condition for presentation or optional advantages. Earlier candidate thresholds were 1–2 missed planned commitments without penalty, 3–5 fading effects, 6–10 small loss, 11–20 noticeable loss, then a maximum 25% penalty. Apply only after a meaningful absence, per scheduled category. Normalize for plan frequency. Never count ten unchecked tasks on one day as ten absent days. Rest, illness, injury, vacation, unconfigured habits, missing permission or missing data alone cannot trigger a penalty. Exact absence evidence and grace window remain OPEN.

Return sequence — open the curtains, restart a generator, offer one achievable commitment and show “Resurgence.” Recover at twice the normal gain only up to the prior peak, then resume normal rates. No backlog, lost companion, broken purchase or compulsory ad. Test whether decay decreases return rates compared with positive-only recovery.

<a id="missions"></a>
## 6. Missions, economy and story execution

**Immediate** — one saved action produces a haptic, a relevant gesture or a small skill delta. **Daily** — choose a priority, do it, advance a visible project and discover the next opportunity. **Long term** — different histories open different approaches, restore districts, rescue survivors and reveal the signal. Idle scenes continue conceptually when the app is closed. No need to keep a renderer running.

| Resource | Source | Purpose |
|---|---|---|
| XP | Qualifying real actions | General and specialized mastery |
| Energy | Real-world activity completion | Optional expeditions and side missions only |
| Scrap | Missions and achievements | Furniture, construction and equipment |
| Blueprints | Story milestones and discoveries | Unlock upgrade designs |

**D41.** XP measures progression separately. Main missions never require energy, directly or through mandatory side trips. Costs, caps and earning rates remain open. Default to story prerequisite plus general progress plus any qualifying route. Keep side and mastery missions specialized, bosses chapter-based, companion quests milestone-based, seasonal events accessible, secret discoveries optional and energy out of the store.

**D42–43 · Proposed settlement.** Starting or saving an activity alone never authorizes spending. Before logging, offer one-tap acceptance with a visible cost. Reserve energy only on acceptance and release it on cancellation. Resolve once on qualifying completion. For an unassigned activity, save the log and XP first, then offer an optional immediate assignment. Confirm cost and grant loot once without re-awarding XP. Prevent a second expedition on the same completion.

### Proposed mission state machine

1. Hidden → discovered by a milestone, story flag or exploration. Show requirements, rewards and constraints.
2. Discovered → eligible when prerequisites and general gates pass and at least one approach is available. Check all requirements within an approach, and allow any qualifying approach. Explain each lock and show attainable next actions.
3. Eligible → selected. Preview outcomes, select a route and confirm any cost. Capture rules version and qualifying snapshot. Reserve any expedition spend once.
4. Selected → resolved. Persist the outcome, inventory and world changes atomically. The cinematic presents a saved result. Skip, crash, replay and retry never duplicate a payout.
5. Resolved → completed or alternate continuation. A complication provides information or a follow-up. No player death. Replays with new approaches optionally unlock distinct cosmetic details with limited repeat rewards.

### Example — Mission 07, The Blackout

A substation in Sector 03 unexpectedly draws power. High threat, approximately 45 seconds. Example gates are previous mission complete, overall level 10, DIS 15. With level 12, DIS 18, STR 18, END 16, INT 22, FOC 21 and WIS 16, the following options appear.

| Route | Gate | Result |
|---|---|---|
| Force entry | STR 25 and END 15 | Locked. Reinforced equipment via the barricade |
| Override | INT 20 and FOC 15 | Available. Recover an electronics blueprint |
| Stealth | FOC 20 and WIS 15 | Available. Find an exploration item |
| General access | Alternative sustained commitment threshold | Accessible fallback for other builds, threshold TBD |

The earlier emergency example used total mastery 100, which can already be reached by the example skills. Never hard-code a lock independently from evaluated stats. Every main mission requires an attainable alternative for a non-gym, single-track or accessibility-constrained user. Avoid circular dependencies such as a radio blueprint requiring the transmission that radio unlocks.

Other encounter sketches include a pharmacy where players can break in, disable security or distract infected, and a flooded district crossed by swimming, bridge repair, raft or allies. Branch animations, props and optional rewards, then rejoin the same critical narrative point to contain production costs. A rooftop shutter can open through a press, pulley, foot lever, technical release or a discovered clue. Replay it beside an earlier self.

### Three end-to-end test stories

- A lifter logs 20 kg × 10 twice and 22.5 kg × 8. Each valid set survives offline. The shoulders react. A later milestone opens storage behind the jammed gate. Correcting a typo changes the journal once.
- A learner starts 25 minutes, locks the device and returns. The laptop recovers part of a transmission, the map changes and one award appears. Reopening cannot pay it again.
- A player meditates for ten minutes. The avatar breathes more slowly, ambient sound fades and a faint signal is noticed. A text and visual cue conveys the same clue without audio.

<a id="experience"></a>
## 7. Screen and sensory direction

| Destination | Responsibility |
|---|---|
| Home | Full-screen rooftop and character, today, next meaningful action, mission hint |
| Activities | Routines, workout session, timer, habits and quick nutrition |
| Missions | District map, prerequisites, route choice, recap, accessible replay |
| Character | Level, condition, physique, current and past looks, equipment and store |
| Journey | Activity history, statistics, milestones, transformations and weekly scenes |

**D57 · Adaptive navigation.** Use a floating five-destination dock on Home, expandable native activity sheets and standard iOS navigation in detail views. Hide the dock during immersive scenes and active sessions. Settings live in profile. Portrait, level and XP top left, today’s progress top right, character and safe touch targets centrally, occasional dialogue with room for Dynamic Type. Native bottom sheet has collapsed world, half-height priorities and full management. A logging shortcut remains usable before assets load. Provide still imagery and text for reduced motion, VoiceOver labels, captions, haptic and sound controls, adequate contrast, no color-only status and a quiet logging mode.

Timeline candidates — day one, seven, thirty and ninety days ago, now and peak. Tap any region or attribute for its source activities. A deleted record must not expose private history through a stale snapshot. Use privacy-safe optional exports.

Art direction — contemporary concrete, oxidized steel, weathered leather and fabric, reclaimed greenery, warm interior light and atmospheric city views. Rare violet anomalies and controlled moments of horror. Avoid excessive neon, giant reward overlays and crowded mobile-game HUDs. Sound includes wind, rain, radio static and distant activity with silent equivalents.

| Proposed color | Hex | Role |
|---|---|---|
| Obsidian | #101416 | Primary surface |
| Gunmetal | #20292C | Secondary surface |
| Weathered steel | #526165 | Borders and inactive decoration |
| Bone | #E8E3D8 | Primary text |
| Amber | #E9AB55 | Active objectives |
| Moss | #81966B | Restoration |
| Oxidized red | #AD4D43 | Threat |
| Signal blue | #79B9CC | Technology |
| Anomaly violet | #9576D5 | Rare effects |

Check contrast on actual backgrounds. See [first asset brief](ASSET-BRIEF.md) for delegated design defaults and D58 layout. Final artwork awaits review.

<a id="architecture"></a>
## 8. Technical architecture — proposed reference design

The owner chose native-feeling iOS delivery and the product behavior. Specific frameworks, minimum OS, sync policy, asset budgets and server deployment remain engineering candidates. No code, service, subscription, asset license or infrastructure has been provisioned. The following design connects the session diagrams into one system. Additional failure handling and contracts are implementation recommendations.

### System boundary

```mermaid
flowchart TD
    A["Manual entries"] --> D["Activity normalization"]
    B["HealthKit and file import"] --> D
    C["Focus and rest clocks"] --> D
    D --> E["Local journal"]
    E --> F["Versioned progression rules"]
    F --> G["Character and condition"]
    F --> H["Inventory and resources"]
    F --> I["Commitments and milestones"]
    G --> J["Mission and story rules"]
    H --> J
    I --> J
    J --> K["World and scene state"]
    G --> K
    K --> L["Renderer and dialogue"]
    E --> M["Native tracking UI"]
    K --> M
```

```mermaid
flowchart TD
    A["iPhone"] --> B["StoreKit"]
    A --> C["Optional account API"]
    A --> D["Content CDN"]
    B --> E["Purchase verification"]
    E --> C
    C --> F["PostgreSQL"]
    C --> G["Scheduled work"]
    G --> H["APNs"]
    I["Versioned asset pipeline"] --> D
```

The second diagram is an eventual online topology. A solo offline user can complete a session without an account, network, purchase callback, push token or loaded scene. No automatic journal upload is implied.

### Technology choices and alternatives

| Layer | Preferred candidate | Boundary or alternative |
|---|---|---|
| iPhone | Swift, SwiftUI, async services and native sheets | iOS 18 provisional. Verify on oldest supported hardware. |
| World | RealityKit inside RealityView, USD/USDZ, skeletal animation, blend shapes, authored camera tracks | Unity warrants comparison if cinematic tooling, shaders or future cross-platform combat dominate. Preserve a renderer-independent game model. |
| Art | Blender rig, shape keys, skin weights and modular props | Validate exporter and runtime. Discrete mesh stages or high-quality layered 2D are contingency options. |
| Alternative client | React Native, Expo and Spine2D as used by Levla during playtesting | Attractive for cross-platform 2D. Native iOS remains the current preference for HealthKit, timers and 3D integration. |
| Storage | SQLite via GRDB, transactional migrations and Data Protection | SwiftData alternative. Choose after migration, query, backup and replay tests. |
| Integrations | HealthKit, ActivityKit, WidgetKit, local notifications | Optional, narrowly permissioned, manual fallback. Watch app later if needed. |
| Business rules | Deterministic Swift modules with versioned data definitions | No scene or remote content directly mutates XP. No generative service needed. |
| Commerce | StoreKit 2 verified transactions and entitlement updates | RevenueCat optional for multi-platform support. Grant entitlements in exactly one place. |
| Online | Apple and Google sign-in, TypeScript, Node.js, small modular HTTP service, PostgreSQL | Optional backup and restore under D54. No initial microservices or multiplayer backend. |
| Delivery | Bundled starter assets, later Cloudflare R2 and CDN, APNs | Cache verified content. A failed manifest cannot block the core logger. |

### Modules and responsibility

| Module | Owns | Contract |
|---|---|---|
| Identity and appearance | Local player ID, chosen look, compatible wardrobes, ownership | Swap appearance without changing underlying player state |
| Plans and habits | Schedule, calendar, exceptions, reminders, target versions | Generate due commitments and explicit pause windows |
| Training | Catalog, templates, completed sets, units, notes and records | Save valid work independently of animation |
| Focus and nutrition | Session clocks, projects, meals, portions and completeness | Emit normalized facts on completion or correction |
| Import adapter | Authorization, provenance, revisions, deleted samples, unit conversion | Review ambiguous matches. No assumed exercise detail |
| Journal | Durable records and change history | One current revision per stable event |
| Progression | XP ledger, caps, mastery, condition, recovery, class and region projections | Deterministic recomputation from facts and rule versions |
| Inventory and economy | Item grants, costs, available balance, upgrades and recipes | Atomic spend and grant. Never accept negative or repeated spend |
| Narrative | Story flags, unlock checks, encounter options, outcomes and dialogue eligibility | Resolve outcomes independently from playing clips |
| World | Location, installed assets, anchors, unlocked rooms and ambient flags | Build a presentation snapshot, with no direct health service access |
| Presentation | Native UI, haptics, accessibility, scene and timelines | Observe committed state. Permit skip, pause and restoration |
| Commerce and content | Verified entitlements, asset manifests and fallback versions | Never turn purchase ownership into earned skill |
| Operations | Redacted diagnostics, migrations, privacy, exports and deletion | No raw journal text, diet, weights or health-derived profiles in analytics |

### Proposed data model and invariants

| Aggregate | Key records or fields | Required invariant |
|---|---|---|
| Player | Player ID, zone, day boundary, preferences, optional account link | One timeline across all characters |
| Look | Preset, frame, named variants, clothing slots, unlock source | Store compatibility and prior selection. Never tie mastery to a mesh |
| Plan | Habit ID, effective dates, recurrence, target, units, due slots, pause | Editing tomorrow cannot silently rewrite a closed week |
| Activity | Stable ID, type, origin, source reference, interval, local day, revision and status | An event can be corrected, deleted or merged without a second award |
| Training | Workout, movement, set sequence, kind, load, per-side basis, reps, duration, units | Consecutive identical real sets remain distinct |
| Focus | Session ID, project, target, start, elapsed, pause intervals, terminal state | Timer expiration and reopening produce one completion |
| Nutrition | Meal ID, servings, macros, selected source, completeness | Unknown remains distinct from zero |
| Mapping | Version, movement pattern, primary and supporting regions, modifiers | Unknown entries cannot silently infer anatomy |
| Ledger | Source event, reward type, target, rule version, amount, period, reversal link | Unique award effect per event and target. Corrections replace prior effects |
| Character | Skill XP, mastery, condition, recovery ceiling, regional weights and class | Time cannot erase permanent history |
| Mission | Definition version, gates, approach, resolution ID, cost, flags and payout | Guard against repeat settlement. Save chosen path |
| World | Location, slot, upgrade, blueprint, companion, narrative flags, last dialogue | A missing asset cannot undo ownership |
| Snapshot | Date, look version, shape weights, animation unlocks, room and chapter state | History and render state remain reproducible and removable |
| Entitlement | Product, verified transaction, validity and revocation | Restore purchases separately from game saves |

### Event and rule execution

1. Validate quantity, time, units, source and stable identity. Normalize time to absolute timestamps with a local calendar context. Support overnight routines and configurable day rollover.
2. Inside one local transaction save the record revision, compute the relevant award delta, update derived progress and persist pending presentation events. Expensive history rebuilds may be resumable if each update is idempotent.
3. Commit before feedback. Haptic and set timer respond immediately. Avatar and narrative consumers observe committed results asynchronously. A failed effect can be skipped.
4. On correction, reverse previous contributions, recompute the affected windows, apply caps and update charts. Preserve earned cosmetic milestones by default. Define privacy deletion separately from gameplay correction.
5. Materialize periodic snapshots for timeline and recovery. Keep old rule versions with historical awards. Rebalancing new content cannot silently remove already earned gates.
6. Track source identifiers and file fingerprints. For overlapping manual, Watch and file records, link summaries to details or ask on uncertain matches. Apply updates and deletions safely. Prevent double credit from app write-back if later supported.

Focus timer states — ready, running, paused, finished, canceled. Reconstruct elapsed time from persisted timestamps and pause intervals. Use monotonic elapsed time where available, handle device clock changes and test background, lock, termination and restart. A visual tick or notification alone never awards XP. Hide sensitive details from the Lock Screen by default.

### Narrative and content authoring

Version definitions for exercise mappings, reward tables, classes, mission graphs, scenes, wardrobe compatibility, room slots, dialogue and companion unlocks independently from saves. Each mission needs stable ID, chapter, prerequisite flags, general gate, alternative approach expressions, cost, scene variants, fallback summary, outcomes, grant IDs and resulting flags. Keep names and text localizable.

Validate the graph for missing references, circular dependencies, unreachable thresholds, missing non-physical routes, monetized prerequisites, duplicated grants and absent assets. Provide a silent, reduced-motion fallback for every scene. Reuse a common destination after a branch. Keep recurring ambient actions separate from one-off achievements and from story outcomes.

A scene timeline controls camera, character clips, prop attachment, blend weights, lights, particles, audio, subtitles and skip points. Proposed priority is safety and user input, active tracker, requested story, milestone, contextual greeting, then idle. Never steal the screen from a workout set. Resolve weighted dialogue choices with cooldowns, seen IDs, character style and current chapter.

### Online, sync and operations

**D55 · Backup scope.** Include avatar, progression, housing, inventory, missions, achievements, goals and routine configurations after backup consent. Optional history categories default off. Exclude private notes from routine templates and game snapshots unless separately authorized. HealthKit provenance overrides category opt-ins pending review. Proposed restore behavior preserves earned progression independently of omitted logs and identifies gaps without treating them as missed commitments. Removal of previously backed-up categories remains open.

**D56 · Recovery.** Explain service-managed encryption before backup consent. Restore only a backup belonging to the authenticated account. Signing in cannot recover guest-only records or excluded categories. Preview before replacing local data. Purchase restoration remains separate.

**D54 · Proposed safeguards.** Offer automatic backup as an explicit opt-in. Preserve the guest journal on sign-in or cancellation. Verify provider ID tokens on the server and key identities by provider and stable subject. Never merge accounts on email alone. Review existing backups before replacing either copy. Keep purchase restoration separate. See [Google identity guidance](https://developers.google.com/identity/siwg/best-practices) and [iOS backend verification](https://developers.google.com/identity/sign-in/ios/backend-auth).

Start from a private local journal. The proposed API owns account links, entitlement verification where needed, asset manifests, deletion requests and later challenge settlement. Store shared data in Postgres with per-player authorization, constraints and transaction logs. Separate storage for health-sensitive records would need an explicit approved policy. Do not sync raw activity by default. Prefer content IDs or minimal opted-in manual commitments for later social play.

For possible post-V1 sync, queue local changes durably, resume with cursors, deduplicate request IDs, process tombstones and preserve conflicts instead of silently overwriting activity. Offline devices cannot grant duplicate shared rewards. Rate-limit shared endpoints, validate access on every resource, keep credentials in Keychain or server secret storage and never trust client-reported competitive totals. If the service is offline, keep the journal, timer and bundled story usable.

Deliver signed or otherwise integrity-verified manifests with asset version, supported app version, size, dependencies and checksums. Download to staging, verify, switch atomically and retain the last good set. Keep starter content bundled. Allow cache eviction without deleting progression. No executable updates through content packs. Pin mission definitions during an encounter.

Privacy default — granular opt-in, read-only HealthKit first, clear fitness purpose, local manual alternatives and no sale or advertising use of health data. Keep personal health information out of iCloud sync and backups. Provide reviewed local export, protected backup and tested recovery with clear limits for app deletion. Respect deletion across caches, derived views and synced records. Support in-app account deletion. Recheck applicable health, intellectual property, subscription, content rating, privacy and user-generated content requirements before launch. Apple reference links are in Appendix A. A store subscription restore alone will not restore a lost local character.

<a id="production"></a>
## 9. Art pipeline, feasibility and production budget

**First technical uncertainty** — can a dressed, animated human change physique without clipping through a shirt, bar or bench on a real iPhone? Test before committing to a full wardrobe.

1. Develop original character and rooftop concepts. Compare original commissioning, compatible licensed assets and an in-house pipeline. Recommended hybrid uses original protagonist, infected, UI, signature scenes and environment composition with licensed props and retargeted animation clips.
2. Establish one skeleton, two compatible frames, tight deformation bounds, regional shape keys, a sleeveless top and a fitted shirt. Give garments matching deformation or alternative meshes. Hide covered body where appropriate.
3. Validate shoulders, hands, bench, grip, seated desk, hair and clothing at extreme morph combinations. Test representative physical and intellectual interactions, not just idle poses.
4. Export a small USDZ and inspect animation and blend weights together in RealityKit on device. If weights reset or export loses data, fix conversion or test discrete mesh stages. Compare Unity on the same scene if tool limitations persist.
5. Bake much of the lighting. Use layered backgrounds, reusable loops and rare authored events. Pause rendering offscreen. Offer stills while recording a workout. Use staged cuts or recorded reflections instead of rendering two rigs if needed.
6. Document artist, license, permitted modifications, promotional rights, app redistribution, attribution, source files and runtime export for each asset. Recheck every asset before release.

| Provisional budget | Initial target |
|---|---|
| Model and texture | 25k–50k character triangles, mainly 1K–2K textures |
| Runtime | One foreground avatar, one active room, 30 FPS ordinary scenes and up to 60 FPS inspection |
| Download | Aim below 200 MB initially, downloadable additional environments |
| Responsiveness | Saved set acknowledgement under 100 ms, prefilled confirmation under two seconds, no network dependency |
| Device test | Sustained 20-minute session on oldest supported iPhone plus recent device, Low Power Mode, background and thermal checks |
| Character production | Shared skeleton where feasible, two frames, two starting physiques, four faces, six hairstyles, six skin tones, 6–8 proposed complete outfits, six regional controls, 20–30 clips. Earlier concept estimated 15–25 clips |
| World production | One main rooftop, two secondary mission sets, 15–20 staged improvements |
| Game content | 10–15 initial story missions, 8–12 repeatable templates, one candidate boss, up to one earned companion |
| Tracking content | 30–50 habit templates, 40–60 exercises, approximately 30–50 achievements |

All quantities are planning hypotheses. Measure artist-hours per outfit, environment stage and branch, fallback cost, license costs, runtime memory and battery. A task list is not a schedule or vendor quote. A content shortage should reduce the number of branches or variants before it compromises logging or the non-gym path.

<a id="roadmap"></a>
## 10. Validation, roadmap and release checks

**Current phase — documentation only.** No artwork, project scaffolding or code was requested for this phase. Proposed future order follows.

| Phase | Deliverable | Exit check |
|---|---|---|
| 1. Visual direction | Nine concept boards below | Compare usability, art continuity, mobile readability and scope |
| 2. Concept validation | Two equally invested player histories and a manual comeback test | Users recognize which result was theirs and return after novelty |
| 3. Feasibility and costing | Dressed avatar, one rooftop, two paths, timers, local persistence, license and cost inventory | Real-device proof, alternative engine comparison if needed |
| 4. Balance and detailed PRD | Versioned rule tables, mission graph, interactions, schema and release plan | All representative profiles can advance through a 90-day simulation |
| 5. First integrated build | Onboarding, one workout, one study timer, one lightweight habit, one earned shelter change and one branching mission | All flows work offline, can be corrected and survive interruption |
| 6. TestFlight | Reliable logging, condition and return, full first chapter, optional imports and food | Instrumented four-week comparison, accessibility and restore tests |
| 7. Public V1 | Complete Season One including downloadable chapters, App Store materials, support, ethical commerce, privacy controls and content calendar | Usability, rights, restore, payment, reliability and delivery gates pass |
| 8. Sustain | Future seasons, repeatable discoveries, cosmetics and considered expansions | Repeat value, sustainable art costs and paid retention |

**Next visual boards in order** — day-one rooftop, six-month rooftop from the same camera, human presets with wardrobe and transformations, infected and supernatural mood, iOS home and sheets, workout logger, focus experience, character attributes and timeline, mission eligibility and approaches. Use two matched lifestyles so workout and intellectual progress have equal creative weight. No such boards have been produced yet.

### Evidence plan

The strongest question is whether people perform the next planned activity after a miss. A richer diary can increase logging alone. Separate self-reported behavior from recorded events. Suggested measures are first real action, first understood world change, time per repeat set, active weeks, week-three/four plan completion, return within seven days of a miss, skips, perceived guilt, voluntary sharing, paid conversion, renewal, refunds and cost per chapter. Define denominators before testing. Count due commitments after legitimate pauses. Report people with zero qualifying opportunities separately.

Adapt the original 12-person concept test, 15-person two-week manual trial and approximately 60-person randomized four-week pilot from Appendix A to include study-only and mixed routines. Keep the logger identical across arms. Compare conventional recaps to narrative consequences. Track study and gym cohorts separately. Use real paid purchases only after authorized live release. Treat small-sample thresholds as directional signals. If people love only the history reveal, consider a companion or recap tool. If people play more without acting more, the personal development hypothesis has failed.

### Acceptance scenarios for future implementation

| ID | Required test |
|---|---|
| T01 | With valid access but no gym, wearable, health permission or extra purchases, complete each critical story branch through an attainable alternative. Repeat for a lifter, a reader, a meditation-focused user and a mixed plan. |
| T02 | Use one routine, multiple weekly schedules, overnight training, travel and a paused week. Check fair progression, no missed-day inflation and no story gates requiring unhealthy volume. |
| T03 | Save two identical sets, undo one, change units and import the same workout twice. Verify only valid sets remain and attendance is singular. |
| T04 | Lock, terminate, change timezone and resume a 25-minute session. Confirm no repeated award or lost elapsed work. |
| T05 | Switch between free and premium looks, then restore a purchase. Keep all history, region progress and equipped item ownership. |
| T06 | Replay, skip, interrupt and retry a mission. No second cost, duplicate loot, player death or permanent soft lock. |
| T07 | Compare planned rest, unobserved health data, an explicit absence and a long return. Recover at 2× only up to the old peak. |
| T08 | Turn food and morphing off. Verify no narrative exclusion, weight shaming, public food data or incentives to skip meals. |
| T09 | Simulate a missing asset, stale manifest, database migration, denied network, failed purchase and revoked subscription. Preserve the core journal and safe fallbacks. |
| T10 | Verify export, restore and deletion. Audit analytics, diagnostics, push and shared content for sensitive data. |
| T11 | Exercise VoiceOver, Reduce Motion, large text, silent playback, one-handed entry and bright outdoor readability. |
| T12 | Compare physical and study-only progression after 7, 30 and 90 days. Both users should see lasting environmental changes and be able to explain their cause. |
| T13 | Before public launch, complete the season from a clean install. Verify Wi-Fi preloading, pause on transition to cellular without permission, decline cellular and resume on Wi-Fi. Run Download All and verify all chapters offline with valid access. Interrupt and retry chapter downloads, test storage limits and offline replay, and verify logging, progress and single reward settlement survive missing media. |

### Open decisions before detailed implementation

- Validate public name and rights, audience, age range, launch regions, pricing and legal requirements for health and horror content.
- Select engine, minimum OS, art vendors, import formats, frame compatibility, regional deformation bounds and tested asset pipeline.
- Choose gates, XP curve, class effects, caps, condition definition, grace rules, ads policy, energy tuning, milestone cadence and ending.
- Determine day-one catalog and content volume, release calendar, post-expiry presentation, character ownership after subscriptions and content production budget.
- Decide key management implementation, deletion retention, observability and which permissions deliver actual user benefit.
- Validate dock and sheet interactions, onboarding length, preview order, paywall timing, typography, palette and non-gym usability.

<a id="history"></a>
## 11. Decision history and future scope

| Earlier discussion | Current handling |
|---|---|
| Fitness-only Setborne, “Your next set changes the story” | Superseded by life RPG. Keep the shutter as a possible vignette. |
| ALTER, “What you do becomes who you are” | Interim concept. Other names included Ascend, Eidon, Become, Awaken, Vyra, Anima, Aetra, Kinform and Evolve. Use AFTERLIGHT for this project. |
| Three tabs and a four-milestone lifting story | Replaced by full-screen rooftop, sheets and a 90-day narrative. Historical mirror and photos remain optional. |
| Paid franchise characters and pop-culture skins | Use original IP or documented licenses. |
| Daily calorie-driven body size and long-term punishment | Neutral optional food logs and recoverable condition. Preserve mastery. |
| Every mission charged energy | D41 limits energy costs to optional expeditions and side missions. |
| Character death or checkpoint resets | Explicitly rejected. Narrative consequences only. |
| Free roaming, unrestricted furniture placement, live controls | Scene-based encounters and selected anchor points. |
| Conversational AI and companion from day one | Prewritten event lines and earned companion. |
| Friend fights, guilds, public rankings and trading | No V1 multiplayer. Evaluate private accountability before public competition. |
| Comprehensive nutrition AI, Watch, app blocking, advanced character editor and Android | Later options, conditional on demand and cost. |

**Later social architecture.** First compare with a historical self. Then try consenting friend pairs using codes, separate weekly targets and a cooperative scene. A possible asynchronous duel caps completion at 100% so two of two ties four of four. Lock goals in advance, one credit per planned day. Style changes moves. Never score body size, raw food restriction or weight lifted. Prefer cosmetics, draws and private results. Add checks against forged settlement, report/block tools, moderation and clear deletion rules before open social features. Do not send HealthKit records to a game service.

**Change protocol.** Update decisions and affected examples together. For each future revision log date, owner, old choice, new choice, reason, test and migration impact. When promoting a proposed feature into the release, specify success criteria and operating cost. Record cuts explicitly so later agents do not reintroduce them from Appendix A.

| Version | Change |
|---|---|
| 1.0 | Consolidated discovery through final choices A, B then C later, C at 90 days, B fixed placements and D then C for the supernatural reveal. Visual concept work has not started. |
| 1.1 | 19 December 2026 · Nixon Paul chose progressive combination D with reclaimed-city B dominant over an unspecified visual balance. Preserve grounded early mystery across Home, missions, lighting and survivor effects. Check the first chapter still reads as reclaimed urban life without effects. No save migration. |
| 1.2 | 20 December 2026 · Nixon Paul selected A/D/D/D for origin, city, population and power ceiling and prioritized lightweight tracking over extended setup. D20–24 replace open directions. Check first-action time, chapter continuity and avatar swaps. No saves to migrate. |
| 1.3 | 20 December 2026 · Nixon Paul chose B to balance consequences with a manageable return. D25 settles the previously open cap and affected balances. Check XP, stats and S70–72 at maximum loss and recovery. No saves to migrate. |
| 1.4 | 20 December 2026 · Nixon Paul chose hybrid XP over a single reward source to balance consistency and effort. Test general XP and skill growth across study, training and routine-only plans. No saves to migrate. |
| 1.5 | 20 December 2026 · Nixon Paul chose five-level checkpoints to preserve milestones while allowing meaningful deterioration. Check level 4, 5, 28 and 30 against the XP cap, recovery and earned chapter access. No saves to migrate. |
| 1.6 | 20 December 2026 · Nixon Paul chose seven attributes with subskills for depth without crowding the overview. Verify S50–51 and S127 for training and study. No saves to migrate. |
| 1.7 | 20 December 2026 · Nixon Paul chose earned classes and manual switching over automatic reassignment for lasting rewards and flexibility. Test switching after absence and avatar changes, plus class-free story completion. No saves to migrate. |
| 1.8 | 20 December 2026 · Nixon Paul chose all seven launch classes for broad specialization. Check all seven in the picker, verify unlock paths and cost the animation and outfit fit passes. No saves to migrate. |
| 1.9 | 20 December 2026 · Nixon Paul chose hybrid class benefits to make specialization consequential while preserving equal progression. Test class-free completion, switching and duplicate rewards. No saves to migrate. |
| 1.10 | 20 December 2026 · Nixon Paul chose hybrid unlocks to make sustained effort culminate in a recognizable class milestone. Check schedule fairness, replay safety and all seven awakening events. No saves to migrate. |
| 1.11 | 20 December 2026 · Nixon Paul chose Essential over detailed or advanced customization to control clothing and animation costs. Validate shared poses and garment fit across both frames and starting builds before expanding presets. No saves to migrate. |
| 1.12 | 20 December 2026 · Nixon Paul chose six regions to keep exercise-specific growth legible and clothing work manageable. Check S51, movement mappings and combined garment deformation on both frames. No saves to migrate. |
| 1.13 | 20 December 2026 · Nixon Paul chose six milestones with smooth transitions for readable gradual growth. Check S51 comparisons, intermediate poses and clothing fit across both frames. No saves to migrate. |
| 1.14 | 20 December 2026 · Nixon Paul chose all four layers for visible progress beyond physical training. Compare study-only and training histories on S52 and S68, including with effects disabled. No saves to migrate. |
| 1.15 | 20 December 2026 · Nixon Paul chose hybrid housing for visible progress and player choice. Verify that study-only players can reach every housing tier without spending on optional furnishings. No saves to migrate. |
| 1.16 | 20 December 2026 · Nixon Paul chose Stage 4 to deliver a substantial first-season transformation while retaining later aspirations. Check four matched Home views and verify the finale grants the apartment on every path. No saves to migrate. |
| 1.17 | 20 December 2026 · Nixon Paul chose a cinematic hybrid to support station inspection without complicating navigation. Test S10 and S13–14 across all four housing stages with motion enabled and reduced. No saves to migrate. |
| 1.18 | 20 December 2026 · Nixon Paul chose progressive access to all twelve stations to keep the initial roof simple. Check S10–14 and S103 for direct logging, unlocks and rescue timing. No saves to migrate. |
| 1.19 | 20 December 2026 · Nixon Paul chose three resources to keep crafting simple. Verify S55–63 with zero energy and no optional purchases. Check that every main mission remains reachable. No saves to migrate. |
| 1.20 | 20 December 2026 · Nixon Paul chose activity-linked expeditions to reward follow-through without extra waiting. Test S61–63 with a manual habit, workout and focus timer, including duplicate completion. No saves to migrate. |
| 1.21 | 20 December 2026 · Nixon Paul chose smart assignment to preserve fast logging and control over energy. Verify S10 and S61–63 before and after completion, including dismissal and retries. No saves to migrate. |
| 1.22 | 20 December 2026 · Nixon Paul replaced ongoing free access and the proposed annual offer with a seven-day trial, monthly Premium and all-season Lifetime. Check trial expiry, renewal, restore and future-season access. No existing subscribers to migrate. |
| 1.23 | 20 December 2026 · Nixon Paul revised D44 from Lifetime to annual access and chose D45 for low-friction setup. Verify no day-eight charge, explicit purchase, mid-term season release and entitlement expiry on S76–78 and S132. No live purchases to migrate. |
| 1.24 | 20 December 2026 · Nixon Paul limited the proposed indefinite freeze to 30 days so prolonged absence carries ordinary consequences. Verify S132 at expiry, day 30, day 31 and renewal. No saves to migrate. |
| 1.25 | 20 December 2026 · Nixon Paul combined accelerated progression with previews to build interest before conversion. Check first-week comprehension, conversion and week-two engagement after normal pacing resumes. No saves to migrate. |
| 1.26 | 20 December 2026 · Nixon Paul chose faster introductory milestones to sustain interest without an XP drop after purchase. Check early conversion, low-frequency plans and unfinished chapter resumption. No saves to migrate. |
| 1.27 | 20 December 2026 · Nixon Paul selected India option C over earlier illustrative prices. Verify S76–78 totals and savings. International tests remain separate. No live products to migrate. |
| 1.28 | 20 December 2026 · Nixon Paul selected optional cosmetic sales and US$4.99/$29.99 over the higher US proposal. Preserve gameplay parity. Verify S73–78 pricing and cosmetic restoration after expiry. No live products to migrate. |
| 1.29 | 20 December 2026 · Nixon Paul chose full Season One readiness with progressive downloads over a month-one launch to reduce initial download size and prevent content gaps. Replaces D17’s staged release option. Test all packs and offline fallbacks before release. No saves to migrate. |
| 1.30 | 20 December 2026 · Nixon Paul chose smart downloads to limit interruptions and respect data usage. Test network transitions, declined cellular access and full-season offline availability. No saves to migrate. |
| 1.31 | 20 December 2026 · Nixon Paul selected optional backup with Apple and Google for low-friction onboarding and migration. Test both providers, guest continuity, restore conflicts and deletion. No existing accounts to migrate. |
| 1.32 | 20 December 2026 · Nixon Paul chose selective encrypted backup for recovery and privacy. Verify category exclusions, migration without source logs and no duplicate rewards on restoration. No existing backups to migrate. |
| 1.33 | 20 December 2026 · Nixon Paul selected service-managed keys to simplify device replacement. Verify both providers, wrong-account handling, missing backups and preservation of local data. No existing backups to migrate. |
| 1.34 | 20 December 2026 · Nixon Paul chose adaptive navigation to preserve rooftop immersion and fast logging. Test S10–13, workout and focus controls, scene exits and return paths. No saves to migrate. |
| 1.35 | 20 December 2026 · Nixon Paul selected adaptive Home with balanced default for easy logging and a visible rooftop. Check S10 at phone size and verify session controls take priority. No saves to migrate. |

---

# Afterlight • iOS V1 • Design study 02

AFTERLIGHT.md remains the product authority. This study proposes a visual system. Screen numbers follow the PDF. The examples show independent moments across the player journey. Prices, gates, rewards and elapsed times are illustrative.

## The rooftop is the progress screen

Keep the water tank, distant beacon, parapet and central table as landmarks. Use one elevated, wide camera. Keep the seated survivor near the middle and reserve the bottom quarter for controls. Compare on the same lens and in similar lighting. Lock the exact geometry in the 3D blockout because the two painted studies vary slightly.

Day one should feel inhabited. A temporary battery powers a desk lamp. Leave an empty garden bed, patched canopy, battered training equipment, cooking station and handheld radio. After a first study session, a single light on the radio stays on. After a training milestone, show repaired equipment. At six months, use new glass walls, power, plants and orderly shelves to show the value of consistency. Let each player choose which upgrade comes first.

Use a scene for a meaningful outcome and a quiet sheet for repeat work. During a set, the next weight and reps take priority. On return from a long absence, show one achievable action and keep earned possessions visible.

## Characters

Read the cast sheet left to right as Kai at baseline, Kai after sustained training, Kai on a study path, Zuri, Amara and Jin. The two later Kai looks are alternatives. Keep an ordinary starting build and relaxed posture. Progress through posture, garment fit, tools and environmental details. Strength changes should take weeks and be optional. Show equally valuable changes for reading, meditation and study. Never infer someone's physical appearance from calories or treat a body type as a penalty.

For production, test an intermediate training stage between the baseline and advanced endpoints. Keep the same face, lighting, stance and clothing for comparisons. Test sleeves and shoulder seams at every supported shape. Switching survivors keeps history. The dog enters only through its earned encounter.

## Type and surfaces

| Role | Spec at 390 × 844 points |
|---|---|
| Story and character | Lora Regular, 25–36 pt |
| Utility heading | DM Sans Bold, 33 pt |
| Rows and primary actions | DM Sans Regular or Bold, 17 pt |
| Timer | DM Sans, 78 pt, enable tabular figures in production |
| Atlas references | DM Mono Regular, 14 pt |
| Foundation | #101416 canvas, #20282A raised, #344041 rule |
| Text | #F5F0E6 primary, #ACB8B9 secondary |
| Action | #F3B362 with dark ink. Reserve coral for destructive actions. |
| Geometry | 24–26 pt gutters, 54 pt primary action, 26 pt sheet corners |

Keep one dominant action. Preserve a text alternative to every station. Support Dynamic Type by stacking values and expanding sheets before clipping. Use a still frame for Reduce Motion. Read changes aloud once. Test on the brightest roof and the darkest metro frame. The mockups use custom icon sketches. Validate final native icons, safe areas, accessibility sizes and touch targets on hardware.

## Walkthroughs for design review

- New reader — S01–09, S10, S40–45. Can a person skip gym goals and hear the first broadcast?
- Returning lifter — S12, S22–36, S49–51. Check one-handed set entry, a partial session, and an edit without a second award.
- Mission — S55–60, S13–15. Confirm a locked physical route offers a viable intellectual route and that the outcome changes the shelter.
- Comeback — S70–72, S10. Confirm the first small step is clear without reading a penalty ledger.
- Purchase — S73–78, S85–90. Ask what a purchase restore recovers and where journal data lives.

## Scope and files

The PDF has a linked index. Each screen PNG is a static 2× export. The scenes sheet reads left to right as metro, substation and rain mast. The paintings guide framing and lighting. They still require modeling, rigging and animation. OS permission sheets, system purchase dialogs, keyboards, Lock Screen variants, every possible input error and alternate device sizes are outside this study. Verify those in a native prototype.

## Screen inventory

| ID | Flow | Screen | Main action |
|---|---|---|---|
| S01 | First light | Afterlight | Begin |
| S02 | First light | Your priorities | Choose a survivor |
| S03 | First light | Meet Kai | Customize |
| S04 | Identity | Meet Zuri | Use Zuri |
| S05 | Identity | Appearance | Save appearance |
| S06 | Identity | Kai | Choose goals |
| S07 | Commitments | First week | Set schedule |
| S08 | Commitments | Study plan | Save plan |
| S09 | Commitments | The radio | Enter rooftop |
| S10 | Home | Today | Start focus   ·   25 min |
| S11 | Home | Today | Log activity |
| S12 | Home | Activities | Create routine |
| S13 | Shelter | The rooftop | Inspect stations |
| S14 | Shelter | Study corner | Install workbench |
| S15 | Shelter | Six months in | View your journey |
| S16 | Habits | New habit | Create habit |
| S17 | Habits | Reading | Save 10 pages |
| S18 | Habits | Bookmark saved | Back to today |
| S19 | Plan changes | Reading plan | Save changes |
| S20 | Plan changes | Move a session | Move to tomorrow |
| S21 | Plan changes | Time off | Pause plan |
| S22 | Workout setup | Training | Start upper body |
| S23 | Workout setup | Edit upper body | Add exercise |
| S24 | Workout setup | Exercises | Add selected |
| S25 | Exercise tools | Custom exercise | Save exercise |
| S26 | Exercise tools | Pair exercises | Create superset |
| S27 | Exercise tools | Shoulder press | Start first set |
| S28 | Live workout | Shoulder press | Complete set |
| S29 | Live workout | Rest | Start next set |
| S30 | Live workout | Adjust set | Save changes |
| S31 | Workout finish | Finish early? | Save partial workout |
| S32 | Workout finish | Upper body | View progress |
| S33 | Workout finish | Press history | See contributing sets |
| S34 | Import | Bring your history | Review file |
| S35 | Import | Match exercises | Review overlaps |
| S36 | Import | Same session? | Link and import |
| S37 | Focus | Focus session | Start 25 minutes |
| S38 | Focus | Deep work | Pause |
| S39 | Focus | Paused | Resume focus |
| S40 | Focus payoff | Signal found | Take a break |
| S41 | Focus payoff | Short break | Start next block |
| S42 | Focus payoff | Focus history | New project |
| S43 | Food | Food today | Add a meal |
| S44 | Food | Add a meal | Use paneer bowl |
| S45 | Food | Paneer bowl | Save dinner |
| S46 | Nutrition controls | Edit recipe | Save recipe |
| S47 | Nutrition controls | Dinner saved | Done |
| S48 | Nutrition controls | Food preferences | Save preferences |
| S49 | Character | Kai | View attributes |
| S50 | Character | Attributes | See what changed |
| S51 | Character | Shoulders | Compare stages |
| S52 | Identity changes | Study path | Equip field coat |
| S53 | Identity changes | Amara | Switch to Amara |
| S54 | Identity changes | Jin | Save look |
| S55 | Missions | The Signal | Inspect substation |
| S56 | Missions | The Blackout | Choose approach |
| S57 | Missions | Your approach | Override terminal |
| S58 | Encounter | Force entry | Use override |
| S59 | Encounter | Movement below | Take the lift |
| S60 | Encounter | Power restored | Return home |
| S61 | Expeditions | Flooded metro | Send expedition |
| S62 | Expeditions | Supply cache | View supplies |
| S63 | Expeditions | Inventory | Place lamp |
| S64 | Companion | Scratching | Open the door |
| S65 | Companion | Out of the rain | Offer shelter |
| S66 | Companion | Meet Scout | Bring Scout home |
| S67 | Journey | This week | Watch week replay |
| S68 | Journey | Your rooftop | Compare with day one |
| S69 | Journey | Share preview | Open share sheet |
| S70 | Returning | Welcome back | Pick one small goal |
| S71 | Returning | Ease back in | Start reading |
| S72 | Returning | Five pages | Review the week |
| S73 | Store | Outfit shop | Preview storm coat |
| S74 | Store | Storm coat | Buy for ₹299 |
| S75 | Store | Purchase pending | Return to wardrobe |
| S76 | Membership | More stories | Review annual plan |
| S77 | Membership | Annual plan | Confirm with Apple |
| S78 | Membership | Membership | Manage subscription |
| S79 | Settings | Settings | Done |
| S80 | Settings | Apple Health | Review permissions |
| S81 | Settings | No records yet | Log manually |
| S82 | Preferences | Reminders | Save reminders |
| S83 | Preferences | Accessibility | Save choices |
| S84 | Preferences | Help | Contact support |
| S85 | Data controls | Privacy and data | Create backup |
| S86 | Data controls | Restore backup | Review changes |
| S87 | Data controls | Erase local data? | Keep my data |
| S88 | Recovery states | Workout found | Resume workout |
| S89 | Recovery states | Scene unavailable | Read scene summary |
| S90 | Recovery states | Backup unreadable | Keep current journal |

## Atlas content • sample states

These are source rows. Special scene layouts use additional labels in the PDF.

### First light • PDF page 2

Start locally. Every path reaches the same story.

- **S01 Afterlight** The tower glows for sixty seconds each night. Tonight the radio answers. · Begin / Restore a journey
- **S02 Your priorities** Choose what you want to make time for. You can change this any day. · ✓ Learn a skill / ✓ Build strength / ✓ Read more / Move regularly / Rest and reflect / Choose a survivor
- **S03 Meet Kai** An ordinary start. Choose a different look whenever you like. · Name — Kai / Look — 1 of 4 / Customize / Use this look

### Identity • PDF page 3

Changing appearance preserves every skill, item and mission.

- **S04 Meet Zuri** Try a different starting look. · Preset — Zuri / Other looks — Amara / Jin / Use Zuri / Back to Kai
- **S05 Appearance**  · Frame — 01 / Face — 03 / Skin tone — 05 / Hair — Wavy / Outfit — Field tee / Save appearance
- **S06 Kai** Preview the first stage of your study path. Your starting outfit stays the same. · Study path — Preview / Choose goals / Skip preview

### Commitments • PDF page 4

Only selected goals appear. Reminders and health access stay optional.

- **S07 First week** Choose a starting routine or create your own. · ✓ Study — 25 min / ✓ Read — 10 pages / ✓ Upper body — 2 days / Morning walk — 20 min / Custom habit — + / Set schedule
- **S08 Study plan** Pick days that fit your week. · Duration — 25 min / Repeat — Mon to Fri / Time — 9 PM / Reminder — Off / Break — 5 min / Project — Swift / Save plan
- **S09 The radio** A focus session could recover the first few words of a broadcast. This preview earns no points. · Enter rooftop / Review goals

### Home • PDF page 5

Pull up for the plan. The first action follows the next commitment.

- **S10 Today** Study is next. The radio is waiting. · Start focus   ·   25 min
- **S11 Today** Two of four commitments complete. · ✓ Read — 10 pages / ✓ Walk — 20 min / Study — 25 min / Upper body — Start / Log activity
- **S12 Activities** Start something now or pick a saved routine. · Start workout / Focus timer / Log a meal / Check in / Evening reading — 10 pages / Upper body — 5 exercises / Create routine

### Shelter • PDF page 6

Tap a station to inspect it. Only earned upgrades can be placed.

- **S13 The rooftop** First light reaches the water tank. · Inspect stations
- **S14 Study corner** The old crate makes room for a workbench. · Scrap — 48 available / Workbench — 30 scrap / Finish — Walnut / Install workbench / Keep the crate
- **S15 Six months in** A restored library, working solar array and a place to train. · View your journey

### Habits • PDF page 7

Check off a routine, count a quantity or track time.

- **S16 New habit** What would you like to repeat? · Name — Read / Type — Counter / Target — 10 pages / Repeat — Every day / Skill — Intelligence / Reminder — Off / Create habit
- **S17 Reading** Evening reading · 7 / 10 pages / − 1 page — + 1 page / Add pages — 3 / Time — 9:10 PM / Edition — Paperback / Save 10 pages / Skip today
- **S18 Bookmark saved** The field notebook gains a page. Your reading goal is complete. · ✓ Read — 10 pages / Intelligence — +3 XP / Back to today / Undo check-in

### Plan changes • PDF page 8

A skipped day carries no overdue tasks. A pause protects future dates.

- **S19 Reading plan** Updates apply to upcoming days. · Type — Counter / Goal — 10 pages / Repeat — Daily / Reminder — 8 PM / History — 12 entries / Pause habit / Archive habit / Save changes
- **S20 Move a session** Upper body is scheduled for tonight. · Later today — 10 PM / Tomorrow — 6 PM / Pick a date / Skip this session / Move to tomorrow / Keep tonight
- **S21 Time off** Your story and earned gear stay here. Pick a return date or resume early. · From — 19 Dec / Until — 26 Dec / Pause reminders — On / Keep reading — Off / Pause plan / Cancel

### Workout setup • PDF page 9

Keep previous loads, equipment and notes beside the exercise.

- **S22 Training** Last session · Monday · Upper body — 5 moves / Lower body — 4 moves / Start empty workout / Exercises — Browse / Training history / Import workouts / Start upper body / Edit routine
- **S23 Edit upper body** Drag exercises into your preferred order. · Shoulder press — 3 sets / Bench press — 3 sets / Row — 3 sets / Curls — 2 sets / Triceps extension — 2 sets / Create superset / Add exercise / Save routine
- **S24 Exercises** Search by movement or equipment. · Search — Press / Filter — Dumbbell / ✓ Shoulder press / Bench press / Incline press / Create custom exercise / Add selected / Cancel

### Exercise tools • PDF page 10

Custom movements earn regional credit after mapping. Changes persist.

- **S25 Custom exercise** Give a movement a name you recognize. · Name — Arnold press / Equipment — Dumbbells / Measure — kg and reps / Primary — Shoulders / Secondary — Arms / Save exercise
- **S26 Pair exercises** Alternate movements. Rest after each pair. · ✓ Curls — 2 sets / ✓ Triceps extension — 2 sets / Row — 3 sets / Between rounds — 60 sec / Create superset
- **S27 Shoulder press** Keep elbows slightly forward. This note follows the exercise. · Last set — 20 kg × 10 / Equipment — Dumbbells / Rest — 90 sec / Swap exercise / Edit note / History / Start first set

### Live workout • PDF page 11

Confirmation saves locally before feedback. Repeat entry never waits for a scene.

- **S28 Shoulder press** Per dumbbell  ·  18:24 elapsed · 22.5 kg × 8 / ✓ 1      20 kg — 10 reps / ✓ 2      20 kg — 10 reps / 3      22.5 kg — 8 reps / Set type — Normal / Add set — + / Complete set / Finish workout
- **S29 Rest** Shoulder press saved. Next up, bench press. · 01:12 / Adjust — −15s    +15s / Next load — 18 kg / Target — 10 reps / Shoulders — +2 points / Start next set / Undo last set
- **S30 Adjust set** Set 3 · Shoulder press · Weight per side — 22.5 kg / Repetitions — 8 / ✓ Normal / Warm-up / Drop set / Remove set / Save changes / Cancel

### Workout finish • PDF page 12

Partial sessions keep every completed set. Correct a record without duplicate XP.

- **S31 Finish early?** Two exercises remain. Keep the work you completed. · Elapsed — 24 min / Completed — 9 sets / Count as planned — Yes / Session note — Optional / Save partial workout / Resume workout
- **S32 Upper body** The gate moves a little further. · Shoulders — +6 points / Arms — +3 points / Personal best — 22.5 kg × 8 / View progress / Done
- **S33 Press history** Dumbbell shoulder press · best working set · 22.5 kg / Today — 8 reps / Mon 14 Dec — 20 kg × 10 / Thu 10 Dec — 18 kg × 10 / Mon 7 Dec — 18 kg × 8 / Edit session / See contributing sets

### Import • PDF page 13

Manual tracking stays available. No movement is inferred from a summary.

- **S34 Bring your history** Choose a source. You can train without connecting anything. · Apple Health — Optional / Hevy workout file — Browse / Units — kg / Include past sessions — 90 days / Review file / Continue manually
- **S35 Match exercises** Two records need your input. · DB press — Shoulder press / Lat PD — Choose / Unknown — Attendance only / Units — kg / Review overlaps / Cancel import
- **S36 Same session?** A watch summary overlaps a detailed entry. Linking them counts attendance once. · Watch — 18:01–18:46 / Manual — 18:03–18:45 / ✓ Keep manual sets / Keep separate / Skip this summary / Link and import / Cancel

### Focus • PDF page 14

Keep the countdown readable. The radio scene resumes when the phone wakes.

- **S37 Focus session** Choose a project and a length. · Project — Swift / Session — 25 min / Presets — 15   45   60   90 / Custom time / Auto break — 5 min / Ambient rain — On / Start 25 minutes / Use stopwatch
- **S38 Deep work** Swift   /   25 min · 18:42 / Pause / End session
- **S39 Paused** Your desk is just as you left it. · 18:42 / Worked — 6 min 18 sec / Project — Swift / Ambient rain — Off / Resume focus / Save partial session

### Focus payoff • PDF page 15

Story playback is optional. Finishing awards the session once.

- **S40 Signal found** “If you can hear this, look north.” · ✓ Swift — 25 min / Intelligence — +12 XP / Focus — +8 XP / Take a break / Read transcript
- **S41 Short break** Your next block is ready when you are. · 05:00 / Next — Swift / Duration — 25 min / Ambient sound — Rain / Start next block / Finish for today
- **S42 Focus history** Swift · This week · 1 h 40 min / Today — 25 min / Thursday — 25 min / Wednesday — 25 min / Tuesday — 25 min / Edit a session / New project

### Food • PDF page 16

Sample nutrition values are editable. No calorie deficit earns game rewards.

- **S43 Food today** Partial log · Saturday · 1,340 kcal / Protein — 64 g / Carbs — 163 g / Fat — 48 g / Breakfast — 480 kcal / Lunch — 860 kcal / Add a meal / Edit targets
- **S44 Add a meal** Dinner · Personal recipes · Quick entry / Paneer bowl — 540 kcal / Dal and roti — 460 kcal / Copy yesterday / Create a recipe / Source — Manual / Use paneer bowl
- **S45 Paneer bowl** Saved recipe · Dinner · Portions — 1 / Energy — 540 kcal / Protein — 30 g / Carbs — 60 g / Fat — 20 g / Save to favorites — On / Save dinner / Edit recipe

### Nutrition controls • PDF page 17

Keep recipe edits separate from previous meals.

- **S46 Edit recipe** Values per saved portion. · Recipe — Paneer bowl / Portions — 2 / Paneer — 200 g / Rice — 300 g / Add ingredient — + / Update past logs — Off / Save recipe
- **S47 Dinner saved** Today’s entries remain private. · 1,880 kcal / Breakfast — 480 kcal / Lunch — 860 kcal / Dinner — 540 kcal / Mark day complete / Edit dinner / Done / Undo dinner
- **S48 Food preferences** Use only the fields you want to see. · Show nutrition — On / Energy target — Off / Protein range — Optional / Import meals — Off / Remove food history / Save preferences

### Character • PDF page 18

Keep all seven attributes legible. A wardrobe change preserves mastery.

- **S49 Kai** Level 12   /   45 energy · Attributes — 7 / Appearance / Wardrobe / Transformation / View attributes
- **S50 Attributes** Mastery · Earned through real activities · Strength — 18 / Endurance — 16 / Intelligence — 22 / Focus — 21 / Wisdom — 16 / Vitality — 14 / Discipline — 18 / See what changed
- **S51 Shoulders** Three sessions this week. · Day 1 — Today / Shoulder press — 6 points / Bench press — 2 points / Fixed physique — Off / Compare stages / View sets

### Identity changes • PDF page 19

Preview a different path or survivor without losing your home.

- **S52 Study path** New equipment reflects work at the desk. · Field coat — Earned / Notebook — Equipped / Radio — Restored / Equip field coat / Preview another
- **S53 Amara** Your history, skills and shelter stay with you. · Level — 12 / Compatible outfit — Canvas / Previous look — Saved / Switch to Amara / Cancel
- **S54 Jin** Preview a rainproof expedition kit. · Rain shell — Owned / Glasses — Equipped / Backpack — Field bag / Save look / Open store

### Missions • PDF page 20

Story access depends on prior milestones and at least one available route.

- **S55 The Signal** Chapter 2   /   Dead Frequency · ✓ First Light — Complete / The Blackout — Available / Below — Locked / Expeditions — 45 energy / Inspect substation
- **S56 The Blackout** Bring the substation back online. Something is moving inside. · Level — 12 / 10 / Discipline — 18 / 15 / ✓ Previous mission / Choose approach / Reduce horror
- **S57 Your approach** Choose a route. Current skill comes first. · Force entry — STR 18 / 25 / ✓ Override — INT 22 / 20 / Focus — 21 / 15 / Stealth — FOC 21 / 20 / Wisdom — 16 / 15 / General route — View / Override terminal / Inspect force entry

### Encounter • PDF page 21

A locked choice explains the gap. Never require a gym session to continue.

- **S58 Force entry** Seven more Strength levels would open this route. · Strength — 18 / 25 / Endurance — 16 / 15 / Other routes — 2 available / Use override / Back to map
- **S59 Movement below** A Hollow blocks the stairs. The service lift still has power. · Take the lift / Skip scene
- **S60 Power restored** The switchboard lights up. A second voice comes through. · ✓ Blueprint — Electronics / Scrap — +12 / Next — Below / Return home / Replay scene

### Expeditions • PDF page 22

Energy belongs to optional trips. Confirm the cost before departure.

- **S61 Flooded metro** A supply cache lies beyond the platform. · Energy — 45 available / Trip cost — 20 / After trip — 25 / Send expedition / Stay home
- **S62 Supply cache** The old cabinet held enough parts for a new light. · Scrap — +8 / Energy left — 25 / Lamp plan — Found / View supplies
- **S63 Inventory** Choose a blueprint to inspect compatible positions. · Scrap — 56 / Lamp — 12 scrap / Workbench — 30 scrap / Solar array — 70 scrap / Place lamp / Back to shelter

### Companion • PDF page 23

The dog appears only after discovery. The rescue works on any path.

- **S64 Scratching** Something is sheltering behind the roof door. · Level — 6 / 5 / Commitments — 20 / 20 / Discipline — 7 / 5 / ✓ Shelter ready / Open the door
- **S65 Out of the rain** A stray has been waiting by the radio. · Offer shelter / Watch quietly
- **S66 Meet Scout** A new companion has a place by the lantern. · Name — Scout / Collar — Amber / Bring Scout home / Change name

### Journey • PDF page 24

Compare the same roof over time. Hide personal data from shared scenes.

- **S67 This week** Four of five planned commitments completed. · 4 of 5 / Reading — 2 of 2 / Workout — 1 of 2 / Study — 1 of 1 / Milestones — 3 / Activity log / Watch week replay / Review next week
- **S68 Your rooftop** Six months of changes. · Compare with day one / Share this scene
- **S69 Share preview** Only your rooftop and character appear in the exported scene. · Name — Hidden / Dates — Hidden / Workout data — Hidden / Meals — Hidden / Sound — Off / Length — 15 sec / Open share sheet / Cancel

### Returning • PDF page 25

A missed plan affects temporary condition. Mastery and companions remain.

- **S70 Welcome back** “I’ve kept the lights on.” · Time away — 23 days / Mastery — Retained / Pick one small goal / Pause plan
- **S71 Ease back in** Your next steps restore condition twice as fast until your previous peak. · Strength mastery — 80 / Condition — 90% / ✓ Read — 5 pages / Study — 10 min / Short workout — Optional / Start reading / Reschedule
- **S72 Five pages** One bookmark closer. Your regular plan resumes when you choose. · ✓ First step — Done / Recovery — 2× active / Review the week / Done

### Store • PDF page 26

Prices are examples. Appearance never changes available abilities.

- **S73 Outfit shop** Preview each item on your current character. · Rain shell — Owned / Storm coat — ₹299 / Field tee — Free / Restore purchases / Preview storm coat
- **S74 Storm coat** A lined field coat for night missions. · Compatible — Jin / Purchase — One time / Price — ₹299 / Buy for ₹299 / Cancel
- **S75 Purchase pending** Your purchase is awaiting confirmation. You can continue with your current look. · Storm coat — Pending / Existing gear — Available / Restore purchases / Return to wardrobe / Get help

### Membership • PDF page 27

The free path stays visible. Confirm pricing and premium scope before release.

- **S76 More stories** Optional side chapters, room finishes and extended replays. · ✓ Annual — ₹1,799 / year / Monthly — ₹249 / month / Review annual plan / Continue free
- **S77 Annual plan** Renews at ₹1,799 each year until canceled. Manage in your App Store account. · Due today — ₹1,799 / Renews — 19 Dec 2027 / Privacy / Terms / Restore purchases / Confirm with Apple / Cancel
- **S78 Membership** Access continues through the paid period after cancellation. · Annual — Active / Next renewal — 19 Dec 2027 / Restore purchases / Purchase history / Get support / Manage subscription / Close

### Settings • PDF page 28

Health and notifications are optional. Keep manual routes visible.

- **S79 Settings** Kai · Saved on this device · Health connections / Reminders / Accessibility / Units — kg / Privacy and data / Membership / Help and feedback / Done
- **S80 Apple Health** Choose what to request. Manual entries work with no connection. · Workouts — On / Steps — Off / Sleep — Off / Meals — Off / Protein — Off / Review permissions / Use manual entries
- **S81 No records yet** No workouts were available. Enter one now or check access later. · Last checked — 9:41 AM / Source — Apple Health / Review access / Log manually / Try again

### Preferences • PDF page 29

Respect attention during training, study and recovery.

- **S82 Reminders** Choose the times you want to hear from the app. · Study — 8:55 PM / Training — Off / Mission alerts — Off / Quiet hours — 11 PM – 8 AM / Rest timer — On / Save reminders
- **S83 Accessibility** Story clues are available in text. · Reduce motion — On / Captions — On / Horror scenes — Summary / Haptics — On / Ambient sound — Off / Quiet workouts — On / Body changes — Off / Save choices
- **S84 Help** Find a guide or contact support. · Restore a journey / Fix duplicate entries / Report a purchase issue / Timing and pauses / Privacy policy / Send feedback / Contact support

### Data controls • PDF page 30

A store restore covers purchases. Restoring a character needs a separate backup.

- **S85 Privacy and data** Deleting the app may erase this journal. Keep a protected copy before switching devices. · Export records / Restore a backup / Clear food history / Analytics — Off / Delete local data / Create backup
- **S86 Restore backup** Review this copy before replacing the current journal. · Created — 18 Dec / Character — Kai / Activities — 84 / Overlapping records — 3 / Save current copy — On / Review changes / Cancel
- **S87 Erase local data?** This removes the journal, character and unlocked story on this device. Purchases can be restored separately. · Backup — 18 Dec / Subscription — Unchanged / Export first / Keep my data / Erase local data

### Recovery states • PDF page 31

Save locally, give a precise error and keep the next action available.

- **S88 Workout found** Your last session was interrupted. All six confirmed sets are on this device. · Upper body — 6 sets / Last saved — 6:42 PM / Remaining — 3 exercises / Resume workout / Save partial workout
- **S89 Scene unavailable** Power is restored. The cinematic can download later. Your rewards are saved. · ✓ Blueprint — Electronics / ✓ Scrap — 12 / Network — Offline / Read scene summary / Retry download
- **S90 Backup unreadable** This file could not be opened. Your existing character and journal have not changed. · Choose another file / Backup help / Contact support / Keep current journal

---

<a id="archive"></a>
## Appendix A. Original research and superseded planning record

**ARCHIVE ONLY.** The following is the full text of the earlier Setborne research file as retrieved from the saved copy. Heading depth has been adjusted. Its evidence, source URLs, alternatives and test designs remain useful. Earlier instructions, gym-only assumptions, formulas, prices, sequencing and technical choices do not override sections 1–11. It is included here so an agent needs only this document.

---

### Setborne

**Your next set changes the story.**

Product research and proposed direction · 19 December 2026 · iPhone first · No implementation

**Decision to make now.** Test a training journal in which a human character develops your training style and can do something new because you showed up. Start with adults who know a gym routine, enjoy games and keep losing momentum. Build around the second workout after a bad week. That is where a discipline product proves its value.

**What I would fund first.** One original rigged character, two visually distinct training histories, one fast workout flow, and a moment where the character overcomes an obstacle that stopped them earlier. Prototype the experience with static screens, short artist-made sequences and a manually prepared recap before financing a full game. Setborne is a working name. Brand, domain and trademark clearance remain open.

**What could kill the idea.** Users might love the reveal and then go straight back to their usual logger. Every new outfit may need more work than expected across all body shapes. A beautiful finite story might sell once without sustaining a subscription. The validation plan in section 8 is designed to separate those outcomes.

**Reading guide.** Sections 1–3 cover competitors, public feedback and the limits of the evidence. Sections 4–6 describe the proposed product and progression. Section 7 lays out the iOS architecture. Section 8 covers economics and what to test before committing.

#### 1. What Levla actually does

The product has two clocks. The checklist pays immediately. The adventure takes time and gives you a reason to return. A tester in the [founder's public playtest post](https://www.reddit.com/r/SideProject/comments/1rp1lgf/i_built_runescape_for_selfcare_levla/) finished a postponed task to fund an adventure before bed. That example explains why the second clock matters. The desired outcome occupied a specific place in that person's evening.

##### How far the reconstruction goes

I used Firecrawl to read Levla's site, its interactive tracker descriptions, a player guide, patch notes and the Indian storefront. I cross-checked store reviews, public Reddit posts, developer disclosures and interviews. These are public observations. I did not run a signed-in iPhone session, access private Discord conversations, inspect source code or verify internal analytics. Exact prompts, paywall variants, tutorial order and back-end implementation may vary. Where pages conflict, I give newer release notes more weight than older help copy.

##### User journeys

| Moment | Observable path | Design consequence |
|---|---|---|
| First session | The founder describes a newer onboarding that lets users set up habits and to-dos, experience combat and see rewards before a skippable offer. A September player guide describes an earlier, longer tutorial around Port Kelda. | Put an actual result in onboarding. A feature tour cannot show how a reward feels. |
| Recurring habit | Create a habit, choose goal, units, schedule and linked skill. The published example connects ten pages each day to Intelligence. Select a checkbox, counter or timer as appropriate. | The user can predict what an action will change. |
| One-off task | Enter a title, list and optional deadline, reminder, priority and subtasks. Effort can be chosen at completion. Finish the task to earn a payout. | Asking effort every time gives flexibility but adds friction during a workout. |
| Completion | The reward screen can show a streak, skill XP, coins, stamina and occasional Rare Essence. One illustrated result shows 188 Intelligence XP, 63 coins, 10 stamina and 12 essence. This is a screenshot example, not a universal formula. | Give one prominent result. Put the breakdown behind a tap. |
| Idle play | From the hero, choose an adventure and commit stamina. A player guide describes 1–12 hour idle adventures or focused sessions in 15-minute increments up to two hours. Return for resources and skill progress. A later patch lets players pause the queue after the current activity. | Anticipation can work with the phone locked. A gym app should be comfortable closed. |
| Longer progression | Spend resources on crafting or combat, equip visible gear, unlock regions, grow skills, trade and build a homestead. Levla describes 18 skills and ten visible equipment slots. | Clothing has emotional value because another person can see the result of your effort. |
| Friends | Add a friend by username, choose commitments in an Oath, then maintain a shared streak. A miss can reset the Oath. Friends can also share lists and assign tasks or rewards. Patch 24 adds multiple Oaths per friend, superseding older single-Oath copy. | An opt-in shared promise has different stakes from imposing loss on every user. |
| Guilds | Find groups through friends or interests, join, contribute to group activities and facilities, share and organize. Guilds create moderation and economy work. | Test whether two people return together before building group infrastructure. |
| Hard day | Time Off can freeze streaks. Low Energy lets a user choose which habits remain due. Groups can be snoozed or skipped. Extra completions after a weekly goal pay half XP. | The product anticipates weeks in which the original plan becomes unrealistic. |
| Reflection | Answer a prompt privately. The text lives in an encrypted local database by default. Optional sync and completion metadata follow different paths. | Even an event saying that a private entry was completed can contain sensitive context. |

Sources for these paths include [Levla's annotated screens and pricing](https://levla.app/about), [habit tracker](https://levla.app/habit-tracker), [to-do flow](https://levla.app/to-do-list), [player guide dated 18 September](https://levla.app/wiki/guides/a-beginners-guide-to-levla-3), [friends](https://levla.app/habit-tracker-with-friends), [guild update](https://levla.app/blog/patch-23-guilds-the-world-map), [Patch 24](https://levla.app/blog/patch-24-core-christmas) and the [December founder interview summary](https://gtmsauce.com/episodes/2026-12-06-how-i-built-it-20k-month-mobile-app).

##### Architecture by confidence

**Disclosed by a cofounder during playtesting.** React Native and Expo on the client, Laravel behind an API, Spine2D for animation. One cousin handled art, the other product, design, writing and development. This is stronger evidence than guessing from screenshots. It still describes a point in time.

**Disclosed in the [privacy policy](https://levla.app/privacy).** RevenueCat handles purchase access, Stripe handles web payments, Postmark handles email, PostHog supports product analytics and experiments, Sentry covers errors and AppsFlyer supports attribution where enabled. Optional reflection sync uses server-side encryption. Even with sync off, completion records can contain IDs, word counts and mood data. The policy says the app does not access Apple Health, Health Connect or activity sensors. An older playtest comment about walking should not be treated as the current integration. Logged calories can be a custom counter. That is different from a food database.

**Reasonable reconstruction.** An offline-capable checklist reconciles completions with a service that grants rewards. Adventure start, cost, duration and outcome need persistent records. Timed outcomes can be settled at the next request or by workers. Inventory, player trades and guild benefits need consistent transactions. The team publicly discusses tracking in-world actions and correcting duplicated resources. There is no reliable basis here for naming their database, queue, hosting arrangement, sync algorithm, random-number logic or API routes.

##### Public sentiment and its limits

The US iOS page showed 4.9/5 from 211 ratings. US Google Play showed 4.8/5 and roughly 1.7k reviews. The [India iOS page](https://apps.apple.com/in/app/levla-habit-tracker-rpg/id6756308631) had just three ratings in the retrieved snapshot. Store figures move and visible reviews are selected. I treated duplicated text on store pages as one comment. This is a qualitative read, not a sentiment percentage or evidence of Indian demand.

| Evidence | What people actually cared about | What to try |
|---|---|---|
| [US iOS reviews](https://apps.apple.com/us/app/levla-habit-tracker-rpg/id6756308631) | Assigning a task to a skill, seeing equipped armor, a good story, optional reminders and a capable everyday tracker. A guild member requested movable icons for easier access. | Make the trained region visible and put the main action within thumb reach. |
| [Expanded iPhone reviews](https://apps.apple.com/us/app/6756308631?platform=iphone&see-all=reviews) | One reviewer who usually dropped trackers after losing a streak did ten press-ups to start a quest and said they bought lifetime access on day one. | Give tonight's activity an identifiable payoff. One enthusiastic purchase says little about month three. |
| [Australian reviews](https://apps.apple.com/au/app/levla-habit-tracker-rpg/id6756308631?platform=ipad) | Praise for the developer's Discord participation and the free version. One early user struggled to learn the tabs. | Reveal features as needed. Keep the logger independent of the world. |
| [Google Play](https://play.google.com/store/apps/details?gl=us&id=com.lifeborne.app) | Some see a generous free version and familiar RPG feel. Others felt serious use required payment or objected to the annual trial presentation. | Show the free path and full renewal amount with equal clarity. |
| [Community praise](https://www.reddit.com/r/levla/comments/1x6w5z4/just_what_ive_been_looking_for/), [Habitica discussion](https://www.reddit.com/r/habitica/comments/1t59nas/what_made_people_quit_habitica/) and [playtest thread](https://www.reddit.com/r/SideProject/comments/1rp1lgf/i_built_runescape_for_selfcare_levla/) | Some players actively want RuneScape nostalgia. Others feel the game overwhelms the tasks or want activity data connected to outcomes. | Offer a quiet session mode. Show what each stat measures and where it came from. |
| [Published Discord suggestions](https://levla.app/blog/patch-24-core-christmas) | Pinning three priorities, multiple reminders, group snoozing, changing effort, reordering habits, queue pause, fight duration and multiple Oaths. | People ask for control of their day as well as more game content. |
| [Published Discord redesign poll](https://levla.app/blog/patch-212-the-wiki-is-here) | The developer reports hundreds of responses, over 72% positive, 22% mixed and 6% strongly negative, rounded. The team revisited typography, color and character after simplifying the design. | Preserve a distinctive world while simplifying navigation. This poll addresses one update among Discord respondents. |

##### Business strategy and operational cost

Levla offers unlimited habits, to-dos and reflections without ads. Paid features include timers, extra customization, social flexibility, more reliable essence drops and member regions. [Published US prices](https://levla.app/about) are $5.99 monthly, $49.99 yearly and $99.99 lifetime. Several Indian purchase variants appear in the store. Their presence alone does not identify which offer a new user gets.

In the [founder interview](https://gtmsauce.com/episodes/2026-12-06-how-i-built-it-20k-month-mobile-app), early testers came from relevant subreddits that permitted promotion. The team later used static Meta ads, community feedback and shareable outfits. The founder described about $20k over a recent month with substantial annual and lifetime sales, and 70–80% of revenue from Android. That figure cannot be treated as monthly recurring revenue, profit or a forecast for iOS. The interview also reports day-one retention moving from 33% to 57% and trial starts from 6.4% to 13.5% soon after changing onboarding. Without cohorts, denominators or a controlled test, use the design as a hypothesis.

The most important warning comes from [the team's economy update](https://levla.app/blog/patch-212-the-wiki-is-here). A player reached level 99 in several skills while content reached level 40. A stamina exploit let players bypass real tasks. A duplication issue distorted the currency supply. A second economy gives users a second way to optimize away the behavior the product exists to encourage.

#### 2. GTA VI and the parts worth adapting

[Take-Two announced availability on 19 November 2026](https://www.take2games.com/ir/news/grand-theft-auto-vi-now-available). Public interviews and game guides reveal a useful model of behavior, with no access to Rockstar's private engine or save format.

| Public evidence | Adaptation for real people |
|---|---|
| [Rockstar's Rob Nelson in Famitsu](https://www.famitsu.com/article/202608/85753) describes stamina-paced exercise, completing sets, resting, repeated training, changing appearance and temporary food buffs. The team discarded tedious grocery maintenance. | Keep separate records for actions, short effects and long-term growth. A food log should never become the price of admission to the gym. |
| [Training guide](https://codenamegta.com/en/game/gta-vi/training) and [fitness walkthrough](https://insider-gaming.com/how-fitness-works-gta-6-strength-cardio-focus/) describe character-specific Strength (health), Cardio (stamina) and Focus (longer slow-motion aiming), rep counters, workout progress and maintenance windows. | A set can feel rewarding while a week tells the longer story. Never require a phone tap per rep. Do not import the game's training schedule into real exercise advice. |
| [Reading guide](https://gta.exputer.com/gta-6/activities/reading-magazines-books-and-comics/) reports a small Focus benefit in a particular reading context. Meditation is also reported to train Focus. | A reading action can change how a character approaches a problem. There is no verified universal +2 per rep, separate Intelligence reward for every book or shoulder-specific growth formula here. |
| [Animation interview](https://www.techradar.com/gaming/gta-6-vice-president-of-animation-says-rockstar-decided-early-on-to-push-the-variation-in-character-sizes-and-body-types-which-meant-animators-had-to-adopt-new-techniques-compared-to-a-traditional-approach) describes sharing animation across body types while preserving physical contact. [A second interview](https://www.techradar.com/gaming/there-are-close-to-a-thousand-animation-sets-for-ambient-activities-how-rockstars-gameplay-animation-makes-gta-6-a-fully-living-and-breathing-world-from-breathtaking-foot-chases-to-details-like-how-characters-open-a-door) describes routine movements punctuated by rare authored moments. | Share one skeleton. Test the hands on a bar and a shirt over the biggest shoulders. Build one memorable place with everyday motion and a few exceptional moments. |

The design principle is that a character remembers a player's behavior. The most valuable reveal is an action that the character used to struggle with and can now perform effortlessly.

#### 3. The competition is closer than Levla

The store pages below describe developer claims, with listed purchase options where useful. They do not show retention, accuracy or revenue. Several of the closest products have too few Indian ratings to summarize. The existence of similar products validates that teams can build them. It leaves the demand question open.

| Product | What overlaps | Strategic implication |
|---|---|---|
| [Muscle Meteor](https://apps.apple.com/in/app/muscle-meteor-workout-habit/id6826933006) | Six visible regions, rotating comparison of starting, current and goal avatars, workout menus and short films during a 21-workout campaign. ₹299 ad removal. | The closest visual substitute. Both growth and short movies are already available. |
| [Bodyverse](https://apps.apple.com/in/app/bodyverse-your-digital-self/id6833846956) | 3D body simulation using exercises, meals and macros, plus voice and photo input. ₹799 monthly and ₹3,999 yearly, with lower offers also listed. | A physiology simulation invites users to judge whether the mirror is accurate. Make an expressive, clearly fictional character. |
| [Ossa](https://apps.apple.com/in/app/ossa-workout-rpg-muscle-rank/id6818619462) | Permanent muscle ranks with fading color, per-set damage, critical hits for personal bests, weekly bosses and friend codes. ₹999 monthly or ₹4,999 yearly. | A boss health bar and glowing muscles have little defensive value on their own. |
| [QuestFit AI](https://apps.apple.com/au/app/questfit-ai-fitness-rpg/id6829870846) | Training, food quests, character classes, evolving physiques and 1v1 auto-battle raids. | Even the combination of nutrition, evolution and fights is occupied. A raid listing does not establish live human opponents. |
| [FitVerso](https://apps.apple.com/in/app/fitverso-workouts-calories-ai/id6759553681) | Hevy and Strong history import, muscle mastery, avatar customization, route progression and paid nutrition features. | Import removes switching friction. It is easy to copy. What the player learns from the import matters more. |
| [Hevy India](https://apps.apple.com/in/app/hevy-gym-tracker-workout-log/id1458862350) | Approximately 11k ratings at 4.9, ₹1,999 yearly. Reviewers praise previous values prefilled and fast set entry. | The benchmark for the sweaty, one-handed moment between sets. |
| [Healthify India](https://apps.apple.com/in/app/healthify-ai-calorie-tracker/id943712366) | Established food logging, photo, voice, macros and coaching. | A complete meal database would create a second product and a second acquisition battle. |

**Where I see room.** Show two users who did exactly the same number of workouts. Make it obvious which one trained pulling movements and read at night, and which one trained legs and meditated, without showing either person's log. Their characters should solve the same scene differently. If switching their training histories changes only a number or particle color, the premise is too weak.

#### 4. The first playable experience

Imagine a private rooftop training room above a city at night. There is one worn bench, a jammed steel shutter, a radio and a desk with a route plan. Wind moves the loose edge of a poster. Through the shutter you can just make out the rooftops beyond. The character tries once to open it, fails, and lets go.

After the first real workout the shutter lifts a little. The next session changes the room permanently. When the final catch gives way, the way the character opens it reflects your week. Pressing specialists lift it overhead. Pulling specialists use the chain and pulley. Lower-body specialists work a foot lever. A mixed routine has its own two-stage animation. Reading reveals the destination on the route plan. Meditation changes the character's breathing and timing just before the lift. The destination is available to everyone. There is no optimal exercise to farm for a better reward.

**The important constraint.** All paths rejoin at the same rooftop. Branch the performance, keep the next location shared. This gives players something personal to compare without multiplying the number of future scenes. A single camera angle, interchangeable props and a small set of additive animations are enough for the test.

##### First chapter, four milestones

| When | What happens | Why someone returns |
|---|---|---|
| First real session | A trained region reacts, a strip of sunlight reaches the floor and a Polaroid appears on the wall. | You can already see where next week's comparison will live. |
| First completed plan week | The shutter opens using your dominant movement pattern. The recap names the sessions that contributed. | You learn why your scene looked different from a friend's. |
| Second completed plan week | A past version of your character appears in the mirror. Play both versions performing the same task. | The difference is timing, coordination, stance and optional silhouette. |
| Fourth completed plan week | Watch a short rooftop sparring sequence against that earlier self. Unlock a permanent patch stitched onto your original jacket. | The chapter has a satisfying finish even if you never pay. |

Plan weeks need not be consecutive. A partial week still creates a photo and preserves contributions. Position the light, sound, camera and fabric so a new outcome reads on a small display. Settle on a still image immediately for Reduce Motion. Never autoplay a full scene between sets.

##### Three places in the app

1. **Today** shows the room, one next action, the weekly commitment and optional compact cards for food and a focus habit. The gym button works before the room loads. On rest days offer a replay or a choice to reschedule.
2. **Train** shows templates, previous weights, reps, one large completion button, rest timer, swap, undo and finish. Allow a partial session. Support kg and lb, warmups, bodyweight and a custom exercise. The active session survives an app termination. An optional quiet mode suppresses reactions until the end.
3. **Character** holds the full model, history scrubber, regional detail, equipment, weekly scenes and progress explanations. Tap a shoulder to see which sets changed it. A separate journal feed is unnecessary at launch.

##### Onboarding and everyday flows

- **First visit.** Pick a face, frame and hair. Select two, three or four planned sessions a week or a flexible custom target. Choose a familiar template or bring a workout history. Show a clearly labeled demonstration of a set and the shutter moving. A demo never becomes a fake training log. Ask for no account, photograph, body weight or health access up front.
- **Existing lifter.** Offer an on-device import from a [Hevy workout export](https://help.hevyapp.com/hc/en-us/articles/43708290987415-Exporting-Your-Data-from-Hevy). Preview recognized exercises, ask about unmatched items, allow cancellation and replay up to 90 days as an origin story. Preview the same import twice to verify it is idempotent. Imported history grants no contest credit. Test the file formats and units using real volunteer exports first.
- **During training.** Open the planned session. A previous shoulder press might show 18 kg per dumbbell × 8. Adjust if needed, tap once and feel a short haptic. A slim shoulder highlight appears while the timer starts. The next set remains editable. Finishing shows a skippable recap and the next planned date.
- **After training elsewhere.** A compatible Apple Health workout can credit attendance once. Ask the user to select movements if detail is missing. A session summary alone cannot establish which muscles were trained. A user who wants only attendance still gets story progress.
- **Meals.** Optional quick-add for kcal and protein, repeat last meal, saved portions or a single selected Apple Health source. Keep an explicit distinction between unknown, partial and complete entries. For a saved dal, roti and paneer meal, let a user edit their actual recipe or portion. Avoid false precision from a standard plate photo. Nutrition remains optional and private.
- **Focus.** Pick reading or meditation, choose a duration, then use a timer or a manual check-in. Show the bookmark moving or the idle stance changing immediately. Users can use both later. Neither is required to unlock the story.
- **Return after a gap.** Display the last achieved scene, the last working weights, and the next planned option. Offer a shorter version or reschedule. Never automatically prescribe a weight increase. No list of overdue chores.

#### 5. Progression rules for a first playtest

These are tunable game rules. They describe a training history and never estimate human tissue growth, cognitive ability or recovery status.

| Layer | What changes | What can be lost |
|---|---|---|
| Immediate response | Every recorded working set gets a short reaction on its main region. Reps and load stay available in real training charts. | The reaction ends immediately. |
| Weekly plan | Each scheduled session can earn one attendance mark. A partial session keeps its sets. The user confirms whether it fulfilled the plan. | A missed slot leaves the weekly target incomplete. No arrears. |
| Regional mastery | Award two points to a primary region and one to a supporting region per eligible working set. Cap at six points per region per session and twelve per week for the prototype. | No decay from time away. Correcting a mistaken entry can adjust derived progress. |
| Style | Movement patterns and optional focus habits choose the scene's performance. Ties use a mixed variant. | Recent style changes as the last four active weeks change. Earned variants remain in the gallery. |
| Atmosphere | A burst of light, sweat, a running radio or a temporary jacket glow signals recent activity. | The room settles back to its ordinary state. Illness, travel and planned recovery have a pause option. |
| Permanent collection | Earned chapter photos, equipment, skill animations and milestones. | No removal for inactivity or subscription cancellation. |

**Worked example.** Three shoulder press working sets grant six shoulder points and three arm points. Three chest press sets then give six chest points and bring arms to the six-point session cap. A fourth shoulder set still records the actual workout. It grants no more shoulder or arm points. Warmups count in the journal but earn no regional points. Changing 8 reps to 9 updates the training record without duplicating the reward. These are author-selected weights for an entertainment system. They have no anatomical precision.

For the first playable model use shoulders, chest, back, arms, legs and core. Make the first lasting visual stage require at least two separate sessions credited to a region and eight points. Try later stages at 24 and 48 points, then use skill details and equipment to prevent unlimited inflation. Offer a fixed-body setting where only movement, clothing and environment change. Show the caps as limits on points, never as encouragement to train until a bar fills.

**Discipline without punishment.** A missing log is unknown. A deliberately skipped session may delay a scene. A scheduled day off cannot break a streak. The current week always starts clean. Let the player change future commitments without rewriting past performance. In a bad week, the useful question is what would make the next session achievable.

**Why food is different.** A goal is an intention. As the [NIDDK planner](https://www.niddk.nih.gov/bwp) illustrates, activity and the goal timeline also matter. A number above or below a personal target cannot establish the body's energy balance, much less a visible change in fat or muscle. Never give more points for eating less, exercising to erase a meal, exceeding a protein target or chasing a lower weight. A complete food check-in can light the kitchen or change a post-workout scene, capped once a day. If users enable personal target ranges, show those privately and neutrally. Do not publish a diet score. A [27-study review](https://pubmed.ncbi.nlm.nih.gov/40640999/) found observational associations with disordered eating that experimental work did not consistently reproduce. That uncertainty supports caution without claiming that an app causes a disorder.

#### 6. Social play and the scope boundary

**First rival.** Your previous character. It has your history, is always available and has no incentive to cheat. Let people privately compare months or share a cropped, silent recap containing only the fictional character. Hide dates, body measurements, real names, food and training totals by default.

**Next experiment.** A friend code pairs two consenting adults who work toward a joint scene. Each owns their own weekly target. Neither loses progress if the other stops. No public discovery, open messaging or cash stakes.

**Then try a duel.** Both players lock their own plans before the week starts. Completion fraction is capped at 100%. Two of two ties four of four. Score a maximum of one mark per planned day. No rewards for lifting more weight, exercising longer or eating less. A training style selects a move. A tie may end in a cinematic draw or a cosmetic tactical choice. Use manually confirmed commitments for shared stakes, keep HealthKit data out of the social service, and admit that self-reported attendance is unverifiable. Limit prizes to cosmetics. Keep a pause or forfeit option with no loss of long-term progress.

There is a case for competition. In the [602-person STEP UP trial](https://pubmed.ncbi.nlm.nih.gov/31498375/), competition had the strongest step-count result, including at follow-up. Walking in a structured trial is a different behavior from consistent lifting. A [36-trial meta-analysis](https://pmc.ncbi.nlm.nih.gov/articles/PMC11701442/) found a modest average step gain from gamification. Neither study proves that players will pay for an avatar or attend the gym more often.

**Release order**

| Stage | Include | Hold back |
|---|---|---|
| Concept test | Two histories, one shutter scene, a comeback screen, a logging comparison and a manually prepared weekly recap. | Production art library, subscriptions and backend. |
| First TestFlight | One shared rig, a small selection of looks, about 30 common lifts plus custom mappings, templates, set log, offline history, first chapter, optional focus habit and quiet mode. | Food database, AI coach, wearables app, paid progression and friend network. |
| Public 1.0 if tests pass | Full four-milestone chapter, export and recovery, optional workout import, nutrition quick-add and presets if users return for them, accessibility, support and privacy controls. | Live fights, economy, user-uploaded characters, real-time multiplayer and free roaming. |
| Paid expansion | New places and scenes, wardrobe and deeper history comparisons. Test friend pairs separately. | A subscription until the team can deliver repeat value. |

#### 7. How I would build it on iPhone

##### Stack decision

Use Swift and SwiftUI for the product and RealityKit inside a bounded character scene. Treat iOS 18 as a proposed minimum to test on real hardware. The technically risky component is a dressed, animated human who changes shape without clipping. Prove that component before choosing a permanent export pipeline or ordering a collection of clothes.

| Concern | First choice | Reason to change |
|---|---|---|
| Interaction | SwiftUI, native navigation, accessible controls and haptics. ActivityKit for a rest timer with no sensitive details by default. | Add a Watch app if users leave the phone in a locker and lose sessions. |
| Character | Blender for authoring, rigging and shape keys. Validate skeleton, animation clips and blend shapes through USD/USDZ. Load with RealityKit and display in RealityView. | If the central experience becomes sustained interactive combat across platforms, evaluate Unity. If the asset workflow fails, ship discrete mesh stages or layered 2D art. |
| Journal | SQLite through GRDB, transactional writes, versioned migrations, iOS Data Protection, no account required. SwiftData also works if the team is more productive with it. | Use explicit migrations and replay tests either way. A missed set or lost history is a serious trust failure. |
| Scoring | Deterministic Swift rules with a versioned exercise map, saved historical snapshots and tests for edits, imports and caps. | For contests, validate limited shared commitments on a server. Never treat a client-submitted XP balance as authoritative. |
| Integrations | Optional read-only HealthKit for requested workout summaries, later energy and protein. A separate file importer handles detailed workouts. | Add write-back only after designing source attribution and deduplication. Never write fictional stats to Health. |
| Commerce | StoreKit 2, verified transactions, entitlement updates, restore and clear trial terms. | RevenueCat is reasonable if cross-platform subscriptions, experiments and support become material. |
| Online features | Start with bundled assets. Add versioned content from object storage and a CDN when releases justify it. | When friend challenges justify accounts, use Sign in with Apple, TypeScript with Node and a small API, Postgres, scheduled settlement jobs and APNs. A single service is enough. |

React Native and Expo are credible for a mostly 2D, cross-platform product. The team behind Levla used them. For the requested iOS experience, SwiftUI keeps the workout form, health permissions, live timer and embedded renderer in one native toolchain. Existing TypeScript skills transfer cleanly to later services. Do not choose a complex game engine just for an idle room.

##### The art test that decides feasibility

1. Commission or license one original human design with convincing anatomy and stylized materials. Confirm commercial use, modification, app distribution and promotional rights. Add original streetwear, manga-inspired and athletic looks through art direction. Recognizable franchise characters require permission.
2. Produce one shared skeleton, two compatible frames, six subtle regional shape keys and a limited safe range. Start with a sleeveless top and one fitted shirt. Each fitted garment needs compatible deformation or an alternative mesh. Hide fully covered body areas where appropriate.
3. Author breathing, checking a wrist wrap, reading, seated breathing, a return greeting and the shutter interaction. Keep procedural motion small. Validate shoulder flexion, bar grip, wrist alignment, bench contact, hair and garment collisions at maximum combinations. A rig that works only unclothed has failed.
4. Export a tiny test asset and inspect the actual device result. Verify that a playing skeletal animation does not reset the desired shape weights. If the authoring tool drops shape keys or a clip overwrites them, test another conversion step or use discrete meshes. Never bet the product on desktop preview quality.
5. Budget for one foreground animated character and a baked room. Use a reflection captured from the past or a staged cut for the mirror if two live rigs are expensive. Pause 3D offscreen, use a still while logging, offer Reduce Motion, avoid color-only feedback and make every reward understandable in text.
6. On the oldest supported iPhone test at least 30 frames per second in the room and a stable 20-minute training session without blocking input, excessive heat or repeated asset loads. Proposed targets are under 100 ms to acknowledge a saved set and under two seconds for the user to confirm a prefilled one. Profile on devices before promising either.

##### Data flow and failure handling

Keep real records, game state and the renderer separate. The source of truth is the current revision of each activity. A renderer can be discarded and rebuilt at any time.

| Record | Minimum information | Invariant |
|---|---|---|
| Plan week | Local calendar boundary, chosen zone, target, slots, pauses and revision | Future edits never silently change a closed week. Support a configurable day boundary for people who train past midnight. |
| Workout and set | Stable IDs, source reference, timestamps, exercise, unit, per-side convention, reps, load, warmup flag, revision and deletion | A single set has one current version. Autosave edits and allow undo. |
| Exercise map | Version, primary and supporting region, movement pattern and custom override | Unknown movements earn attendance only until mapped. Show the mapping before confirmation. |
| Focus and food | Optional event ID, source, quantity, unit, local day and completeness | Missing data never means a failure. A user can turn these features off and remove the history. |
| Awards and chapter state | Activity reference, rule version, region, awarded points, cap, scene choice and unlock | Replaying the same input has the same result. Keep earned cosmetic milestones separate from recalculated charts. |
| Render snapshot | Character configuration, bounded shape weights, gesture, outfit and room flags | A historical date renders from game data without exposing the source diary. |

**Critical path.** Validate the set and save it locally with its scoring change in one transaction. Acknowledge it and begin the rest timer from a stored timestamp. Only then play the optional reaction. If rendering, networking, purchases or analytics fail, set entry continues normally.

**Import defenses.** Keep source IDs and import fingerprints. Merge repeated receipts from one source. For overlapping Apple Watch, file and manual sessions, ask before combining ambiguous matches. Link a session summary to its detailed sets and count attendance once. Process deletions and edits by recalculating affected periods. Test retries, two identical sets in a row, midnight, changing countries, daylight saving, kg/lb conversion and backdated logs. Duplicate prevention must not delete valid consecutive sets.

**Privacy and recovery.** Request only the data a user enables, at the point of use. Apple intentionally makes denied read access difficult to distinguish from missing records. Keep all manual flows usable. Provide local export, encrypted backup and a tested restore path, including a clear warning that deleting a local-only installation without a backup can lose progress. Keep personal health data out of iCloud sync and backups. Keep health values, journal text and revealing derived data out of diagnostics, ads, marketing, public profiles and game services. Provide deletion and revoke controls. Account deletion must be available in the app if accounts are added.

**Paid and social safeguards.** Limit analytics to consented, purpose-appropriate product events. For the first cohort, compute adherence locally and collect a user-approved summary. Use verified StoreKit entitlements, handle refunds and expirations, and allow offline access to owned content as appropriate. A failed purchase or expired plan must never hide a user's training history. If user-generated content is introduced, plan reporting, blocking, filtering, moderation and support before release.

Apple references include [RealityView](https://developer.apple.com/documentation/realitykit/realityview), [blend shape weights](https://developer.apple.com/documentation/realitykit/blendshapeweightscomponent), [USDZ sample](https://developer.apple.com/documentation/visionOS/BOT-anist), [Live Activities](https://developer.apple.com/documentation/activitykit/displaying-live-data-with-live-activities), [HealthKit privacy](https://developer.apple.com/documentation/healthkit/protecting-user-privacy), [HKWorkout](https://developer.apple.com/documentation/healthkit/hkworkout), [HealthKit types](https://developer.apple.com/documentation/healthkit/data-types), [StoreKit entitlements](https://developer.apple.com/documentation/storekit/transaction/currententitlements) and [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/) sections 1.2, 3.1, 5.1 and 5.2. Recheck current rules before submission.

#### 8. Proving there is a business

##### Who will pay and for what?

Start with English-speaking adults who already intend to lift two to four times weekly and like character progression. Recruit locally in Gurugram where interviews and gym observation are practical, and include remote iPhone users for a second price test. This is an acquisition hypothesis rather than an India-only product decision.

**Free forever.** Workout templates and logs, rest timer, history, regional development, progress explanations, essential accessibility, export and the first chapter. The product must remain useful after the story ends.

**First paid test.** Offer a second complete chapter and matching equipment as a one-time ₹499 purchase. If users repeatedly return for fresh scenes, test ₹199 per month or ₹1,499 per year for ongoing chapters, alternate rooms, wardrobe releases and deeper historical replays. A possible international test is US$4.99 monthly or US$29.99 yearly. Show the full renewal price and free path. Never sell progress multipliers, recovery from missed days or stronger characters.

**Subscription decision.** If people want to own a chapter and disappear, sell chapter packs. If people keep training and want new stories and comparisons, consider a subscription. A subscription creates a recurring obligation to produce work. Measure the artist time per scene, new outfit and compatibility pass before setting a release calendar.

##### Revenue sanity check

At ₹1,499 per year, each active annual subscriber is worth roughly ₹125 in monthly gross sales equivalent. An annual transaction arrives up front. These figures divide the listed price by twelve for comparison and exclude refunds, taxes, platform fees, acquisition, support, art and churn.

| Active annual subscribers | Gross annual value | Monthly equivalent |
|---:|---:|---:|
| 100 | ₹1,49,900 | ₹12,492 |
| 1,000 | ₹14,99,000 | ₹1,24,917 |
| 4,003 | ₹60,00,497 | ₹5,00,041 |

At an illustrative 2% install-to-paying conversion, acquiring 4,003 annual subscribers would take about 200,150 installs before churn, assuming every payer picks annual. The 2% is a sensitivity input. [RevenueCat's broader iOS sample](https://www.revenuecat.com/blog/engineering/android-paywall-gap) reports a 2.6% median by day 35 across categories, which is not an India-specific forecast. Measure the actual funnel before buying installs.

##### Four tests before scaling

1. **Desirability before implementation.** Show 12 target lifters three short concepts in alternating order. Compare a conventional journal, a body that changes and a character that uses what they trained. Ask them to explain what changed without a narration. Ask for a concrete next action, such as booking a follow-up after their next workout. If people cannot connect the scene to their own action, fix the visual language.
2. **A 14-day manual trial.** Recruit 15 inconsistent lifters and let them keep their usual log. Use a minimal voluntary summary to prepare a personalized weekly scene. No body photos or calorie diaries needed. Record who comes back for the next session, who asks to see the next chapter and who shares a recap unprompted. If people want only a one-time transformation, test a paid recap tool.
3. **A four-week TestFlight comparison.** Recruit roughly 60 adults. Record a baseline and randomly split them between the same logger with a conventional progress recap and the logger with character progression. Compare the share of planned sessions recorded in weeks three and four, and the share returning within seven days of a missed session. Ask whether actual training changed. Logs alone measure reporting. This is a directional pilot, too small to establish a modest causal effect.
4. **A real price test.** Show an optional, accurately priced second chapter after a meaningful result. [TestFlight purchases](https://developer.apple.com/in-app-purchase/) are simulated. Measure actual paid demand only with a compliant live purchase. Compare realized revenue against artist hours, refunds and support. Keep unpaid interest and paid orders separate.

**Proposed decision thresholds.** Of the 15 manual testers, aim for at least eight who submit another workout in week two without personal chasing and five who ask for another scene. In the pilot look for a roughly ten-percentage-point improvement in later planned-session completion versus the plain logger, no slower repeat-set flow and no increase in reported guilt or unnecessary exercise. Treat the numbers as internal screening rules, not industry benchmarks. If the result is close or noisy, repeat with a larger cohort before spending on acquisition.

**What would change my recommendation?**

- Users keep Hevy and love the recap. Make a companion with a superb import and replay experience.
- People use the logger but skip the story. Reduce the world to a character page and sell better training tools only if they have clear demand.
- People keep returning to the story without returning to training. The discipline hypothesis failed. Decide explicitly whether to pursue a game.
- People return to training, understand their character, pay for more and the art cost is sustainable. Expand the world one shared location at a time.

The first creative brief is simple. Give an artist two weekly logs with the same number of sessions and ask for two visibly different ways of opening one shutter. Give a player both scenes and ask which one belongs to them, and why.
