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
| D17 | First substantial arc targets roughly 90 days of consistent use | Divide into smaller monthly chapters. Initial launch can deliver month one with a credible plan for months two and three. Avoid calendar locks and overdue story debt. |
| D18 | iOS first, production quality, sustainable subscription business | Explore optional cosmetics and character sales. No multiplayer in V1. Validate willingness to pay and recurring content costs. |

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

PROPOSED — Free core logging, original starter avatars, essential progression, first chapter, history, recovery, privacy, export and basic accessibility. Premium possibilities include additional narrative content, rooms, deeper comparisons, animation packs and wardrobe. Preserve an earned route through the promised main narrative. Decide exactly where premium content starts before advertising a 90-day arc.

| Offer | Later India test | Notes |
|---|---:|---|
| Monthly | ₹249 | Earlier fitness-only test was ₹199 |
| Annual | ₹1,799 | Earlier ₹1,499 scenario remains in the archive |
| Character | ₹199–499 | Cosmetic only |
| Clothes | ₹99–299 | Show compatibility first |
| Apartment | ₹299–699 | Style variants for earned upgrades |
| Seasonal collection | ₹399–799 | Later if content production is sustainable |

The earlier international hypothesis was US$4.99 monthly or US$29.99 yearly. A standalone ₹499 chapter can test ownership preference. Start with a limited storefront. Show the full renewal amount, free path, restore and cancellation information. Avoid selling XP, discipline, energy, recovery or favorable mission odds. The owner proposed a long rewarded ad to skip recovery. The counterargument is that it rewards screen time and creates an incentive to make recovery unpleasant. OPEN, default to no ads until resolved.

At ₹1,799 annually, 1,000 active annual subscriptions represent about ₹1,49,917 monthly gross equivalent. About 3,336 annual subscriptions reach ₹5 lakh monthly equivalent before fees, taxes, refunds, churn, content, support or acquisition. At an illustrative 2% all-annual conversion this would take about 166,800 installs before churn. Annual cash receipts differ from recognized monthly revenue. Use realized renewal cohorts and artist cost per release before scaling paid acquisition.

Recruit in permitted communities and local gyms or study groups, initially including Gurugram and remote English-speaking iPhone users. Compare a short training transformation, a late-night desk restoration and a mixed week. Offer optional private previews of a shareable 15-second recap. The default share contains the fictional world only. Validate the audience before treating India as the only market or iOS as the permanent platform boundary.

<a id="world"></a>
## 3. World bible and narrative

### Season one — The Signal

PROPOSED — Seven years after a mysterious collapse, isolated survivors inhabit a city reclaimed by nature. The hostile infected are called the Hollow. The protagonist awakens on an apartment rooftop with a damaged radio, backpack, mattress, broken solar panel, a few personal belongings and a notebook of coordinates. Each night, an emergency broadcast repeats and a distant building lights up for exactly sixty seconds. Someone may still be alive.

Restore a shelter, trace the transmission and reconnect survivors. Keep the cause of the catastrophe uncertain. Biological origins appeared in an early pitch. The player's extraordinary abilities must remain ambiguous even if characters speculate about the infection. Reveal clues through recovered messages, changing surroundings and unusual feats.

| Story beat | Place | Objective | Proposed release |
|---|---|---|---|
| Prologue | Rooftop | Create a sanctuary and witness the light | Month 1 |
| 1. First Light | Apartment building | Restore power | Month 1 |
| 2. Dead Frequency | Nearby rooftops | Repair the radio | Month 1 |
| 3. Below | Basement | Secure street access | Tease in month 1, expand in month 2 |
| 4. Empty Streets | Residential district | Find a survivor | Month 2 |
| 5. The Crossing | Metro | Reach another district | Month 2 or 3 |
| 6. Sanctuary | Hospital | Establish a settlement | Month 3 |
| 7. The Signal | Broadcast tower | Investigate the source and open the next mystery | Month 3 |

