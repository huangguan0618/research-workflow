# Experiments and evidence

## Plan

Name a question, falsifiable hypothesis, comparison and metric. Record dataset version and split, inclusion/exclusion, preprocessing, model/method and baseline, training and evaluation protocol, stopping rule, seeds/repetitions, statistical analysis, compute budget and confounders as relevant. Specify what would change the conclusion. Compare like with like; if comparing fixed work and fixed time, report them separately, including preparation/training costs. Adapt to qualitative or observational research; do not invent seeds or significance.

## Record

Each meaningful run should have a unique ID and status (planned/running/completed/failed/interrupted). Capture timestamp and operator where appropriate, revision and dirty patch plus untracked sources, input versions and hashes, resolved parameters and command or protocol, environment and hardware, seed, timing, outputs and logs, and deviations. Use a controlled stable artifact identifier with access and retention information, rather than relying only on a local absolute path. Do not embed credentials. Protect sensitive data and respect consent and licenses. For very large data record a manifest or versioned dataset identifier and how integrity is established; hashing every file is not always practical.

Link each result to its run and analysis; distinguish raw observation, interpretation, uncertainty and hypothesis. Record failed runs and excluded cases with reasons. Preserve original evidence and report missing artifacts. A run manifest is an index, not proof of reproducibility.

## Validation ladder

1. Static: structure, config parsing, source links and dependency wiring.
2. Unit/property: numerical and domain invariants on small fixtures, including boundaries and deterministic seeds as relevant.
3. Integration: real or mocked components, explicitly labeled; mock tests cannot prove the real runtime works.
4. Scientific: independent reference, matched protocol, tolerances or uncertainty, repetitions and appropriate cost reporting.
5. Reproduction: independently re-create from recorded inputs and compare against declared tolerances.

Select checks proportional to the change. Note exact scope, outcomes, environmental limits and unrun tests. Never equate a plan, a directory, a saved result or a reported prior check with a newly verified result.

## Bounded iteration

Before optimizing identify the objective, constraints that must still hold, editable scope, protected evaluation, affordable budget and stopping rule. Use an existing project budget or a conservative local pilot. Do not infer permission for paid or shared compute. Check actual cumulative use each round. Enforce limits with available runtime controls. If cost cannot be bounded, stay with affordable checks and state the limitation.

Establish a comparable baseline. Predict the effect of a change and isolate it where practical. Test constraints before ranking candidates. Keep both successes and failures. Reject an apparent gain attributable to a broken guard, data leak or changed denominator. Isolate candidates from the user's working state. Never automatically reset a shared checkout.

Separate infrastructure faults, implementation defects, invalid measurement and valid negative results. Retry transient faults only with a bounded reason. Quarantine invalid results, version protocol changes and revisit dependent claims. Preserve valid unfavorable evidence. Repeated tuning on a test set makes it exploratory. Seek untouched confirmation or explicitly qualify the result. Report variability, tradeoffs and full cost, including selection.
