# NEKO FORGE

<p align="center">
  <strong>Turn HTML projects into desktop applications.</strong><br>
  Build your Windows app project from a simple browser-based workspace.
</p>

<p align="center">
  <a href="https://github.com/RA7Z7OR/NEKO-FORGE"><img alt="GitHub repository" src="https://img.shields.io/badge/GitHub-NEKO--FORGE-181717?logo=github"></a>
  <img alt="Platform" src="https://img.shields.io/badge/target-Windows-0078D4?logo=windows">
  <img alt="Interface" src="https://img.shields.io/badge/interface-browser--based-7C3AED">
  <img alt="Status" src="https://img.shields.io/badge/status-complete-2ea44f">
</p>

---

## About

**NEKO FORGE** is a browser-based tool for turning HTML files and website folders into desktop application projects. It brings the setup process into one interface: import your web project, configure the app window, choose a target, and export the generated project.

Designed with a dark workshop-style interface and warm amber accents.

## Features

- **Import websites** — load a standalone HTML file or a folder containing a website.
- **Configure the window** — adjust available window and application behavior settings.
- **Electron output** — prepare an Electron project with Windows portable executable and NSIS installer build options.
- **Neutralino output** — prepare a lightweight Neutralino project.
- **Browser app mode** — launch a website in an app-style window through Microsoft Edge or Google Chrome where supported.
- **Custom icon** — use an `.ico` file for the application icon.
- **Export project** — package the generated project and build scripts into a ZIP archive.

## Quick start

1. Open the [NEKO FORGE repository](https://github.com/RA7Z7OR/NEKO-FORGE).
2. Download `index.html` (or clone the repository).
3. Open `index.html` in a modern desktop browser.
4. Import your HTML file or website folder.
5. Choose the output target and configure the available options.
6. Export the project and follow the instructions included with the generated files.

For more details, see the [User guide](docs/USER_GUIDE.md).

## Privacy

NEKO FORGE is designed to process imported files locally in the browser. The application indicates that files are not uploaded to a server. If you are handling sensitive material, review the source code and verify the behavior in your own environment.

## Documentation

- [User guide](docs/USER_GUIDE.md) — importing a project, configuring options, and exporting.
- [Build notes](docs/BUILD_NOTES.md) — what to expect from the generated project and build process.
- [Changelog](CHANGELOG.md) — project documentation history.
- [Contributing](CONTRIBUTING.md) — how to report issues and suggest improvements.

## Project status

NEKO FORGE is a completed, working project. This repository contains the browser application and its supporting documentation.

## Repository structure

```text
NEKO-FORGE/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   └── pull_request_template.md
├── assets/
│   └── README.md
├── docs/
│   ├── BUILD_NOTES.md
│   └── USER_GUIDE.md
├── .gitignore
├── CHANGELOG.md
├── CONTRIBUTING.md
├── README.md
└── index.html
```

## Feedback

Found a bug or have an idea? Please open an issue using one of the repository's issue templates.

## License

No license has been selected for this repository yet. Until a license is added, the project remains under default copyright protection. Please do not assume permission to reuse, modify, or redistribute the code.