Potential bosses include the Warden in the basement, the Echo in the metro, the Collector in a shopping district, the Behemoth near industrial machinery and the Shepherd at the tower. These are candidates. If the first release ends before the basement, use a rooftop encounter or move the first boss to the next release. Do not silently commission all five.

### Shelter and world state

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

Use predetermined camera views, modular furniture anchors, compatible item variants, occupancy rules and character interaction points. A desk upgrade must preserve seated animation alignment. Ambient changes include local daylight, seasons, rain, birds, moving cloth, distant infected silhouettes, rare transmissions, helicopters and city lights. Prefer local scripted weather over requiring location. Keep horror in selected missions with a skip or summary option. Test intensity, accessibility and rating before distribution.

### Character and companion

Allow a self-inspired human or an independent fictional persona. V1 options include name, compatible body frame, face presets, skin tone, starting build, hair and color, eyes, facial hair and outfits. LATER — detailed sliders, body proportions, tattoos and richer accessories. Use original art and documented commercial rights. Real franchise characters such as Lucia and Jason and trending anime characters were early references, never cleared assets.

Starter examples were Axel, Mira, Kai and Ren. Premium concepts were Dante, Nyx, Viktor and Raven. Contemporary, streetwear, manga-inspired, tactical, cyberpunk and gothic looks were explored. Treat these as naming and styling sketches. Prioritize a coherent survivor collection. Four initial presets were estimated. Final free/paid split is open.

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

Target a meaningful first result within two minutes. Show a short skippable transformation. Ask about fitness, productivity, learning, mindfulness, healthier routines or a custom journey. Let the user choose a preset or customize. Recommend three to five commitments with editable targets, schedules, units and reminders. Never require the suggested gym or reading defaults. Demonstrate the consequence of one selected activity with a clearly marked preview. Do not save fake activity. Enter the rooftop, see the broadcast and reveal the next real action. Offer permissions only when the related feature is used. Delay commercial offers until value has been experienced.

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

Test specialist equivalence with the earlier 345-point examples in STR/END/INT/FOC/WIS/VIT/DIS order. Athlete 85/65/20/35/15/55/70, engineer 12/20/85/75/40/43/70 and mixed 45/40/50/45/35/60/70. Overall level calculation remains open. An optional class can emerge from recent dominant skills, never permanently lock a player. Examples include Vanguard, Architect, Monk, Strategist, Wanderer, Sage, Champion, Visionary and balanced Polymath. Classes affect poses, scenes, style and approaches.

### Regional avatar model

The original six channels were shoulders, chest, back, arms, legs and core. Test splitting back into upper back and lats and separating glutes from legs to reach eight. Keep the exercise taxonomy independent of render channels. Candidate visual stages from 0–5 move from selected starting build through subtle, visible, developed, advanced and elite fictional forms. Blend within safe bounds. Preserve chosen frame, offer no-morph mode and separate temporary effects from underlying development.

| Movement | Example game contribution |
|---|---|
| Shoulder press | 65% shoulders, 25% arms, 10% core |
| Bench press | 60% chest, 25% arms, 15% shoulders |
| Pull-up | 50% lats, 30% arms, 20% upper back |
| Squat | 60% legs, 30% glutes, 10% core |
| Deadlift | 35% glutes, 35% legs, 30% back group |
| Curl | 100% arms |

Earlier alternatives included primary +2 and supporting +1 per working set, six points per region per session, twelve weekly and a first visual change after eight points on two separate occasions. These are competing models. Pick one after testing. Do not add the two together. Warmups remain in training history. Unknown movements need mapping. Extra sets, edits and imports cannot bypass caps. No UI should urge exercise just to fill an XP bar.

For intellectual parity, test a desk evolution at INT 1/5/10/15/20/30/40/50/65/80/100 covering notebook, reading corner, repaired radio, laptop, electronics bench, workstation, drone station, research lab, automation, unusual technology and a landmark facility. Where an item is also a story prerequisite, provide a general route to the basic item and make the skill version an enhancement.

### Condition, absence and recovery

Permanent — lifetime progress, achieved mastery, equipment, purchases, rescued companions, milestones, historical snapshots and completed chapters. Temporary — condition, recent movement effects, momentum, dust, lights and active bonuses. Daily — current commitments and reactions.

