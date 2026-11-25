# Pattern Library

Software City ships with a library of **98 design patterns in 12 families**, with about **290 working demos**. Around 70 of them are reduced versions of real files from well-known open-source projects such as Redux, Django, SQLAlchemy, three.js, Microsoft's eShop, Symfony, Godot, Bevy, Preact, axios and RxJS.

Open it from the **Library** button.

## Families

| | Family | What it covers |
|---|---|---|
| A | Foundations | Recursion, Big-O cost, classic data structures and algorithms |
| B | OOP Basics | The four ideas of object orientation |
| C | Principles | SOLID and the habits that keep code easy to change |
| D | Creational | Creating objects without hard-wiring which class or how many |
| E | Structural | Wrapping, adapting, sharing and nesting objects |
| F | Behavioral | Who calls whom, who decides, who remembers |
| G | Functional | Pure functions, composition, immutable data |
| H | Concurrency | Async code, queues, workers, actors, streams |
| I | Architecture | Layers, hexagonal, clean architecture, microservices, plugins, event sourcing, CQRS |
| J | Domain & Data | Domain-Driven Design and moving data in and out of storage |
| K | Game Programming | Game loop, double buffer, spatial partitioning, behavior trees, ECS |
| L | Anti-patterns | Shapes to avoid, shown tangled and repaired side by side |

All 23 Gang-of-Four patterns are included.

## How a lesson works

1. **The city**: each demo opens as a small city.
2. **Roles**: named roles (Subject, Observer, Base Case, Creator, Product…) are highlighted on the right floors of the right buildings, so you see what the pattern *looks like* in code.
3. **Narrated trace**: press Play to walk through the calls with an explanation per step.
4. **Diagrams**: the same demo as class, module, sequence and data-flow diagrams.
5. **Quiz**: check what you learned.

## Using it with your own code

The automatic **Trace from here** in the inspector works on any function in your own project, and the anti-pattern lessons match the [[Bug Detectors]], so a finding links naturally to the lesson that explains it.

## Adding a pattern or demo

Patterns live in `shared/library/<family>.js`, one file per family, checked by `npm run validate:library`. Real-code demos keep their original licence headers and are listed in `THIRD_PARTY_NOTICES.md`. See [[Contributing]].
