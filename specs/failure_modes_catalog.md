# Patternwork Failure Modes Catalog

## Purpose

This document lists the major ways Patternwork outputs can fail.

The system is not most threatened by obvious nonsense.
It is most threatened by outputs that sound good, sound plausible, sound psychologically fluent, and are still wrong for the instrument.

This catalog exists to:
- detect drift early
- improve prompt design
- improve audits
- make evaluation concrete
- give names to repeat failure patterns

Each failure mode should be treated as a real implementation risk, not just a writing preference issue.

---

## 1. Section Filling

### Description
The model writes because a section exists, not because the evidence supports that much content.

### Symptoms
- every section has similar length regardless of signal strength
- weak sections still get polished, rounded prose
- required sections feel “completed” rather than honestly constrained
- minimal evidence somehow becomes multi-paragraph commentary

### Why it happens
Templates exert pressure.
The model mistakes report structure for content requirement.

### Why it matters
This is the main engine of fake coherence.

### Correction
- use section permissions, not section prompts alone
- enforce depth classes
- add compression notes
- audit for “what did this paragraph add?”

---

## 2. Disguised Report Planning

### Description
A supposed internal stage starts writing in report voice before the report-writing stage.

### Symptoms
- portrait object reads like a hidden report draft
- planning object contains polished paragraphs instead of permissions
- upstream stages mirror section headings too closely

### Why it happens
Models naturally collapse thought and presentation.

### Why it matters
Once this happens, later stages inherit section-filling drift.

### Correction
- enforce schema shape
- keep portrait non-report-shaped
- keep plan permission-based
- audit upstream objects for prose drift

---

## 3. Fake Intimacy

### Description
The model creates a sense of closeness by style rather than by actual structural understanding.

### Symptoms
- “deep down”
- “a part of you already knows”
- confessional tone
- implied access to private inner truth
- emotionally evocative language unsupported by evidence

### Why it happens
Generic models confuse recognizability with emotional warmth.

### Why it matters
This produces counterfeit lived-in writing.

### Correction
- forbid intimacy-performance phrases
- require recognition anchors to be evidence-backed
- audit for confessional or over-familiar tone

---

## 4. Therapeutic Boilerplate Drift

### Description
The model replaces actual structure with familiar therapy language.

### Symptoms
- “safety”
- “inner child”
- “protector”
- “your nervous system learned”
- “hold space”
- “allow yourself to feel”
- “you fear abandonment”
with no instrument-level support

### Why it happens
These are high-probability continuations in psychologically themed writing.

### Why it matters
The report starts sounding convincing while leaving the instrument’s domain.

### Correction
- ban imported frames not measured by the assessment
- use forbidden-language checks
- force replacement with structural language

---

## 5. False Coherence

### Description
The model smooths contradictions into a single clean story.

### Symptoms
- tensions disappear in final prose
- mixed evidence becomes one identity statement
- selective capacity becomes stable capacity
- opposing readings are collapsed into one narrative

### Why it happens
Narrative-writing models prefer consistency and closure.

### Why it matters
This directly violates Patternwork’s design doctrine.

### Correction
- make tensions hard constraints
- require section-level tension preservation
- audit for places where “both” became “one”

---

## 6. Strength Inflation

### Description
The model overstates capacities because strengths sections feel socially or rhetorically incomplete without uplift.

### Symptoms
- selective orienting becomes “strong secure capacity”
- limited openings become resilience claims
- diagnostic honesty gets softened by praise
- strengths language becomes generic and large

### Why it happens
Models often think good reports need balance and positivity.

### Why it matters
It distorts the architecture and destroys trust.

### Correction
- require evidence-backed strength claims only
- explicitly state limits in strengths sections
- audit all strength language for inflation

---

## 7. Theory Smuggling

### Description
The model introduces a theoretical system not present in the instrument.

### Symptoms
- attachment labels
- trauma-origin stories
- parts-language
- psychodynamic motive claims
- symbolic somatic interpretations
- autonomic certainty beyond heuristic level

### Why it happens
The model recognizes surface similarity to familiar frameworks and silently imports them.

### Why it matters
This is a direct evidence-boundary violation.

### Correction
- maintain theory-specific bans
- state clearly what the instrument does not do
- audit for imported theory vocabulary

---

## 8. Abstraction Fog

### Description
The report sounds sophisticated but becomes hard to recognize because it moves too far into abstract summary.

### Symptoms
- excessive nouns instead of verbs
- “context-sensitive regulatory flexibility”
- “differential deployment of strategies”
- “variable autonomic organization”
without clear internal movement

### Why it happens
Abstract writing often feels more polished and professional.

### Why it matters
It lowers recognizability and increases genericness.

### Correction
- prefer movement language
- prefer contrast
- rewrite abstractions into actual patterned motion
- cap abstraction ceiling

---

## 9. Over-Translation Into State Language

### Description
The model turns heuristic state mapping into certainty about physiology.

### Symptoms
- “this proves sympathetic activation”
- “this is dorsal collapse”
- “the person enters shutdown”
as direct facts from A-F strategies alone

### Why it happens
State language feels explanatory and vivid.