EXAMPLE — mastery 80 and condition 90% can display an effective value of 72. Base main mission eligibility on achieved mastery so that one absence cannot relock an earned chapter. Use temporary condition for presentation or optional advantages. Earlier candidate thresholds were 1–2 missed planned commitments without penalty, 3–5 fading effects, 6–10 small loss, 11–20 noticeable loss, then a maximum 25% penalty. Apply only after a meaningful absence, per scheduled category. Normalize for plan frequency. Never count ten unchecked tasks on one day as ten absent days. Rest, illness, injury, vacation, unconfigured habits, missing permission or missing data alone cannot trigger a penalty. Exact absence evidence and grace window remain OPEN.

Return sequence — open the curtains, restart a generator, offer one achievable commitment and show “Resurgence.” Recover at twice the normal gain only up to the prior peak, then resume normal rates. No backlog, lost companion, broken purchase or compulsory ad. Test whether decay decreases return rates compared with positive-only recovery.

<a id="missions"></a>
## 6. Missions, economy and story execution

**Immediate** — one saved action produces a haptic, a relevant gesture or a small skill delta. **Daily** — choose a priority, do it, advance a visible project and discover the next opportunity. **Long term** — different histories open different approaches, restore districts, rescue survivors and reveal the signal. Idle scenes continue conceptually when the app is closed. No need to keep a renderer running.

| Resource | Source | Purpose |
|---|---|---|
| XP | Qualifying real actions | General and specialized mastery |
| Energy | Capped commitment completion | Proposed cost for repeatable expeditions |
| Scrap | Exploration and discoveries | Equipment and fixed shelter upgrades |
| Blueprints | Story and milestones | New craftable options and technology |

The early concept charged 30 energy for missions such as hospital exploration. The later recommendation removes energy from main story gates to avoid stacking costs. OPEN for confirmation. Default to story prerequisite plus general progress plus any qualifying route. Keep side and mastery missions specialized, bosses chapter-based, companion quests milestone-based, seasonal events accessible, secret discoveries optional and energy out of the store.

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

Five destinations are proposed. Test a persistent bar against contextual navigation. Settings live in profile. Portrait, level and XP top left, resource summary top right, character and safe touch targets centrally, occasional dialogue with room for Dynamic Type. Native bottom sheet has collapsed world, half-height priorities and full management. A logging shortcut remains usable before assets load. Provide still imagery and text for reduced motion, VoiceOver labels, captions, haptic and sound controls, adequate contrast, no color-only status and a quiet logging mode.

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

Check contrast on actual backgrounds. Typography, iconography, final palette and screen layouts remain open. No concept has been approved yet.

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
| Online | Sign in with Apple, TypeScript, Node.js, small modular HTTP service, PostgreSQL | Add accounts only with a concrete sync or service need. No initial microservices or multiplayer backend. |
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

Start from a private local journal. If online features are approved, the API owns account links, entitlement verification where needed, asset manifests, deletion requests and later challenge settlement. Store shared data in Postgres with per-player authorization, constraints and transaction logs. Separate storage for health-sensitive records would need an explicit approved policy. Do not sync raw activity by default. Prefer content IDs or minimal opted-in manual commitments for later social play.

For approved sync, queue local changes durably, resume with cursors, deduplicate request IDs, process tombstones and preserve conflicts instead of silently overwriting activity. Offline devices cannot grant duplicate shared rewards. Rate-limit shared endpoints, validate access on every resource, keep credentials in Keychain or server secret storage and never trust client-reported competitive totals. If the service is offline, keep the journal, timer and bundled story usable.

Deliver signed or otherwise integrity-verified manifests with asset version, supported app version, size, dependencies and checksums. Download to staging, verify, switch atomically and retain the last good set. Keep starter content bundled. Allow cache eviction without deleting progression. No executable updates through content packs. Pin mission definitions during an encounter.

