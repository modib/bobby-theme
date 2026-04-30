# Bobby - A VSCode Theme

A vibrant dark theme for Visual Studio Code based on the Aci color palette. Features neon colors on a deep blue background for a modern, eye-catching coding experience.

## Colors

- **Background**: `#0d1926` (Deep blue)
- **Foreground**: `#b4e1fd` (Light blue)
- **Pink**: `#ff0883`
- **Green**: `#83ff08`
- **Orange**: `#ff8308`
- **Blue**: `#0883ff`
- **Purple**: `#8308ff`
- **Cyan**: `#08ff83`

## Installation

1. Open **Extensions** sidebar in VS Code (`Ctrl+Shift+X` or `Cmd+Shift+X`)
2. Search for **Bobby**
3. Click **Install**
4. Go to **Code > Preferences > Color Theme** (`Ctrl+K Ctrl+T` or `Cmd+K Cmd+T`)
5. Select **Bobby**

## Screenshots

*Screenshots coming soon*

## Color Palette

| Role | Color |
|------|-------|
| Background | ![#0d1926](https://via.placeholder.com/15/0d1926/000000?text=+) `#0d1926` |
| Foreground/Text | ![#b4e1fd](https://via.placeholder.com/15/b4e1fd/000000?text=+) `#b4e1fd` |
| Strings | ![#ff0883](https://via.placeholder.com/15/ff0883/000000?text=+) `#ff0883` |
| Keywords | ![#08ff83](https://via.placeholder.com/15/08ff83/000000?text=+) `#08ff83` |
| Functions | ![#83ff08](https://via.placeholder.com/15/83ff08/000000?text=+) `#83ff08` |
| Variables | ![#8308ff](https://via.placeholder.com/15/8308ff/000000?text=+) `#8308ff` |
| Types/Classes | ![#1e8eff](https://via.placeholder.com/15/1e8eff/000000?text=+) `#1e8eff` |
| Numbers | ![#ff8308](https://via.placeholder.com/15/ff8308/000000?text=+) `#ff8308` |
| Comments | ![#8e1eff](https://via.placeholder.com/15/8e1eff/000000?text=+) `#8e1eff` |

## Features

- Carefully selected colors for optimal readability
- Support for common programming languages
- Matching UI theme elements
- Dark, easy-on-the-eyes background

## Based On

This theme is based on the [Aci theme](https://github.com/ziyenano/Guake-Color-Schemes/blob/master/themes/aci.theme) originally created for Guake terminal.

## Development

To test and modify the theme locally:

1. Clone this repository:
   ```bash
   git clone https://github.com/modib/bobby-theme.git
   cd bobby-theme
   ```

2. Open the folder in Visual Studio Code.

3. Press `F5` to launch a new **Extension Development Host** window.

4. In the new window, open **Code > Preferences > Color Theme** (shortcut: `Ctrl+K Ctrl+T` on Windows/Linux, `Cmd+K Cmd+T` on macOS) and select **Bobby** to preview the theme.

5. Make changes to `themes/bobby-color-theme.json` to adjust colors. Reload the Extension Development Host window to see updates.

## Publishing

### Prerequisites
- [Node.js and npm](https://nodejs.org/) installed
- [vsce](https://github.com/microsoft/vscode-vsce) (VSCode Extensions CLI) installed globally:
  ```bash
  npm install -g vsce
  ```
- A publisher account on the [VSCode Marketplace](https://marketplace.visualstudio.com/manage)
- A Personal Access Token (PAT) with `Marketplace (manage)` scope, created at [dev.azure.com](https://dev.azure.com/)

### Steps to Publish
1. Update the version number in `package.json` following [Semantic Versioning](https://semver.org/).

2. Package the extension into a `.vsix` file:
   ```bash
   vsce package
   ```

3. Publish to the VSCode Marketplace:
   ```bash
   vsce publish -p <your-personal-access-token>
   ```

4. (Optional) Create a release on GitHub with the generated `.vsix` file attached.

## License

MIT - see [LICENSE](LICENSE) file for details.

## Feedback

If you have suggestions or find any issues, please file them on the [GitHub repository](https://github.com/modib/bobby-theme/issues).
