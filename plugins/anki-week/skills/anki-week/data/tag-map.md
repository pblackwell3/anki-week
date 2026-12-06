# anki-week — Tag Map (course vocabulary → AnKing leaf tags)

The skill's growing brain. Each row maps something you'd say (a lecture topic or resource ref)
to one or more AnKing Step Deck **concept-leaf** tags. New confirmed mappings get appended at
Stage 5, so repeat topics resolve instantly. All tags are under `#AK_Step1_v12::`.

**Format:** `topic / ref  →  leaf tag(s)`  (omit the `#AK_Step1_v12::` prefix; the skill adds it)

## ⚠️ Altitude lesson (verified): `^Systems` is COARSER than resource trees
At the `^Systems` altitude, heart sounds **and** murmurs are bundled into a single
`^Systems::Cardio::HeartSounds` leaf (31 cards). The finer sounds-vs-murmurs split only
exists in the **resource trees** (e.g. B&B `…Cardiac_Auscultation::01_Heart_Murmurs` vs
`::02_Heart_Sounds`). So: use `^Systems` leaves for "one lecture ≈ one concept cluster";
drop to a **resource leaf** when a lecture is narrower than the Systems leaf.

## 🧭 Block → `^Systems` node  (the system-gate lookup)

`config.md`'s `current_block` is a course-block name; the gate needs the **real `^Systems` child node**
in this collection. Confirm each row the first time you build in that block — `tag_list` filtered by
the `#AK_Step1_v12::^Systems::` prefix (or the Anki browser tag tree) — and correct anything that
doesn't match. **Only `Cardio` is verified so far**; the rest are the expected names, unverified.

| `current_block` | `^Systems` node | Status |
|---|---|---|
| `Cardio` | `^Systems::Cardio` | ✅ verified (HeartSounds leaf, 31 cards) |
| `MSK` | `^Systems::MSK` | ⬜ verify on first MSK build |
| `Endo` | `^Systems::Endo` | ⬜ |
| `GI` | `^Systems::GI` | ⬜ |
| `Renal` | `^Systems::Renal` | ⬜ |
| `Pulm` | `^Systems::Pulm` | ⬜ |
| `Neuro` | `^Systems::Neuro` | ⬜ |
| `Psych` | `^Systems::Psych` | ⬜ |
| `Repro` | `^Systems::Repro` | ⬜ |
| `Heme_Onc` | `^Systems::Heme_Onc` | ⬜ |
| `Derm` | `^Systems::Derm` | ⬜ |
| **`General`** | *(no node — system-agnostic only)* | ✅ by definition. A foundations block (biochem, genetics, general path/immuno, intro micro) has **no** body system: core = cards with no organ-system home. **The M1 IM course is `General`.** |

> A card carrying **several** `^Systems` nodes is core if **any** of them matches the block.
> A card carrying **none** falls through to its resource chapter, then to system-agnostic.

## 🏷️ Topic catalog  (the primary targeting index — `config.md` → `topic_root` = `#AK_Library`)

Every AnKing card carries a topic tag `#AK_Library::<NN_Subject_or_System>::<Discipline>::<Topic>::…`
— a **top-level** tree (not under `#AK_Step1_v12`), ~8,860 nodes, shared by Step 1 and Step 2 notes
(add `-tag:#AK_Other::Only_Step_2` for Step-1 scope). Stage 0 enumerates a block's topics **once**
(`tag_list`, filtered locally by prefix) and caches them here with note counts, so Stage 1 matches
slide concepts against a known menu instead of searching blind.

### Block → topic system node  (verified against a live collection 2026-12-06)

The **second segment** is the card's home system — this is what the 🧭 gate reads.

| `current_block` | `#AK_Library` node(s) | Topic nodes |
|---|---|---|
| **`General`** (system-agnostic) | `01_Biochemistry` · `02_Immunology` · `03_Microbiology` · `04_Pathology` · `05_Pharmacology` · `06_Public_Health` | 485 · 149 · 1,088 · 260 · 1,421 · 145 |
| `Cardio` | `07_Cardiovascular` | 509 |
| `GI` | `08_Gastrointestinal` | 658 |
| `Pulm` | `09_Respiratory` | 434 |
| `Renal` | `10_Genitourinary` | 455 |
| `Heme_Onc` | `11_Hematology_and_Oncology` | 349 |
| `MSK` | `12_Musculoskeletal` | 296 |
| `Neuro` | `13_Neurology` (+ `14_Ophthalmology` if the block includes eye) | 827 (+126) |
| `Psych` | `15_Psychiatry` | 346 |
| `Endo` | `16_Endocrine` | 291 |
| `Repro` | `17_Reproduction_and_Development` · `18_Obstetrics_and_Gynecology` | 124 · 662 |
| `Derm` | `19_Dermatology` | 198 |
| — | `20_Surgery` (36) · `21_Formulas` (1) | clinical / reference — treat as foreign-system unless the slides teach them |

