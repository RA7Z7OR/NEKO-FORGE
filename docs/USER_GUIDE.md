# NEKO FORGE — User Guide

## 1. Open the application

Download the repository or its `index.html` file, then open `index.html` in a modern desktop browser.

## 2. Import your website

Use the import area to select:
- A single HTML file; or
- A folder containing your website files, such as HTML, CSS, JavaScript, images, and other local assets.

For a website folder, keep the relative paths between files intact.

## 3. Configure the desktop app

Review the available window and behavior settings. The options shown in the application are the source of truth for the settings supported by the current version.

If you want a custom application icon, provide an `.ico` file when using a target that supports it.

## 4. Choose an output target

NEKO FORGE provides these approaches:

- **Electron** — generates an Electron project, with Windows portable executable and NSIS installer build options.
- **Neutralino** — generates a lightweight Neutralino project.
- **Browser app mode** — uses Edge or Chrome app-style launching where the browser and operating system support it.

The available settings may differ by target.

## 5. Export

Use the export action to download the generated project as a ZIP archive. Extract the archive before running its scripts or continuing the build process.

## 6. Build and test

Follow the instructions and scripts included in the exported project. Install any dependencies required by the selected runtime, then build and test the resulting application on the intended Windows environment.

## Tips

- Keep a backup of the original website before packaging.
- Test websites that depend on remote services or server-side code separately; a static HTML package does not automatically provide a backend server.
- Check local asset paths and test navigation after packaging.
- Do not include secrets or private credentials in files you import.

## Troubleshooting

If an import or export does not behave as expected:
1. Reopen the source website in a browser and confirm it works.
2. Check that all required local files are included.
3. Try a smaller test project to isolate the issue.
4. Record the browser, operating system, selected target, and steps to reproduce when reporting a bug.
