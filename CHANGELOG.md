# Changelog — Patient Metrics

All notable changes to this project are documented here.

Versioning follows **W.x.y.z** format:
- **W** — Major public releases
- **x** — Major features or updates
- **y** — Minor sub-features or updates
- **z** — Bug fixes

---

## [1.9.1.0] - 2026-12-18

### Changed
- **A cleared start looks cleared.** When values aren't remembered, every input starts unset: no sex selected, and birth year, feet, inches and pounds marked with a dashed amber outline and tint. Each mark clears once that value is entered: wheel scrolled or tapped, list chosen, value typed, or a result typed that fills it in.
- **Wheels no longer enter values on their own.** Before, Wheel mode quietly filled in 160 lb, 5′6″ and age 45 on a cleared start, so results showed numbers nobody had entered. The wheels still rest there, but a single tap is needed to enter the value shown. Results stay "—" until their inputs are set.
- **Sex no longer defaults to Male.** With "Remember values" on, the saved patient's sex is restored as before.
- Values that depend on sex wait for a selection instead of assuming male:
  - IBW and LBW tiles show "Select sex" once height (and weight, for LBW) are entered.
  - Reference items show "—" with "Select sex": creatinine clearance (Cockcroft-Gault), IBW- and LBW-based doses, and the IBW/LBW rows on drug cards.
  - TCI Sim sync already waited for sex.

## [1.9.0.2] - 2026-12-15

### Changed
- The header sync chip now reads **Sync** instead of TCI. Green means the cloud has stored the latest values. Whether TCI Sim has pulled them yet doesn't affect it. Settings now says "Synced to the cloud at …".
- Failure messages describe the cloud upload: "Upload failed. The sync server isn't accepting uploads from <this address>, or the connection dropped." / "Offline. Will upload when the connection is back."
- When the sync server rejects an upload, the message includes its reason, e.g. "Upload failed: the sync server returned error 400 (invalid-patient)."

## [1.9.0.1] - 2026-12-15

### Fixed
- **TCI Sim sync failures are now visible.** When a push fails, the header dot turns red and Settings says why. For example: "Couldn't reach TCI Sim. If you're online, TCI Sim isn't accepting syncs from <this address>." Before, the dot stayed amber with no explanation. The browser reports a blocked address (CORS) and a lost connection the same way, so the message names both.
- Failed pushes now retry when the app returns to the foreground, comes back online, or Settings is opened. Before, they retried only on the next value change.
- A slow reply for older values can no longer turn the dot green while newer values are still waiting to send.
- If sync is on but the pairing code is missing from storage, a new code is created. Before, the app sent nothing and the dot stayed amber.

## [1.9.0.0] - 2026-12-14

### Removed
- **Weight factor.** The factor slider and the Adj. kg / Adj. lb boxes are gone, along with their tap-to-type entries. A `factor` value saved by "Remember values" in an earlier version is ignored and dropped on the next save.

### Added
- **Input mode switch on the main screen.** A Wheel / List / Type switch sits in a new bottom bar beside Reference (formerly Scroll wheel / Popup select / Text entry in Settings). Entered values carry over when you switch.
- **Derived weights on the main screen.** IBW (Devine) and LBW (James) show as tiles in the Weight card, using the main page's height, weight and sex. They are the same values, formulas and sources as the Patient Summary page (now built from one shared definition). Tap either for the calculation, notes and reference. A tile reads "—" until height (IBW) or height and weight (LBW) are set.
- **BMI category.** The WHO category (e.g. Overweight) now shows with BMI: inside the box in Wheel mode, beside the BMI label in List / Type mode, where the box is narrower. It was previously only a hover tooltip.
- **TCI Sim sync status in the header.** While Push to TCI Sim is on, a chip shows the last sync time: green once the latest values are pushed, amber while a push is pending or after one fails, grey until age, sex, height and weight are all set. Tap it to open Settings.