> The general-subject nodes (`01`–`06`) are **system-agnostic** = always core when the slides name the
> concept. Organ-specific pharm/micro/path also appear *inside* each system node (e.g.
> `07_Cardiovascular::05_Pharmacology`), which is what lets the gate tell "β-blocker mechanism"
> (`05_Pharmacology`) from "β-blocker choice in heart failure" (`07_Cardiovascular`).

### Topic rows

**Format:** `block | topic node (omit `#AK_Library::`) | notes (Step 1) | concepts it has served`

| Block | Topic node | Notes | Concepts served |
|---|---|---|---|
| Cardio | `07_Cardiovascular::03_Physiology::01_Cardiac_Physics::06_Pressure_Volume_Loops_and_Cardiac_Cycle::02_Heart_Sounds` | 17 | S1 = AV closure · S2 = semilunar closure (FHDM75) |
| Cardio | `07_Cardiovascular::03_Physiology::02_Heart_Sounds::01_Auscultation_of_the_Heart::01_Audio_Recordings_of_Heart_Sounds` | 23 | audio recognition (Michigan library) (FHDM75) |
| Cardio | `…::01_Auscultation_of_the_Heart::02_Locations_for_Auscultation` | 17 | auscultation sites (FHDM75) |
| Cardio | `…::01_Auscultation_of_the_Heart::03_Splitting_of_S2` (+ `::Physiologic` 5 · `::Wide` 1 · `::Fixed` 3 · `::Paradoxical` 3) | 12 | S2 splitting ×4 (FHDM75). ⚠️ wide splitting is thin — 1 card for 3 causes |
| Cardio | `…::01_Auscultation_of_the_Heart::04_Heart_Sounds_S3_and_S4` | 15 | S3 / S4 (FHDM75) |
| Cardio | `…::01_Auscultation_of_the_Heart::05_Heart_Sound_Maneuvers` | 19 | **not FHDM75** — murmur maneuvers; exclude unless taught |
| Cardio | `07_Cardiovascular::03_Physiology::02_Heart_Sounds::02_Heart_Murmurs` | 133 | **not FHDM75** — murmurs lecture |
| Cardio | `07_Cardiovascular::04_Pathology::01_Cardiac_Pathologies::01_Congenital_Heart_Diseases::02_Left_Right_Shunt::02_Atrial_Septal_Defect` | — | bridge for FHDM75: "ASD → wide, fixed split S2" |

> Enumerate on the first build in each block; refresh if AnKing restructures the tree (then update
> `topic_root` in config). A topic over `leaf_size_hint` is a net, not a deck — intersect it.
> `tag:X` matches X's children too, so a parent node (e.g. `01_Auscultation_of_the_Heart`) silently
> includes `05_Heart_Sound_Maneuvers`: name the children you want.

## 🧲 Cross-system attractors  (gate these hard)

Concepts that are **mechanisms taught in one block but carded under every system that has a disease
using them.** They pass the entity intersection everywhere, so they are exactly where cross-system
bleed comes from — the Stage-2b gate is **mandatory** on these, and Stage 3 must show their split.

| Attractor | Home teaching | Bleeds in from | Watch for |
|---|---|---|---|
| **Hypersensitivity types I–IV** | general immuno | **Endo (DM1)** · GI (celiac) · Derm (contact dermatitis) · ID (TB/PPD) · MSK (RA) · Heme (transfusion rxn) | **the founding case:** Type IV in an MSK week pulling DM1 autoantibodies/DKA/insulin. Bridge card = *"DM1 is which type?"*; deferred = everything else about DM1. |
| Inflammation / mediators | general path | every system's acute disease | organ-specific presentations riding in on "acute inflammation" |
| Apoptosis / necrosis | general path | Cardio (MI), Neuro (stroke), Heme | infarct-specific depth |
| Autoimmunity / HLA associations | general immuno | MSK · Endo · GI · Neuro | whole-disease workups behind one HLA card |
| Granulomas | general path | Pulm (TB/sarcoid) · GI (Crohn) | full TB or Crohn management |
| Amyloid | general path | Cardio · Renal · Neuro | organ-specific amyloidosis workup |
| Cell signaling / 2nd messengers | general physio | **Endo (insulin, GPCR hormones)** · Cardio | hormone-axis pathology behind an RTK card |
| **Adrenergic / cholinergic receptors** (α1 α2 β1 β2, M/N) | basic pharm + autonomic physio | **Cardio** (HF, antiarrhythmics, HTN) · **Pulm** (asthma/COPD regimens) · Renal · GI · Ophtho | ⚖️ **breadth vs depth.** The **tissue map** (β1 heart · β2 lung · α1 vessels) is the concept — core whenever the slides teach the table, lung and heart rows included. What defers is the *therapeutics* in those organs (asthma step-therapy, β-blocker selection in HF). In a block that only **uses** one row — MSK noting β2-agonist tremor — only that row is core and the cross-body map defers. |
| Collagen / ECM | biochem | MSK · Derm · Cardio (aortic) | Ehlers-Danlos/Marfan depth |
| Cytokines | general immuno | every system | disease-specific cytokine cards |
| Vitamin & mineral deficiencies | biochem | GI · Heme · Neuro · Derm | full deficiency-syndrome workups |
| Inheritance patterns | genetics | every system's genetic disease | whole disease profiles behind a pedigree card |
| Edema / Starling forces | physio | Cardio (CHF) · Renal · Hepatic | CHF/cirrhosis management |

