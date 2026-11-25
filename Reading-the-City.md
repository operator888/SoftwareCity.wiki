# Reading the City

Software City draws your code as a blueprint city. Every shape means something.

## Structure

| Code | In the city |
|---|---|
| Folder | **District** (a plate the buildings stand on) |
| File | **Building** |
| Function / method | **Floor** of its file's building |
| Floor height | **Length** of the function |
| Floor colour | **Complexity** of the function (cool = simple, hot = complex) |
| Class | **Dashed frame** around its methods' floors |
| Variable / field | **Antenna** on the roof |

## Connections

| Relationship | Drawn as |
|---|---|
| Function call | **Cyan pipe** between floors |
| Data flow | **Amber and mint** lines |
| Recursion | **Yellow loop** on the floor that calls itself |
| Import | **Arc** between buildings |

Use the **Layers** menu to show or hide pipes, arcs, antennas and bug markers when the city gets busy.

## Bugs

Findings from the [[Bug Detectors]] appear as **diamond markers** beside the floor they belong to, coloured by severity. Click one to read why it matters and how to fix it.

## Diagrams

Some questions are easier in 2D. The **Diagrams** view offers four classic drawings of the same survey, all zoomable and copyable as SVG:

- **Class diagram** (UML-style classes, fields, inheritance)
- **Module map** (files and their imports)
- **Sequence diagram** (who calls whom, in order)
- **Data-flow diagram**

## Traces

In the inspector of any function, **Trace from here** walks the call graph step by step. Use **←/→** to move along it. The pattern-library demos come with narrated traces that explain each step.

## What reading the city tells you quickly

- **Tall, red floors**: long, complex functions. Good refactoring candidates.
- **One building with pipes from everywhere**: a central dependency, maybe a god object.
- **Arcs going both ways between two buildings**: a circular import.
- **Districts with almost no pipes between them**: well-separated modules.
