# Patternwork Portrait Model Specification

## Purpose

The portrait model is the intermediate representation between raw assessment evidence and any user-facing report.

It exists to prevent section-filling behavior.

The portrait model is **not**:
- a report draft
- a section summary object
- a narrative interpretation
- a therapeutic formulation
- a biography
- a character sketch

The portrait model **is**:
- a structured internal image of the person's regulatory world
- a constrained synthesis of what the evidence supports
- the source object from which report planning and report writing proceed
- the place where recognition anchors are formed before prose begins

The portrait model must make it possible for later stages to write from understanding rather than from template pressure.

---

## Core Rule

The portrait model must represent the person as a **patterned regulatory system** rather than as a set of report sections to fill.

It must preserve:
- dominant architecture
- contextual specialization
- state movement
- body-level patterning
- contradictions
- evidence boundaries
- recognition-rich phrasing candidates

It must not resolve tensions that the evidence leaves open.

---

## Design Goals

1. **Understanding before prose**
   The portrait must capture the system clearly enough that later prose emerges from it rather than from report scaffolding.

2. **Recognition over explanation**
   The portrait should privilege structures that help the person recognize their own internal movement.

3. **Evidence traceability**
   Every meaningful element in the portrait must be attributable to observed pattern data.

4. **Ambiguity preservation**
   Contradictions and unresolved alternatives must remain explicit where the evidence does not decide.

5. **Non-report-shaped representation**
   The object must not mirror Report 1/2/3 section headings.

---

## Input Sources

The portrait model may synthesize from:
- handoff object
- evidence extraction object
- planning-layer decisions about claim permissions
- signal quality metadata

It must not add information from:
- generic psychology knowledge used as filler
- assumed developmental history
- attachment typing
- parts-personification
- imagined emotional backstory

---

## Portrait Structure

### 1. Identity and Provenance

These fields identify what the portrait was built from.

- `portrait_id`
- `source_assessment_id`
- `source_version`
- `generated_at`
- `generator_stage`
- `input_objects`

This layer is administrative, not interpretive.

---

### 2. Signal Envelope

This layer defines how much the model is allowed to trust each channel.

Purpose:
- prevent over-interpretation
- scale later prose depth
- expose thin vs strong evidence before writing begins

Required contents:
- primary signal quality
- secondary/sequence signal quality
- somatic signal quality
- impulse signal quality
- overall portrait confidence
- coverage limitations
- channels that must narrow downstream writing

This layer must be operational, not decorative.

---

### 3. Core Regulatory Image

This is the center of the portrait.

It should answer:
- what does this system most characteristically do under pressure?
- what secondary moves matter enough to change the picture?
- what is the simplest accurate image of the architecture?

This section should not be written as report prose.
It should be a compact structured synthesis.

Required contents:
- dominant strategy or pattern cluster
- meaningful secondary strategies
- concentration vs spread
- whether the architecture is narrow, moderate, or differentiated
- plain-language structural image of the system

Example shape:
- "Cognitive lock-on is the main organizer; orienting exists selectively; withdrawal is a meaningful fallback."

This is not final prose. It is a truth-bearing structural image.

---

### 4. Load Movement

This layer captures what changes as stakes rise.

Purpose:
- represent transitions across mild, moderate, high
- surface the most important shifts before section writing
- preserve unresolved meanings of shifts

Required contents:
- mild dominant
- moderate dominant
- high dominant
- shift summaries
- no-shift summaries where relevant
- interpretive alternatives when shifts are ambiguous
- emotional/state meaning hypotheses only where evidence supports them

The key rule:
If the evidence shows a shift but does not explain it, store the shift and the valid readings separately.

---

### 5. Scenario Specialization Map

This layer captures where the system behaves differently in different kinds of situations.

Purpose:
- represent specialization without forcing narrative
- distinguish global architecture from local divergences
- make context sensitivity legible

Required contents:
- consistent families
- divergent families
- what each divergence changes
- what each divergence suggests without overresolving it
- confidence/caution for small families

This is one of the main ways the portrait becomes person-shaped rather than generic.

---

### 6. Sequence and Cascade Image

This layer captures what happens when the first move does not resolve the situation.

Purpose:
- represent repeated transitions and cascades as lived architecture
- identify likely midpoints and endpoints
- expose loops

Required contents:
- top recurring sequences
- top cascade patterns
- likely endpoint states or strategies
- loop-like structures if present
- confidence for sequence claims
- brief recognizable descriptions of each major cascade

This should remain structural. It should not become explanatory therapy prose.

---

### 7. State Movement Image

This layer translates the strategy architecture into state-level movement.

Purpose:
- capture directionality
- make inner movement legible
- support Report 3 later without writing it yet

Required contents:
- baseline approximation
- activation ladder
- common transitions
- recurrent endpoint tendencies
- whether state movement is linear, oscillatory, or mixed
- unresolved ambiguities in state interpretation

