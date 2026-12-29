# NEKO FORGE

<p align="center">
  <strong>Turn a website into a desktop app.</strong><br>
  Package HTML projects for Windows — right from your browser.
</p>

<p align="center">
  <a href="https://github.com/RA7Z7OR/NEKO-FORGE"><img alt="Repository" src="https://img.shields.io/badge/GitHub-NEKO--FORGE-181717?logo=github"></a>
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows-0078D4?logo=windows">
  <img alt="Interface" src="https://img.shields.io/badge/interface-browser--based-7C3AED">
</p>

---

## Overview

**NEKO FORGE** is a browser-based utility for turning HTML files and website folders into desktop application projects. Configure the app window, choose a packaging target, and export the files needed to continue building on your computer.

The interface uses a dark, workshop-inspired design with warm amber accents.

## What it can do

| Capability | Description |
| --- | --- |
| Import | Load an HTML file or a folder containing a website |
| Window setup | Configure the desktop window and application behavior |
| Electron | Prepare an Electron project with Windows portable and NSIS installer build options |
| Neutralino | Prepare a lightweight Neutralino project |
| Browser app mode | Use Edge or Chrome app-style launching where supported |
| App icon | Set an application icon from an `.ico` file |
| Export | Download the generated project as a ZIP with build scripts |

## Getting started

1. Download or clone this repository.
2. Open `index.html` in a modern desktop browser.
3. Import your HTML file or website folder.
4. Select a target and adjust the available settings.
5. Export the generated project.
6. Follow the build instructions included in the exported project.

> **Note:** NEKO FORGE prepares project files. Building a Windows executable may require the relevant runtime, build tools, and dependencies on your computer.

## Privacy

NEKO FORGE is designed to process imported files locally in your browser. The app's interface states that files are not uploaded to a server. For sensitive projects, inspect the source and verify the behavior in your own environment before use.

## Repository layout

```text
NEKO-FORGE/
├── index.html       # Browser application
├── README.md        # Project documentation
└── .gitignore       # Common local build/editor exclusions
```

## Project status

This repository currently contains the browser application. The project structure and documentation can grow as packaging templates, automated tests, and build workflows are added.

## Contributing

Issues and suggestions are welcome. When reporting a problem, include:
- What you were trying to do
- The packaging target you selected
- What happened and what you expected
- Browser and operating system versions

## License

No open-source license has been added yet. Until a license is provided, the source remains subject to the default copyright rules; please do not assume permission to reuse, modify, or redistribute it.