> Append a row whenever an entity turns out to pull from ≥2 foreign systems in a build — that is the
> signal that it's an attractor, and the next run will gate it before it overpulls.
>
> ⚖️ **An attractor row is not a block-list.** It says *gate this carefully*, never *cut it*. For every
> attractor the shared mechanism and its distribution stay core; only the other systems' disease depth
> defers — and how much of the distribution counts as "the concept" is set by what the slides taught.

## Seed: Cardio (verified against the live collection 2026-06-20)

| Topic / resource ref | Leaf tag(s) | Notes |
|---|---|---|
| heart sounds + murmurs (one lecture) | `^Systems::Cardio::HeartSounds` | **verified 31 cards.** Bundles sounds + murmurs. |
| murmurs only | `#B&B::06_Cardio::05_Cardiac_Auscultation::01_Heart_Murmurs` | resource leaf; use when sounds & murmurs are separate lectures |
| heart sounds only | `#B&B::06_Cardio::05_Cardiac_Auscultation::02_Heart_Sounds` | resource leaf counterpart |
| cardiac cycle | `#Bootcamp::Cardiology::09_Cardiac_Cycle` · `#SketchyPhysiology::03_Cardiovascular_Physiology::04_Cardiac_Cycle::01_Cardiac_Cycle` | no single `^Systems` leaf; anchor via resource trees |
| auscultation (First Aid frame) | `#FirstAid::07_Cardiovascular::03_Physiology::10_Auscultation_of_the_heart` | FA leaf for the heart-sounds lecture |

> The full set of `^Systems::Cardio::*` child leaves (1,733 cards total) was NOT enumerated —
> sequential note sampling clusters by topic and is biased. Enumerate properly at first real run
> (Anki browser tag tree, or `tag_list` filtered by the `^Systems::Cardio::` prefix).

## How to grow this
- At Stage 5, append every topic→leaf pair the user approved this week.
- Prefer **leaf** tags (one-lecture-sized). Pick the altitude that matches lecture granularity:
  `^Systems` leaf for a broad lecture, resource leaf for a narrow one.
- When a topic legitimately spans two systems, list both leaves on separate rows.
- Note each leaf's **home system** when it isn't obvious from the tag — the system gate reads it, and a
  resource leaf (`#FirstAid::09_Endocrine::…`) is what tells the gate a card is Endo when the card
  carries no `^Systems` tag.
- Add an attractor row (above) for any entity that pulled cards from ≥2 foreign systems this run.

<!-- New mappings appended below this line -->

## M1 · (IM) Intro to Med — confirmed mappings (high-yield only)
| Lecture | Leaf tag | HY cards |
|---|---|---|
| IM20 Acute Inflammation | `#Pathoma::02_Inflammation::01_Acute_Inflammation` | 60 notes / 84 cards |

> Note: Pathoma chapter tags are precise — `#Pathoma::02_Inflammation::01_Acute_Inflammation` is the clean acute leaf. Chronic inflammation = the sibling `02_*Chronic*` leaf; cellular injury = `#Pathoma::01*`. Immuno intro = `#FirstAid::02_Immunology::*` minus hypersensitivity/immunodef/immunosupp/transplant.

## Inflammation — B&B leaves (confirmed 2026-07-01, card-sampled)
All under `#B&B::18_Pathology::01_General::`. HY = 1+2 note counts.