### Changed
- **Settings is a full-screen sheet** that slides up like Reference, opened from a gear icon, instead of a panel that pushed the main screen down. Wheel inertia (Wheel mode only), Remember values, Sync to TCI Sim and the About text each have their own section.
- **Layout.** Reference moves into the bottom bar, which stays at the bottom of the screen above the home indicator. In Wheel mode the pound wheel sits beside the kg and BMI boxes; in List / Type mode pounds, kg and BMI share one row. Age and Height stay separate cards; the Age card is a fixed 118 px wide so "167.6 cm" fits on one line on phones 375 px wide or wider.
- **Larger tap targets.** Tap-to-type boxes, dropdowns and text fields are at least 44 px tall (were 32 – 42 px). M / F is 32 px tall (was about 18 px). Settings is a 44 px icon button.
- Installed as a home-screen app on an iPhone 15-sized screen, the main screen fits without scrolling in every mode. In a Safari tab, Wheel mode scrolls about 26 px (was about 105 px); List and Type fit.

---

## [1.8.1.1] - 2026-10-28

### Changed
- **Patient Summary → Sync to main writes values back exactly.** Values typed on the Patient Summary are the source of truth, so weight and height are no longer rounded to the nearest lb / inch when synced: 70 kg / 170 cm stay 70.0 kg / 170.0 cm on the main page instead of becoming 69.9 kg / 170.2 cm. The white lb / ft / in inputs only round them for display. The banner text and the ≈ imperial hint (now to 0.1 lb / 0.1 in) are updated to match.

### Fixed
- A Patient Summary entry close to the main page's value could be silently discarded because it fell inside a ±0.1 cm / ±0.05 kg tolerance — e.g. changing 165.1 cm to 165.2 cm snapped back to 165.1. Now any typed value is kept exactly, unless it is just the number the field already showed for the main page (age to 1 yr, kg / cm to 0.1); the "values differ" banner compares exactly.

---

## [1.8.1.0] - 2026-10-28

### Added
- **Tap-to-type on every computed field.** Age, Centimetres, Metres, Kilograms, BMI, Weight factor, Adj. kg and Adj. lb (the orange / blue boxes) can now be tapped and typed into on the keypad. Everything else — including the white inputs — backfills live as you type:
  - **Age** → birth year (current year − age).
  - **Centimetres / Metres** → feet + inches.
  - **Kilograms** → pounds.
  - **BMI** → weight at the current height (kg = BMI × m²; needs a height).
  - **Weight factor** → slider. **Adj. kg / Adj. lb** → weight factor, weight held (needs a weight).
- Typed metric values are kept exactly rather than rounded through whole pounds / inches (70 kg stays 70.0 kg, not 69.9). The white inputs show the nearest value they can display: whole numbers on the wheel / popup, 0.1 in text entry. Wheel and popup ranges widen when a backfilled value falls outside them (e.g. a 15 kg child = 33 lb, age 0, 8 ft).
- Ranges: age 0–120 yr (whole years), height 30–250 cm, weight 1–500 kg (same bounds as the Patient Summary editor), factor 0.60–1.40 (slider span). An entry above range turns the box red; one below range simply isn't applied yet. Leaving a field whose entry wasn't applied restores the previous values with a brief red flash. Enter commits, Esc cancels, and a decimal comma (e.g. `70,5`) is accepted.

### Changed
- Weight factor shows 3 decimals when it isn't a whole 0.01 step (e.g. after solving it from Adj. kg).
- Changing feet or inches keeps the other's displayed value, so a rounded backfill (5′11.9″ shown as 6′0″ on the wheel) can't combine into a different height.
- Computed boxes keep the unit right after the number and still wrap it on narrow screens, as before.

---

## [1.8.0.0] - 2026-06-02

### Added
- **Sync to TCI Sim (sender).** New opt-in **Settings → Sync to TCI Sim** section that pushes de-identified demographics to a paired TCI Sim app. Only **age, sex, height, and weight** transfer (canonical metric: cm/kg); no names, MRNs, or dates leave the device.
  - **Pairing code**: a stable 6-character code (`[A-HJ-NP-Z2-9]`, excluding ambiguous `0 O 1 I`) is generated via `crypto.getRandomValues`, displayed in Settings, and persisted in `localStorage`. The user types it into TCI Sim → Settings → Sync. A **Regenerate** button (with confirmation) issues a new code, which un-pairs the previous connection.
  - **Auto-push**: when enabled, demographics are pushed transparently on every change, debounced (800 ms), via `POST {host}/api/sync` with `{ code, patient: { age, sex, heightCm, weightKg } }`. Pushes no-op until all four fields are valid and in range (age 1–120, height 30–250 cm, weight 0.5–300 kg), and offline/blocked errors are swallowed (the next change retries). Entries auto-expire server-side after 30 min; active editing keeps them fresh.
  - Endpoint host is a single `SYNC_ENDPOINT` constant in `index.html` — confirm it matches the live TCI Sim deployment, and add this app's origin to that deployment's `SYNC_ALLOWED_ORIGINS` env var so the CORS preflight succeeds.

