# Getting Started

## Option 1: in the browser (nothing to install)

1. Open **[softwarecity.eu](https://softwarecity.eu)**.
2. Click **Open code** and choose a project folder, or **drag the folder onto the window**.
3. Wait a moment while the city is built. Large projects (thousands of files) take a few seconds.
4. Press **B** to open the bug list.

Your files are read by your own browser. Nothing is uploaded.

> No code at hand? Open the **Starport sample** (a small demo codebase) or **Software City itself** from the Open code menu.

## Option 2: run it locally from source

Requirements: **Node.js 18 or newer** and npm.

```bash
git clone https://github.com/operator888/SoftwareCity.git
cd SoftwareCity/SoftwareCity/web
npm install
npm run dev        # open http://localhost:8080 (rebuilds on save)
```

To build a self-contained copy you can open offline or put on any web server:

```bash
npm run build      # writes dist/
```

Open `dist/index.html` directly, or see [[Self-Hosting]].

## Your first five minutes

| Do this | What happens |
|---|---|
| Drag to orbit, right-drag to pan, scroll to zoom | Move around the city |
| Click a **building** | The inspector shows that file |
| Click a **floor** | The inspector shows that function, its calls and its findings |
| Press **/** | Search files, functions, classes and variables |
| Press **F** | Fit the whole city on screen |
| Press **E** | Explode the city so stacked floors separate |
| Press **B** | Open the bug list |
| **Trace from here** in the inspector, then **←/→** | Step through the calls a function makes |
| **Esc** | Close the open panel |

Next: learn the visual language in [[Reading the City]].

## Tips

- **Choose the source folder, not the whole repo**, if the repo contains `node_modules`, build output or vendored libraries. Very large files are skipped.
- Settings (layers, filters) are remembered in your browser.
- The app honours *reduced motion* in your operating system settings.