| Lecture / topic | B&B leaf | HY | Notes |
|---|---|---|---|
| Acute Inflammation (IM20) | `06_Inflammation_Principles` | 49 | mediators, 5 cardinal signs, vascular/cellular events, acute-phase reactants. A few cardio-physiology tangents live in `::Extra` (Starling/capillary — trim). |
| Acute **and** Chronic (IM20+IM21) | `07_Acute_and_Chronic_Inflammation` | 20 | **B&B bundles acute+chronic here — no separate acute/chronic leaves.** Serves both lectures → can't per-lecture split from B&B; use Pathoma `02_Inflammation::01/02` if a split is required. |
| Chronic — granuloma (IM21) | `08_Granulomatous_Inflammation` | 22 | granuloma formation (IL-12/IFN-γ), caseating/noncaseating; some specific-disease cards (sarcoid/TB/Crohn) = trim to recognition at intro depth. |
| ❌ NOT these lectures | `05_Necrosis` | (33) | necrosis *types* = Pathoma **Ch1 Cell Injury** = IM19. Lectures only touch caseous-necrosis-in-granulomas (covered by `08`). |
| ❌ NOT these lectures | `09_Wound_Healing_and_Scar` | (15) | own topic; padded w/ Vit-C/collagen biochem + bevacizumab pharm. |

> **Best-overlap inflammation set = `06`+`07`+`08`** (dedup 89 notes @1+2 / 53 @tier-1 / 144 all-tier). Built as combined deck `Inflammation (B&B · High-Yield)` on 2026-07-01.

## M1-W02 · (IM) Intro to Med Week 2 (confirmed 2026-07-03, card-sampled)
Neoplasia + genetics + molecular bio + biochem/metabolism. Tier noted per row; genetics IM25–31 built from objectives (no slides yet → decks 🚧).

| Lecture / topic | Leaf tag(s) | Tier | Notes |
|---|---|---|---|
| IM23-24 Neoplasia | `#Pathoma::03_Neoplasia::01_Neoplasia` + `#FirstAid::04_Pathology::03_Neoplasia::08_Oncogenes` | 1+2 | Full Pathoma Ch3 (158) / FA Neoplasia (202) are too big — use these two sub-leaves. Custom: 8 hallmarks list, dysplasia→CIS sequence, -oma/-carcinoma/-sarcoma naming, spread routes. |
| IM25-26 Cytogenetics/Karyotyping | `#B&B::11_Genetics::01_Genetic_Concepts::03_Meiosis` | 1+2 | Karyotype **procedure + ISCN nomenclature + multifactorial/threshold** have NO AnKing card → custom. Keep trisomy/aneuploidy leaves for IM27 (collision). |
| IM27 Aneuploidy syndromes | `#B&B::11_Genetics::02_Genetic_Disorders::01_Down_Syndrome` · `::06_Turner_and_Klinefelter_Syndromes` · `#FirstAid::01_Biochem::04_Genetics::15_Autosomal_trisomies` · `::17_Robertsonian_translocation` | 1+2 | AnKing's strongest genetics area. Robertsonian leaf's cards get captured by Meiosis (IM25-26) → 0 actionable here. Custom: Edwards/Patau feature lists. |
| IM28 Epigenetics/Imprinting | `#B&B::11_Genetics::01_Genetic_Concepts::06_Imprinting` · `#FirstAid::01_Biochem::04_Genetics::04_Disorders_of_imprinting` | 1+2 | **Already unsuspended in W01 IM09** (~10/11) → tag-only, no filtered deck. Custom: heterodisomy vs isodisomy; PWS vs Angelman parent-of-origin. |
| IM29 Transcription | `#B&B::07_Cell_Bio::01_Molecular::04_Transcription` | 1+2 | Custom: central dogma, mRNA processing (cap/polyA/splice). |
| IM30 Translation + PTM | `#B&B::07_Cell_Bio::01_Molecular::05_Translation` · `::02_DNA_Mutations` · `#FirstAid::01_Biochem::01_Molecular::05_Genetic_code_features` | 1+2 (genetic-code **all-tier** — small/foundational) | Custom: genetic-code features, PTM list. |
| IM31 Amino Acids & Protein Structure | `#FirstAid::01_Biochem::02_Cellular::12_Collagen` (+ prion) | 1+2 | **Custom-heavy** — the 20-AA table, 1°–4° structure hierarchy, α-helix/β-sheet, sickle cell all have NO AnKing leaf (B&B `04_Biochem::03_Amino_Acids` = AA **metabolism**, not structure). |
| IM32 Biomolecules (carbs/lipids) | — (0 AnKing) | — | AnKing carbs/lipids are all metabolism/disease, none structural → **custom-only**: aldose/ketose, reducing sugars, complex-carb taxonomy, 3 lipid classes. |
| IM33-34 Cell Signaling | `#B&B::09_Endocrinology::05_Other::06_Signaling_Pathways` | **tier-1 only** | Broad hormone-signaling leaf; tier-1 keeps the true 2nd-messenger/GPCR/RTK cards and drops steroid-synthesis tangents. Custom: autocrine/paracrine/endocrine, transduction components, receptor-class taxonomy. |
| IM35 Lysosomal Storage Diseases | `#B&B::04_Biochem::06_Other::01_Lysosomal_Storage_Diseases` (tier-1) · `#FirstAid::01_Biochem::02_Cellular::04_Cell_trafficking` (I-cell) | tier-1 (+I-cell 1+2) | I-cell disease lives under Cell_trafficking, NOT the LSD leaf. Custom: common LSD features, 3 classes. |
| IM36-37 Metabolic States (Fed/Fasting/Starvation) | `#B&B::04_Biochem::02_Metabolism::13_Exercise_and_Starvation` · `::10_Fatty_Acids` · `::04_Glycogen` | **tier-1 only, deduped** | These 3 leaves overlap heavily w/ each other + IM38/IM39. Assign all to IM36-37; IM38 does NOT re-pull. Custom: state overview, malonyl-CoA role. |
| IM38 Enzyme Regulation | — (shares IM36-37 leaves → custom-only) | — | Concept scaffolding (3 modes, induction/repression, compartmentation, zymogen) has no clean AnKing leaf → **custom-only** to avoid duplicating IM36-37 cards. |
| IM39 Enzyme & Receptor Kinetics | `#B&B::02_Basic_Pharmacology::01_General::01_Enzymes` · `::02_Enzyme_Inhibitors` · `#B&B::04_Biochem::02_Metabolism::12_Ethanol_Metabolism` | 1+2 | Km/Vmax, competitive/noncompetitive/uncompetitive, ethanol↔fomepizole antidote. Custom: 6 EC classes; enzyme-vs-receptor (Km↔EC50, Vmax↔Emax) parallels. |

