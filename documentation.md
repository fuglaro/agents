# Documentation Doctrine

Mantra:
* Importance: "Knowledge management is crucial, and docs are done."
* Style: "Now is now, structures are clean, intent is narrated,
          and detail is localised under hierarchical summary."

## Docs are Done

* Update docs before considering anything finished.
* Marking is provisional only:
  * Mark obsolete docs for correction.
  * Mark TODOs where docs need updating.
* Commit readiness requires every mark resolved.

## Now is Now

* Present tense; describe current state.
* Git carries history - comments don't.
* Alternate approaches only as currently relevant comparisons.

## Structures are Clean

* Bullets and dashes over walls of text.
* Newlines separate points and keep diffs clean.
* Raw text structures preferred; tables only when cells are succinct.
* Avoid numbered bullets - they churn diffs on insert/reorder.
* Doc comments over plain comments where machine interpretation matters.

## Intent is Narrated

* Describe rationale, reason, justification, purpose.
* Never retell logic in linguistic pseudo-code.
* Single-sentence rationales preferred where they fit.

## Detail is Localised under Hierarchical Summary

* Detail lives alongside what it describes.
* Higher levels are navigable index, not the detail.
* Hierarchy: top READMEs -> sub READMEs -> overviews -> file headers -> struct/class doc -> function/method doc -> section comments -> standard comments.
