# Development Guide

This document is for contributors and maintainers of the `bobby-theme` VS Code extension.

## Repository Structure

- `package.json` — extension metadata and version.
- `themes/bobby-color-theme.json` — the theme definition used by VS Code.
- `LICENSE` — project license.
- `README.md` — user-facing theme documentation.
- `DEVELOPMENT.md` — this developer guide.

## Local Development

1. Clone the repository:
   ```bash
   git clone https://github.com/modib/bobby-theme.git
   cd bobby-theme
   ```

2. Open the folder in Visual Studio Code.

3. Install dependencies if needed:
   ```bash
   npm install
   ```

4. Press `F5` to launch a new Extension Development Host window.

5. In the host window, open **Color Theme** (`Ctrl+K Ctrl+T` / `Cmd+K Cmd+T`) and select **Bobby**.

6. Edit `themes/bobby-color-theme.json` and reload the window to preview changes.

## Theme Changes

- Use `themes/bobby-color-theme.json` for all color and token updates.
- Keep the theme name and metadata in `package.json` synchronized with the release version.
- For user-facing changes, update `README.md` only with theme details, not development steps.

## Packaging

Make sure `vsce` is installed globally:

```bash
npm install -g vsce
```

Package the extension:

```bash
vsce package
```

The output file will be `bobby-<version>.vsix`.

## Publishing

1. Increase the version number in `package.json`.
2. Run `vsce package` to generate the VSIX file.
3. Publish using:
   ```bash
   vsce publish -p <PERSONAL_ACCESS_TOKEN>
   ```

## Versioning

- Use semantic versioning for releases.
- Keep user-facing version notes in `README.md` under the **Current Version** section.

## Notes

- Keep `README.md` user-focused: installation, theme overview, palette, and support.
- Move any technical or build-related details to `DEVELOPMENT.md`.
- Preserve the theme name and `label` in `package.json` when updating versions.
