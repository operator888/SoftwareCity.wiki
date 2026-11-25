# Bug Detectors

Software City runs **19 code-smell detectors** on every project you open. Open the list with **B** (or the bug button in the top bar), filter by severity, and click a finding to fly to the floor where it lives. The inspector explains why it matters and how to fix it.

## Severity

| Level | Meaning |
|---|---|
| 🔴 **Critical** | Likely to cause real failures (crashes, hidden errors, unpredictable start-up) |
| 🟠 **Major** | Makes code hard to change and test; bugs tend to collect here |
| 🟡 **Minor** | Design smell worth fixing when you touch the code |
| ⚪ **Info** | Housekeeping |

## The detectors

| Detector | Severity | What it looks for |
|---|---|---|
| Recursion Without Clear Base Case | Critical | A recursive function whose first lines show no exit condition |
| God Object | Critical | A class with too many fields and methods that everything depends on |
| Swallowed Exception | Critical | A `catch` that does nothing, or only logs and continues |
| Circular Dependency | Critical | Files that import each other, directly or in a loop |
| Long Function | Major | Functions longer than about 50 lines |
| Deep Nesting | Major | `if`s and loops nested four or more levels deep |
| High Cyclomatic Complexity | Major | Too many independent paths through one function |
| Tight Coupling | Major | A class that imports and builds many concrete dependencies |
| Duplicated Code | Major | Functions that are near copies of each other |
| Leaky Abstraction | Major | Module internals that leak out to every caller |
| Public Mutable State | Major | Fields anyone can read and write |
| Untested Recursive Update | Major | Recursion in code that runs every frame or on user input |
| Leaky Encapsulation | Minor | Public fields, or methods that hand out internal collections |
| Refused Bequest | Minor | Subclasses that override parent methods to throw or do nothing |
| Callback Pyramid | Minor | Callbacks nested four or more levels deep |
| Risky Third-Party Dependency | Minor | Dependencies that look old or barely maintained |
| TODO Comment | Info | `TODO` / `FIXME` notes left in the code |
| Magic Number | Info | Unexplained numeric literals (tests, fixtures and well-known values are skipped) |
| Inconsistent Naming | Info | The same thing named different ways (`userId`, `user_id`, `uid`) |

## How accurate is it?

The detectors are tuned against 13 well-known open-source projects (React, Vue, Svelte, Preact, Express, jQuery, Lodash, Axios, three.js, Bootstrap, Vite, Laravel, Astro). In 1.1.0 false findings dropped sharply, for example Express from 7,685 to 20.

They are still heuristics. Treat each finding as **a place worth looking at**, not a verdict. The fastest way to triage a long list is to [[export it for your coding AI|Exporting Bugs for Your Coding AI]].

## Found a false positive?

That is a bug in Software City, and a very useful report. Export the CSV, keep only the row in question (it already contains the code excerpt), remove anything private, and attach it to a [new issue](https://github.com/operator888/SoftwareCity/issues/new). See [[Contributing]].