Privacy default — granular opt-in, read-only HealthKit first, clear fitness purpose, local manual alternatives and no sale or advertising use of health data. Keep personal health information out of iCloud sync and backups. Provide reviewed local export, protected backup and tested recovery with clear limits for app deletion. Respect deletion across caches, derived views and synced records. If accounts exist support in-app deletion. Recheck applicable health, intellectual property, subscription, content rating, privacy and user-generated content requirements before launch. Apple reference links are in Appendix A. A store subscription restore alone will not restore a lost local character.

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
| Character production | One skeleton, two frames, four presets, 6–8 outfits, 6–8 regional controls, 20–30 clips. Earlier concept estimated 15–25 clips |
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
| 7. Public V1 | Month-one narrative, App Store materials, support, ethical commerce, privacy controls and content calendar | Usability, rights, restore, payment, reliability and delivery gates pass |
| 8. Sustain | Remaining first arc, repeatable discoveries, cosmetics and considered expansions | Repeat value, sustainable art costs and paid retention |

**Next visual boards in order** — day-one rooftop, six-month rooftop from the same camera, human presets with wardrobe and transformations, infected and supernatural mood, iOS home and sheets, workout logger, focus experience, character attributes and timeline, mission eligibility and approaches. Use two matched lifestyles so workout and intellectual progress have equal creative weight. No such boards have been produced yet.

### Evidence plan

The strongest question is whether people perform the next planned activity after a miss. A richer diary can increase logging alone. Separate self-reported behavior from recorded events. Suggested measures are first real action, first understood world change, time per repeat set, active weeks, week-three/four plan completion, return within seven days of a miss, skips, perceived guilt, voluntary sharing, paid conversion, renewal, refunds and cost per chapter. Define denominators before testing. Count due commitments after legitimate pauses. Report people with zero qualifying opportunities separately.

Adapt the original 12-person concept test, 15-person two-week manual trial and approximately 60-person randomized four-week pilot from Appendix A to include study-only and mixed routines. Keep the logger identical across arms. Compare conventional recaps to narrative consequences. Track study and gym cohorts separately. Use real paid purchases only after authorized live release. Treat small-sample thresholds as directional signals. If people love only the history reveal, consider a companion or recap tool. If people play more without acting more, the personal development hypothesis has failed.

### Acceptance scenarios for future implementation

| ID | Required test |
|---|---|
| T01 | With no gym, wearable, health permission or purchases, complete each critical story branch through an attainable alternative. Repeat for a lifter, a reader, a meditation-focused user and a mixed plan. |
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

### Open decisions before detailed implementation

- Validate public name and rights, audience, age range, launch regions, pricing and legal requirements for health and horror content.
- Select engine, minimum OS, art vendors, import formats, frame compatibility, final channel count and tested asset pipeline.
- Choose gates, XP curve, class effects, caps, condition definition, grace rules, ads policy, energy scope, milestone cadence and ending.
- Determine day-one catalog and content volume, release calendar, exact free boundary, character ownership after subscriptions and content production budget.
- Decide local-only versus account sync, encrypted recovery, deletion retention, observability and which permissions deliver actual user benefit.
- Validate use of the navigation bar, onboarding length, preview order, paywall timing, typography, palette and non-gym usability.

<a id="history"></a>
## 11. Decision history and future scope

| Earlier discussion | Current handling |
|---|---|
| Fitness-only Setborne, “Your next set changes the story” | Superseded by life RPG. Keep the shutter as a possible vignette. |
| ALTER, “What you do becomes who you are” | Interim concept. Other names included Ascend, Eidon, Become, Awaken, Vyra, Anima, Aetra, Kinform and Evolve. Use AFTERLIGHT for this project. |
| Three tabs and a four-milestone lifting story | Replaced by full-screen rooftop, sheets and a 90-day narrative. Historical mirror and photos remain optional. |
| Paid franchise characters and pop-culture skins | Use original IP or documented licenses. |
| Daily calorie-driven body size and long-term punishment | Neutral optional food logs and recoverable condition. Preserve mastery. |
| Every mission charged energy | Later proposal limits energy to repeatable content. Confirm before shipping. |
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
