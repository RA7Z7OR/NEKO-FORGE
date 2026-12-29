# Build Notes

This document describes the general handoff between NEKO FORGE and the desktop packaging tools. The generated archive is the project output; it is not itself a guarantee that a Windows executable has already been built.

## Electron

The Electron target prepares an Electron project and offers Windows portable executable and NSIS installer build options. Building may require Node.js, package dependencies, and the relevant Electron packaging tools. Use the scripts and instructions generated for the selected project.

## Neutralino

The Neutralino target prepares a project based on Neutralino. Follow the generated project instructions and install the required Neutralino tooling before building.

## Edge / Chrome app-style mode

The browser app mode relies on an installed, supported browser and its app-style launch capability. Availability and behavior depend on the local browser version and operating system.

## Before distributing

- Build on a clean Windows environment where possible.
- Test installation, launch, window behavior, navigation, and local assets.
- Verify that the application icon is displayed correctly.
- Check whether the packaged website requires network access or a backend service.
- Review third-party runtime and dependency licenses.
- Do not distribute an installer until it has been tested on the intended machines.

## Important

Exact commands and options can vary with runtime and tool versions. Prefer the generated project's own build scripts and instructions over generic commands copied from elsewhere.
