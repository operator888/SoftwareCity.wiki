# Contributing

Contributions are welcome: parser fixes for real code, new detectors, fewer false positives, patterns and demos, accessibility and translations.

## The most useful contributions

1. **Parser bugs**: a missed function or a false parse. Send the smallest snippet that shows it.
2. **False positives**: export the CSV from the bug list, keep the one row, remove anything private, attach it to an issue.
3. **New detectors**, each with an id, family, severity, `why`, `fix` and a `detect(file, allFiles)` function in `shared/detectors/index.js`.
4. **Patterns and demos** in `shared/library/<family>.js`.

## Before your first pull request: the CLA

Software City is dual-licensed, so every contribution must be available under both licences. Agree once to the [Contributor Licence Agreement](https://github.com/operator888/SoftwareCity/blob/main/CLA.md) by ticking the box in the pull-request template, or by writing *"I agree to the Software City CLA"*. You keep the copyright in your work.

## Setting up

```bash
git clone https://github.com/operator888/SoftwareCity.git
cd SoftwareCity/SoftwareCity/web
npm install
npm run dev        # http://localhost:8080, rebuilds on save
npm run check      # tests, lint, library schema, build: run before every PR
```

There is no CI yet: paste the last lines of `npm run check` into your pull request.

## Ground rules

- One change per pull request, with a test where it is testable.
- No new network calls, analytics or CDNs. Software City is offline and private by design.
- Keep the `Required Notice:` credit lines and the in-app About panel intact.
- Be kind: see the [Code of Conduct](https://github.com/operator888/SoftwareCity/blob/main/CODE_OF_CONDUCT.md).

## Repository map

| Folder | Contents |
|---|---|
| `SoftwareCity/web/` | The web app (three.js city, inspector, diagrams, bug panel) |
| `shared/parser/` | Source-code survey: files → functions, classes, calls, data flow |
| `shared/detectors/` | The 19 bug detectors |
| `shared/library/` | Pattern library, one file per family |
| `shared/starport/` | Small sample codebase |
| `docs/` | Design notes, e.g. VR flight |

## Security issues

Do not open a public issue. Email **theodoros@ecommercewebservices.de** as described in [SECURITY.md](https://github.com/operator888/SoftwareCity/blob/main/SECURITY.md).

Want to know what is planned? See the [project board](https://github.com/operator888/SoftwareCity/projects) and [ROADMAP.md](https://github.com/operator888/SoftwareCity/blob/main/ROADMAP.md).