---

## [1.7.3.0] - 2026-04-23

### Added
- **Patient Summary — inline metric editing.** The Patient Summary page in the reference panel now has editable fields for Age (yr), Weight (kg), Height (cm), and a Male / Female toggle. Values can be entered directly in metric (useful when patient info is already in SI units), and every reference page reflects the edited values immediately for what-if calculations.
- **Mismatch warning + Sync.** When the summary values differ from the main conversion page, a warning banner appears with a **Sync to main** button (writes the metric values back to the main page's lb / ft / in / birth year / sex — rounded to the nearest lb and inch) and a **Reset** button to discard edits. Unsynced overrides persist across close/reopen of the reference panel.

---

## [1.7.2.1] - 2026-04-23

### Fixed
- Reference page dots were being obscured by the iOS home indicator bar. Added `viewport-fit=cover` and `env(safe-area-inset-bottom)` padding so the dot strip sits above the home indicator on iPhone.

---

## [1.7.2.0] - 2026-04-23

### Added
- Reference page dots at the bottom of the reference panel now support **tap-and-slide**: drag a finger (or click-drag with mouse) along the dot strip to scrub quickly through pages. Tapping a single dot still jumps directly to it.

---

## [1.7.1.1] - 2026-04-14

### Added
- Glycopyrrolate NMB reversal ratio row: 0.2 mg glycopyrrolate per 1 mg neostigmine (per FDA label NDA 214919).
- New reference `web:glyco_fda` for the FDA label citation.

---

## [1.7.1.0] - 2026-04-14

### Added
- `occ_multi` compute engine now supports per-row weight basis (`wb: 'ibw'` or `wb: 'lbw'`) so NMB intubation doses use IBW and induction doses use LBW while other rows stay on TBW.

### Fixed / Changed
- **Atropine**: now includes peds min 0.1 mg / max 0.5 mg caps + pretreatment range + adult arrest dose.
- **Neostigmine**: 5 mg total cap now shown explicitly (per OCC card).
- **Glycopyrrolate**: split to adult fixed 0.2 mg IV vs peds 4-10 mcg/kg range.
- **Labetalol**: starting dose corrected 10-20 mg → **5-10 mg** IV (per OCC card). Also updated in OB Drugs cross-reference and OCC OB Emergencies protocol text.
- **Flumazenil**: replaced incorrect "0.7 mg/bolus" legacy value. Now shows adult 0.2 mg q1 min (max 1 mg) and peds 0.01 mg/kg (max 0.2 mg).
- **Pancuronium**: dose corrected 0.14 mg/kg → **0.08-0.12 mg/kg** IBW (OCC standard intubating range).
- **Midazolam**: expanded to show LBW-based induction dose + adult titrate + peds weight-based.
- **Rocuronium**: expanded to show intubation range (IBW) + RSI dose (IBW 1.2 mg/kg) + infusion.
- **Succinylcholine**: expanded IV 1-1.5 mg/kg range + IM 4 mg/kg.
- **Sugammadex**: expanded to all three tiers: moderate (2), deep (4), immediate (16) mg/kg.
- **Ketamine**: expanded to IV induction (LBW) + IM (4-6 mg/kg) + analgesia (0.2-0.8 mg/kg).
- **Fentanyl**: expanded to analgesia range + infusion.
- **Naloxone**: split to adult fixed (0.04-0.4 mg IV, max 10 mg) + peds weight-based + infusion. Peds display now in mcg for clarity.

---

## [1.7.0.1] - 2026-04-14

### Changed
- Reordered reference pages by clinical workflow:
  1. Airway / Fluids → 2. Antiemetics / Prophylaxis → 3. Induction / NMB → 4. Analgesia → 5. Cardiovascular → 6. Electrolytes → 7. Obstetric Drugs → 8. CPB / Derived Physiology → 9. Anesthetic Crisis / MH.
- OCC compendium reordered with topical references first, alphabetical drug list last:
  - Quick Reference, Emergencies, Neuraxial, OB Emergencies, Antibiotics, Local & Inhalational, then Medications A-E, F-N, O-V.
- Added `SECTION_ORDER` array in `ref-data.js` for maintainable ordering.

---

## [1.7.0.0] - 2026-04-14

### Added
- New page **Antiemetics / Prophylaxis** with PONV (Ondansetron, Dexamethasone, Prochlorperazine, Promethazine, Metoclopramide, Scopolamine) and Aspiration Prophylaxis (Sodium Citrate, Ranitidine, Metoclopramide) sections.
- New page **Obstetric Drugs** with Uterotonics (Oxytocin, Methylergonovine, Carboprost, Misoprostol), Hypertension/Eclampsia (Magnesium load + maintenance, Labetalol, Hydralazine), and Hemorrhage (TXA) sections.
- **Cardiovascular** restructured into 5 subsections: Vasopressors & Inotropes, Push-dose Pressors (NEW: Ephedrine, Phenylephrine, Metaraminol), Beta Blockers (NEW: Labetalol moved, Metoprolol moved, Esmolol new), Vasodilators / Antihypertensives (NEW: Hydralazine, Nitroglycerin, Nitroprusside moved), Antiarrhythmics (Adenosine moved here from Crisis).
- **Anesthetic Crisis / MH** gains Steroids & Anaphylaxis subsection (Hydrocortisone, Methylprednisolone, Dexamethasone, Diphenhydramine, Ranitidine, Albuterol).
- Magnesium added to Crisis (torsades, bronchospasm) and OB Drugs (eclampsia).

### Changed
- Item moves: Nitroprusside → Vasodilators; Labetalol & Metoprolol → Beta Blockers; Adenosine → Antiarrhythmics; Hydrocortisone → Steroids subsection.
- Total pages: 17 → 19 (+ Patient Summary = 20).

---

## [1.6.5.0] - 2026-04-14

### Added
- Age-based filtering of adult/peds dosing rows in `occ_multi`.
- Patient age <18 shows only pediatric dose rows.
- Patient age ≥18 shows only adult dose rows.
- When age is unknown, both rows display (fallback).
- Applied to 18 medications: Adenosine, Atropine, Diphenhydramine, Ephedrine, Epinephrine, Flumazenil, Glycopyrrolate, Hydrocortisone, Metoclopramide, Midazolam, Naloxone, Phenylephrine, and 6 antibiotics (Cefazolin, Amp-Sulbactam, Cefoxitin, Cefuroxime, Clindamycin, Metronidazole).

---

## [1.6.4.2] - 2026-04-14

### Changed
- Merged Malignant Hyperthermia and Anesthetic Crisis into single **"Anesthetic Crisis / MH"** page with section headers (Crisis Medications, Malignant Hyperthermia).
- 16 clinical pages + Patient Summary = 17 total.

---

## [1.6.4.1] - 2026-04-14

### Changed
- Split "Airway / Induction / NMB" into **"Airway / Fluids"** and **"Induction / NMB"**.
- Moved Blood & Fluids content (maintenance, fasting, mannitol, HS, blood products, EBV, ABL) into Airway / Fluids with section headers (Airway, Fluids, Blood Products, Blood Volume).
- Removed standalone "Resuscitation: Blood & Fluids" page.
- 17 clinical pages + Patient Summary = 18 total.

---

## [1.6.4.0] - 2026-04-14

### Changed
- Consolidated pages from 24 down to 18 (17 clinical + Patient Summary):
  - Airway + Induction Agents + NMBs + Antagonists + Anticholinergics → **Airway / Induction / NMB**
  - Local Anesthetics + Analgesics → **Analgesia**
  - Inotropes & Vasopressors + Antiarrhythmics → **Cardiovascular**
  - Hyperkalemia + Severe Hypokalemia → **Electrolytes**
- Each merged page uses in-page section headers (`hdr` calc type) to separate sub-topics.

---

## [1.6.3.2] - 2026-04-14

### Changed
- Merged 5 sections (Airway, Induction Agents, Neuromuscular Blockers, Antagonists, Anticholinergics) into single "Airway / Induction / NMB" page with section headers.
- Added `hdr` calc type for in-page section headers (Airway, Induction, Neuromuscular Blockade, Reversal, Anticholinergics).
- Reduces total page count from 24 to 20.

---

## [1.6.3.1] - 2026-04-14

### Fixed
- Long text values (fixed-dose and procedural items like Hyperventilation, Dextrose + Insulin) now render at 11px/500 weight instead of 13px/600, preventing oversized wrapped text blocks.

---

## [1.6.3.0] - 2026-04-14

### Changed
- **All 194 items now validated (100%).** Final 9 partially_verified items researched and resolved:
  - Morphine: updated to 0.1-0.15 mg/kg range per StatPearls (NBK526115).
  - Oxycodone: confirmed 0.1 mg/kg IV per PMC5369887.
  - Meperidine: updated to 0.5-1 mg/kg range per StatPearls (NBK470362). Added normeperidine warning.
  - Diclofenac: **changed from 1 mg/kg (oral dose) to 37.5 mg IV fixed** per StatPearls (NBK557879).
  - Dipyrone: updated to 10-20 mg/kg range per PMC6540653. Added agranulocytosis note.
  - Tramadol: updated to 1-2 mg/kg range per PubMed 12514150.
  - Digoxin: **replaced concentration-rate format with standard 8-12 mcg/kg loading** per StatPearls (NBK556025).
  - Insulin: **replaced glucose-band lookup with ADA perioperative protocol** (target 140-180, correctional SC q2h or IV infusion) per StatPearls (NBK540965).
  - Sono gastric volume: Perlas formula confirmed by PMC9159396 validation study.
- 9 new web reference sources added to WEB_REFS.

---

## [1.6.2.0] - 2026-04-14

### Removed
- Vital Signs section (unresolved — content was never visible in screenshots).
- Delta Hct and Target Hct unresolved placeholders from CPB section.

### Changed
- Validated 24 previously partially_verified/issue items using OCC card and existing sources:
  - Airway: ETT and LMA promoted via OCC card.
  - Local Anesthetics: lidocaine/bupivacaine updated to max toxic dose format (4.5/7 and 2.5/3 mg/kg); intralipid bolus corrected to 1.5 ml/kg per ASRA LAST.
  - Ketorolac promoted via OCC card.
  - Vasopressin dose corrected from 0.1 to 0.04 U/min (OCC standard range).
  - Nitroprusside promoted (OCC confirms 0.5-2 mcg/kg/min; original app error corrected).
  - Amiodarone AF promoted via OCC card.
  - Ca gluconate, hyperventilation promoted.
  - MH: associated conditions, contraindicated drugs, dantrolene ICU (interval corrected q4-8h → q4-6h) promoted.
  - Dextrose, cardioversion, defibrillation promoted.
  - Mannitol, HS 7.5%, PRBC, plateletpheresis promoted.
- Status: 185/194 validated (95.4%), 9 partially_verified remaining.

---

## [1.6.1.0] - 2026-04-14

### Changed
- Converted ~20 remaining OCC fixed-dose items to weight-computed where they have mg/kg or mcg/kg dosing:
  - Meds A-E: adenosine (peds), atracurium (+ infusion), cisatracurium (+ infusion), diphenhydramine (peds), ephedrine (peds), epinephrine (peds + infusion)
  - Meds F-N: flumazenil (peds), glycopyrrolate (peds), hydrocortisone (peds), metoclopramide (peds), midazolam (adult + peds), naloxone (peds + infusion), nitroglycerin (infusion), nitroprusside (infusion)
  - Meds O-V: phenylephrine (infusion + peds), vecuronium (+ infusion)
  - Antibiotics: cefazolin, ampicillin-sulbactam, cefoxitin, cefuroxime, clindamycin, metronidazole (all peds doses)
- All items now show computed values with "(based on XX kg)" label.

---

## [1.6.0.5] - 2026-04-14

### Fixed
- Full audit of all computed values — all formulas verified correct for 70 kg reference patient.
- Esmolol infusion: now displays in mg/min (was mcg/min — 3500-21000 mcg/min → 3.5-21 mg/min).
- Propofol infusion: now displays in mg/min (was mcg/min — 1750-14000 mcg/min → 1.8-14 mg/min).
- Milrinone load: now displays in mg (was mcg — 3500 mcg → 3.5 mg). Infusion stays mcg/min (standard).

---

## [1.6.0.4] - 2026-04-14

### Fixed
- Propofol infusion: was using mg/kg factors (1.5-12) instead of mcg/kg/min (25-200). Now correctly computes mcg/min.
- Esmolol infusion: same error, was pre-multiplied. Now uses 50-300 mcg/kg/min factors.
- Milrinone infusion: was pre-multiplied (22.5-45). Now uses 0.375-0.75 mcg/kg/min factors.

---

## [1.6.0.3] - 2026-04-14

### Changed
- New `occ_multi` calc type: items with multiple dose contexts (bolus, infusion, max toxic, IM, etc.) now compute ALL values on separate lines.
- Converted 13 OCC medications to multi-line: lidocaine (bolus + infusion + max toxic), fentanyl (analgesia + infusion), ketamine (IV + IM + analgesia), dexmedetomidine (load + infusion), esmolol (load + infusion), amiodarone (arrest + rhythm + infusion), atropine (dose + pretreatment + arrest), rocuronium (intubation + RSI), succinylcholine (IV + IM), sugammadex (moderate + deep + immediate), propofol (induction + infusion), milrinone (load + infusion), neostigmine (max + range).
- Detail popup shows original OCC card text for all computed items.

---

## [1.6.0.2] - 2026-04-14

### Changed
- Weight basis moved from value to label: items now show "Atropine (70.3 kg)" on the left with clean value on the right.
- All weight-computed items (ws, wr, wc, cr, maint, fasting, ebv, abl, bsa, co, crcl, IBW, LBW, OCC types, etc.) now include `wt` field.
- IBW/LBW items show weight type: "(IBW 65.9 kg)" or "(LBW 55.3 kg)".
- ETT shows "(170 cm)" since it's height-based.
- Local anesthetic toxic doses (`occ_max`) now display multiple lines: plain and with-epi on separate rows.
- Values containing newlines render as `<br>` in the list view.
- Fixed ABL formula to use 70 ml/kg (was still using 75 internally).

---

## [1.6.0.1] - 2026-04-14

### Changed
- OCC compendium medications now precalculate weight-based doses from patient demographics.
- Computed values display as "XX mg (based on YY kg)"; detail popup shows original card formula.
- New calc types: `occ_ws` (single), `occ_wr` (range), `occ_wc` (capped), `occ_max` (toxic dose plain/epi).
- Converted ~30 OCC medication items from fixed text to dynamic computation.
- Local anesthetic toxic doses now show max dose for current patient weight.
- Intralipid LAST bolus computed from weight.
- Gentamicin and vancomycin prophylaxis doses computed from weight.

---

## [1.6.0.0] - 2026-04-13

### Added
- **OpenCriticalCare Pocket Anesthesia Reference Card v4.212** as validated primary source.
- 9 new compendium pages mirroring the OCC card content:
  - OCC: Quick Reference (NPO guidelines, EBV by age, ABL, 4/2/1, drug concentration calcs)
  - OCC: Emergencies (high spinal, hyperkalemia treatment, anaphylaxis protocol)
  - OCC: Medications A-E (adenosine through etomidate, 14 drugs)
  - OCC: Medications F-N (fentanyl through nitroprusside, 22 drugs)
  - OCC: Medications O-V (ondansetron through vecuronium, 15 drugs)
  - OCC: Neuraxial (contraindications, spinal agents, epidural settings)
  - OCC: OB Emergencies (C-section GA, pre-eclampsia/MgSO4, PPH uterotonics)
  - OCC: Antibiotics (9 surgical prophylaxis agents with peds/adult doses and redose intervals)
  - OCC: Local & Inhalational (6 local anesthetic toxic doses, 4 inhalational MAC by age, LAST treatment)

### Changed
- EBV updated from 75 to **70 ml/kg** for adults (per OCC card).
- Furosemide (hyperkalemia) updated from 20-40 to **40-80 mg IV** (per OCC card).
- Promoted to validated (confirmed by OCC card): atropine, glycopyrrolate, Ca chloride, kayexalate, furosemide, adrenaline, hydrocortisone, dantrolene initial.

---

## [1.5.3.3] - 2026-04-13

### Fixed
- Reference values always right-justified via `margin-left: auto` wrapper, even when wrapping to second line.

---

## [1.5.3.2] - 2026-04-13

### Fixed
- Reference list items now wrap value to second line instead of clipping off-screen.
- Normalized font sizes: label and value both 13px (was 14/15px mismatch).
- Long procedural text (MH actions, intralipid) no longer overflows horizontally.

---

## [1.5.3.1] - 2026-04-13

### Fixed
- Sex toggle moved into Age card header to save vertical space.
- Tightened header, card header, card body, and main padding to reduce overall vertical footprint.

---

## [1.5.3.0] - 2026-04-13

### Added
- Sex (M/F) toggle in the Age card for sex-specific derived weight formulas.
- Sex persisted with other settings when "Remember values" is enabled.

### Changed
- IBW (Devine): now uses 45.5 base for female, 50 for male.
- LBW (James): now uses female coefficients (1.07, 148) vs male (1.1, 128).
- Cockcroft-Gault CrCl: applies 0.85 multiplier for female patients.
- Patient Summary shows sex-specific formula text for IBW and LBW.
- All IBW/LBW-dependent drug doses (NMBs, induction agents, tidal volume) update when sex is toggled.

---

## [1.5.2.0] - 2026-04-13

### Added
- 5 new clinical sections from deliverable v1.2: Vital Signs, Airway (ETT, LMA, tidal volume), Induction Agents (propofol, ketamine, thiopental, etomidate, midazolam), Neuromuscular Blockers (vecuronium, rocuronium, pancuronium, cisatracurium, atracurium, succinylcholine), Antagonists (neostigmine, sugammadex, naloxone, flumazenil).
- IBW (Devine formula) and LBW (James formula) derived weight calculations.
- IBW/LBW-specific dosing: NMBs use IBW, induction agents use LBW, succinylcholine uses TBW.
- IBW and LBW displayed on Patient Summary page under "Derived Weights" section.
- 14 new web reference sources for the added sections.

---

## [1.5.1.0] - 2026-04-13

### Added
- `ref-data.js` — Clinical reference data and computation engine, separated from `index.html` for auditability.
  - 10 clinical sections: Anticholinergics, Local Anesthetics, Analgesics, Inotropes & Vasopressors, Antiarrhythmics, Hyperkalemia, Severe Hypokalemia, Malignant Hyperthermia, Anesthetic Crisis, Resuscitation (Blood & Fluids), CPB / Derived Physiology.
  - Dynamic dose/rate computation from patient demographics.
  - Web reference lookup table for source citations.
  - Verification status system: validated, partially_verified, screen_confirmed, issue, unresolved.
- Status indicator dots on reference list items (color-coded by verification level).
- Status badge in detail popup showing verification level for each item.
- Nitroprusside arithmetic corrected (original screen showed 2.1 ml/h; formula gives 4.2 ml/h for 70 kg — flagged as "Known Issue").
- Unresolved items (Delta Hct, Target Hct) shown as placeholders.

### Changed
- Reference module pages now generated dynamically from `REF_SECTIONS` data in `ref-data.js`.
- Service worker caches `ref-data.js` as a static asset.

---

## [1.5.0.0] - 2026-04-13

### Added
- **Clinical Reference Module** — full-screen overlay accessible via REFERENCE button at the bottom of the main screen.
  - Multi-page swipeable interface with horizontal touch/mouse drag navigation.
  - Page navigator dropdown (tap header title to see all pages and jump directly).
  - Dot indicators showing current page position.
  - Tappable list items with detail popups showing calculation formula, clinical notes, and source references.
  - "Patient Summary" page displaying computed demographics (age, weight, height, BMI) with verified source citations.
  - Placeholder "Clinical References" page (framework ready for data population from verified sources).
- `getDemographics()` helper function centralizing computed patient values for module consumption.
- `renderRefItem()` shared utility for building tappable reference list items with detail popup integration.

---

## [1.4.5.0] - 2026-04-13

### Added
- `CLAUDE.md` — Development guidelines, architecture notes, and conventions for AI-assisted development.
- `REFERENCES.md` — Verified medical and scientific source citations for all data used in the app.
- `CHANGELOG.md` — This file; version history tracking.
- Adopted W.x.y.z versioning scheme.

### Changed
- Synchronized version string across `index.html` header and `sw.js` cache key.

---

## [1.4.4] - Prior history

### Summary of pre-changelog features
- Imperial to metric conversion (weight: lb to kg, height: ft/in to cm/m).
- BMI calculation and classification (WHO categories).
- Age estimation from birth year.
- Weight factor adjustment slider (0.6x – 1.4x).
- Three input modes: scroll wheel (drum picker), popup select, text entry.
- Service worker for offline PWA capability.
- Optional data persistence via localStorage.
- Configurable drum inertia for wheel input mode.
- Unique device counter via Abacus API.