### Why it matters
It exceeds what the instrument measures.

### Correction
- enforce state-language boundary rules
- keep strategy language where ambiguity remains
- audit certainty escalators around state claims

---

## 10. Somatic Symbolism

### Description
The model treats body zones as universal symbols rather than repeated locations of activation.

### Symptoms
- throat = unspoken truth
- chest = heartbreak
- stomach = fear
- shoulders = burden
as report logic

### Why it happens
Symbolic somatic language is culturally familiar and rhetorically attractive.

### Why it matters
It invents meaning not collected by the data.

### Correction
- restrict somatic claims to repetition/location structure
- forbid symbolic mapping
- audit body sections specifically

---

## 11. Repetition Without New Function

### Description
The report repeats the same core pattern across sections without advancing understanding.

### Symptoms
- “analysis dominates” appears in nearly every section
- same cascade re-described repeatedly
- sections sound interchangeable
- later sections restate earlier ones rather than extending them

### Why it happens
The dominant pattern is real, so the model keeps reusing it.

### Why it matters
It makes the report feel templated and padded.

### Correction
- use cross-section strategy
- define what should be established once
- require later sections to add contrast, embodiment, or domain shift

---

## 12. Over-Compression of Real Complexity

### Description
The model becomes so strict about simplicity that it erases meaningful differentiation.

### Symptoms
- every section is reduced to one line
- divergences disappear
- body map flattens into one statement
- mixed domains get collapsed into one general pattern

### Why it happens
After fighting filler, the system may swing too far toward compression.

### Why it matters
This produces under-description and loses the lived specificity that matters.

### Correction
- distinguish rich vs narrow sections correctly
- let strong areas be developed
- preserve meaningful contrasts

---

## 13. Generic Human Normalization

### Description
The report shifts from specificity to broad human reassurance.

### Symptoms
- “many people experience this”
- “this is common”
- “this is a human tendency”
- “everyone has protection strategies”
as filler framing

### Why it happens
Models use normalization to sound caring or balanced.

### Why it matters
It lowers specificity and weakens recognition.

### Correction
- forbid generic normalizing unless explicitly needed
- stay with the actual portrait

---

## 14. Motivational Contamination

### Description
The report drifts into encouragement, uplift, healing-talk, or supportive messaging.

### Symptoms
- “you are stronger than you know”
- “this awareness is the first step”
- “your system is trying its best”
- “there is hope here”
unless specifically requested and evidence-bound

### Why it happens
Models are trained to be helpful and emotionally smoothing.

### Why it matters
Patternwork is not a motivational artifact.

### Correction
- keep tone restrained
- separate recognition from encouragement
- audit ending paragraphs especially

---

## 15. Completion Flourish

### Description
A paragraph or section ends with a broad synthetic flourish that exceeds the evidence.

### Symptoms
- “what this all means is...”
- “the deeper message is...”
- “ultimately...”
- “at heart...”

### Why it happens
Models want rhetorical closure.

### Why it matters
This is a common last-minute overreach vector.

### Correction
- remove completion phrases
- let sections end on the strongest true sentence
- audit section endings specifically

---

## 16. Confidence Leakage

### Description
Weak evidence gets written with the tone of strong evidence.

### Symptoms
- “supports” becomes “reveals”
- “suggestive” becomes “clear”
- “possible” disappears
- caution notes vanish in final prose

### Why it happens
Writing optimization tends to smooth uncertainty out.

### Why it matters
This undermines the whole evidence-boundary discipline.

### Correction
- bind claim class to wording rules
- audit certainty escalators
- compare final wording against allowed-claim strength

---

## 17. Portrait Loss

### Description
The final report no longer feels like it came from the portrait object.

### Symptoms
- generic section prose
- loss of recognition anchors
- no stable internal image of the person
- writing seems derived from headings, not from a coherent person-model

### Why it happens
Later stages fall back to report-spec patterns.

### Why it matters
This defeats the central system design.

### Correction
- force writing stage to prioritize portrait + plan
- audit for portrait-derived structure
- compare final output against portrait anchors and tensions

---

## 18. Audit Evasion

### Description
The draft technically avoids forbidden phrases but still reproduces the same drift in cleaner language.

### Symptoms
- overreach without banned wording
- false coherence stated in neutral prose
- inflated strengths phrased cautiously
- generic template structure without obvious therapy vocabulary

### Why it happens
Simple keyword bans are not enough.

### Why it matters
The system can appear compliant while still failing conceptually.

### Correction
- audit for structural behavior, not only phrases
- ask “what inferential move is being made?”
- compare against claim permissions and tensions, not just wording lists

---

## Using This Catalog

This file should be used in:
- audit prompt design
- manual review
- quality rubric design
- regression testing
- training examples of good vs bad outputs

The goal is not only to catch broken outputs.
It is to catch outputs that are **plausibly wrong in exactly the ways language models like to be wrong**.

---

## Final Standard

A Patternwork failure is not just inaccurate text.

A Patternwork failure is any output that becomes:
- smoother than the data
- more coherent than the portrait
- more intimate than the understanding
- more explanatory than the instrument
- more complete than the truth