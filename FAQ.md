# FAQ

### Does my code get uploaded anywhere?
No. Software City runs entirely in your browser and reads only the files you pick. There are no analytics and no third-party requests; even the fonts are self-hosted.

### Does it work offline?
Yes. Once the page is loaded, or when you open a self-built `dist/index.html`, everything works without a connection.

### How big a project can it handle?
Projects with thousands of files work; the city takes a few seconds to build. Pick the source folder rather than the whole repo so `node_modules`, build output and vendored code are left out. Very large single files are skipped.

### Why is a call or a pipe missing?
The parser reads structure, it does not compile. Calls through reflection, dynamic dispatch, runtime plugins or config files can be missed. See [[Supported Languages]].

### Why is something flagged that isn't a bug?
The [[Bug Detectors]] are heuristics. Use the CSV export to triage quickly with an AI, and report clear false positives as issues.

### Which browsers are supported?
Current desktop versions of Chrome, Edge, Firefox and Safari. Drag-and-drop of folders works best in Chromium-based browsers. On mobile the side panels move to the bottom.

### Can I use it at work?
Yes, with a commercial licence. See [[Licensing FAQ]].

### Is there VR?
Not yet. VR flight through the city (WebXR, Meta Quest and SteamVR) is next on the roadmap. Follow it on the [project board](https://github.com/operator888/SoftwareCity/projects).

### What is Software City: Patrol?
The game built on this core: walk your city, triage the bugs and survive the Bug Swarm. It is a separate paid product on Steam (Early Access).

### Where do I ask something else?
In [Discussions](https://github.com/operator888/SoftwareCity/discussions): Q&A for help, Ideas for suggestions, False positives for detector reports. Confirmed bugs with steps to reproduce go to [issues](https://github.com/operator888/SoftwareCity/issues/new/choose).