> Genetics IM25–31 mappings are **objective-derived (no slides posted)** — reconcile against Forbes/Dash/Muthu/Liu slides when they drop; decks carry 🚧 until then.

## 🦠 MICROBIOLOGY — Sketchy is the backbone (hard rule, set 2026-08-05)

**Micro does NOT resolve through B&B.** AnKing tags micro **organism-by-organism** — Sketchy's shape.
B&B's Infectious-Disease chapter follows the video curriculum and under-tags individual bugs, so
leading with it yields a near-empty build. Rung 0 for any micro concept:

| Lens | Tag root | Status |
|---|---|---|
| **Primary** | `#SketchyMicro::…` | Root **verified**; child leaves **NOT yet enumerated** — do it on the first micro run (`tag_list`, filtered by prefix) and append the organism→leaf rows below. |
| **Co-lens** | `#FirstAid::03_Microbiology::…` | **Verified in use** — the whole IM17 build ran on it (see rows below). Pull alongside Sketchy, don't wait for the gap pass. |
| Supplement only | `#B&B::…Infectious_Disease` | Demoted to rung 1–2 for micro lectures. |

**Trigger:** named organism (genus/species) · Gram stain / morphology / arrangement · virulence factors
or toxins · culture & lab ID (catalase, coagulase, hemolysis, oxidase) · antimicrobial spectrum.

### Confirmed FA micro leaves (from the IM17 Normal Flora build)

| Topic / organism | Leaf tag (under `#FirstAid::03_Microbiology::`) | Notes |
|---|---|---|
| Normal flora by body site | `06_Systems::01_Normal_microbiota:_dominant` | all-tier (foundational) |
| *Streptococcus agalactiae* (GBS) | `09_Streptococcus_agalactiae` | ⚠️ a later audit **cut 20 cards** of GBS clinical depth (CAMP test, neonatal disease, penicillin tx) the intro lecture never taught — depth-match. |
| Coxsackievirus | `05_Virology::10_Picornavirus::*Coxsackievirus` | |
| *Streptococcus pyogenes* (GAS) | `…Streptococcus_pyogenes` | ⚠️ **46 cards — deliberately HELD** for a single pharyngitis mention. The organism-depth guardrail in action. |

> **⚠️ Organism-depth guardrail.** Organism the lecture **teaches** → take its leaf. Organism merely
> **name-dropped** → **one recognition card**, never the whole leaf. Micro leaves are large and
> clinically deep; this is where a micro deck bloats.

<!-- Sketchy micro organism→leaf mappings appended below as they're confirmed -->