This layer must respect the rule that A-F mappings are heuristic, not direct physiological measurement.

---

### 8. Body Signature Map

This layer captures somatic patterning only where evidence supports it.

Purpose:
- turn raw body-zone occurrence into usable structure
- distinguish concentrated vs differentiated somatic signature
- support later embodied writing without invention

Required contents:
- dominant zones
- repeated zones by scenario family
- repeated zones by primary strategy if supported
- concentrated vs differentiated body signature
- coverage limitations
- explicit single-point exclusions if needed

No body claim should appear here unless supported by repeated or strong enough evidence.

---

### 9. Cognitive-Somatic Split Map

This layer captures where mind and action system diverge.

Purpose:
- preserve one of the highest-value structures in the assessment
- stop later prose from flattening cognition and body into one state

Required contents:
- divergence rate
- major divergence clusters
- representative divergence patterns
- what kinds of splits recur
- what the data supports
- what remains unresolved

The portrait must not decide whether cognition or impulse is "the real state."
It must preserve the split as structure.

---

### 10. Relational Image

This layer is not Report 2.
It is the internal relational portrait that later Report 2 will write from.

Purpose:
- capture how relational presence changes the system
- distinguish closeness, care, rupture, distance, vulnerability, asymmetry
- preserve context splits

Required contents:
- relational dominant architecture
- key divergences from global architecture
- care/closeness access points
- rupture/loss threat organization
- context-sensitivity markers
- relationship-specific tensions

This helps later relational writing emerge from an actual relational image rather than generic relationship language.

---

### 11. Recognition Anchors

This is one of the most important layers.

Purpose:
- store the most recognizable, evidence-backed lines of internal movement
- create user-facing recognition anchors before full prose exists

Recognition anchors should be:
- concrete
- pattern-specific
- non-cliche
- non-flattering
- non-dramatic
- phrased in a way a person could immediately recognize

Examples of what belongs here:
- "The mind grips first, then the energy drops, then the urgency comes back."
- "Care can register before protection fully takes over, but being seen is less stable."
- "In rupture, the thinking system becomes consistent while the action system splits."

These are not report sentences yet.
They are high-value portrait anchors.

Each anchor should carry:
- evidence basis
- confidence level
- downstream usable sections
- overreach risk flag if applicable

---

### 12. Secure Capacity and Existing Openings

Purpose:
- identify what is already working without inflating it
- preserve selective access points to regulation
- stop later strengths sections from becoming generic praise

Required contents:
- strongest support-backed capacity markers
- domains where orienting is genuinely available
- recovery evidence if present
- domains where secure capacity is thin but nonzero
- explicit strength limitations

This layer must remain restrained.

---

### 13. Unresolved Tensions

This layer is mandatory.

Purpose:
- preserve contradictions
- stop later stages from smoothing the portrait into coherence
- make ambiguity first-class rather than incidental

Each tension entry should include:
- what the contradiction is
- what readings are supported
- what reading is forbidden because unsupported
- which downstream reports/sections must preserve it

This layer should be treated as hard constraint data, not commentary.

---

### 14. Forbidden Overreads

Purpose:
- make later overreach prevention explicit
- stop familiar but unsupported interpretations from leaking in

Examples:
- attachment style classification
- developmental story
- origin narrative
- parts-language
- certainty about state when only strategy is observed
- body meaning claims from thin somatic evidence

These should be stored directly in the portrait object so later stages cannot "forget."

---

### 15. Writing Guidance Derived from the Portrait

This is not general style guidance.
It is portrait-specific writing guidance.

Purpose:
- help later writing sound lived-in because the portrait is understood
- not because the model was told to imitate intimacy

Should include:
- preferred recognition mode (e.g. concrete internal movement vs abstract summary)
- abstraction ceiling
- what kind of phrasing would drift into theatre for this portrait
- what should be foregrounded
- what should stay backgrounded
- what should be kept short because evidence is thin

This is how portrait understanding shapes writing behavior downstream.

---

## Output Quality Criteria

A valid portrait model must:
- be non-report-shaped
- contain a stable internal image of the person’s patterning
- preserve tensions explicitly
- distinguish strong claims from weaker ones
- contain recognizable anchors
- prevent later section-filling drift
- remain fully evidence-bound

A portrait model fails if:
- it reads like a disguised report draft
- it smooths contradictions
- it explains more than the evidence permits
- it substitutes therapeutic cliche for structural image
- it contains generic strengths not tied to the data
- it lacks recognition anchors
- it mirrors report headings too closely

---

## Implementation Note

The portrait object is the main anti-template device in the pipeline.

Without this layer, later stages will tend to write from section expectations.
With this layer, later stages can write from an internal representation of the person’s actual pattern architecture.

The portrait is where the model forms the image.
The report is where that image is shown back to the user.