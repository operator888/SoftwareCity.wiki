# Supported Languages

Software City surveys about 30 languages and file types:

| Group | Languages |
|---|---|
| Web | TypeScript, JavaScript, JSX, TSX, Vue, Svelte, Astro, HTML |
| JVM & .NET | Java, Kotlin, Scala, C# |
| Systems | C, C++, Go, Rust, Swift |
| Scripting | Python, PHP, Ruby, Lua, Shell |
| Mobile & games | Dart, GDScript |
| Styles | CSS, SCSS, Less |
| Data | SQL |

The full list of file extensions is in [`shared/parser/parser-constants.js`](https://github.com/operator888/SoftwareCity/blob/main/shared/parser/parser-constants.js).

## How the parser works

The parser reads structure with regular expressions plus awareness of blocks, strings and comments. It needs no compiler, works offline and handles large projects in seconds.

It finds files, functions, classes, variables, calls, imports and data flow. Calls between files of the same Go, Java, C#, Kotlin or Swift package are linked.

## Known limits

Because it is not a compiler, it can miss:

- the exact overload behind a generic type (the pipe points at the *name* it sees);
- calls made through reflection, dynamic dispatch, runtime plugins or config-driven registries;
- precise polymorphism through interfaces when the receiver type is not written in the signature.

Planned (see the [Roadmap](https://github.com/operator888/SoftwareCity/blob/main/ROADMAP.md)): deeper surveys for Python, Go, Java/Kotlin, C# and Rust, and importing a SCIP or LSP index for exact call graphs.

## A function or class is missing?

That is the most valuable bug report you can send. Open an issue with the smallest snippet that shows it, or add a fixture under `SoftwareCity/web/tests/fixtures/<lang>/` with a failing test. See [[Contributing]].
