# Darth Vador Imperial Theme

A deep-black Visual Studio Code theme inspired by Darth Vader, his armor, and the stark control panels of the Galactic Empire.

The theme began as a Fish terminal color scheme and carries the same focused palette throughout the VS Code interface, editor, syntax highlighting, integrated terminal, Git decorations, and diagnostics.

## Features

- Command-deck black editor and interface backgrounds
- Sith red keywords, errors, active elements, and cursor
- Imperial life-support blue functions, operators, links, and information states
- White and silver text for strong readability
- Muted grey comments and secondary interface elements
- Matching integrated-terminal ANSI colors
- Semantic highlighting for modern language extensions

## Imperial palette

| Color | Hex | Role |
| --- | --- | --- |
| Sith red | `#FF0000` | Keywords, errors, cursor, and active accents |
| Bright red | `#FF5555` | Constants, warnings, and secondary accents |
| Life-support blue | `#00A6B2` | Functions, operators, links, and Git changes |
| White | `#FFFFFF` | Strong foreground text and type names |
| Silver | `#DDDDDD` | Primary editor text and parameters |
| Light grey | `#BBBBBB` | Strings and secondary text |
| Dark grey | `#555555` | Comments and inactive elements |
| Command-deck black | `#080808` | Editor and terminal background |

## Installation

### From a VSIX file

1. Download or build `darth-vador-theme-0.0.1.vsix`.
2. Open the Extensions view in VS Code.
3. Select the **Views and More Actions** menu (`...`).
4. Choose **Install from VSIX...** and select the file.

You can also install it from a terminal:

```bash
code --install-extension darth-vador-theme-0.0.1.vsix
```

Then open **Preferences: Color Theme** from the Command Palette and select **Darth Vador**.

## Development

Clone the repository and open it in VS Code:

```bash
git clone https://github.com/lothus/vador-imperial-theme.git
cd vador-imperial-theme
code .
```

Press `F5` to launch an Extension Development Host, then select **Darth Vador** from **Preferences: Color Theme**.

Build a new VSIX package with:

```bash
npx --yes @vscode/vsce package
```

## Repository

[github.com/lothus/vador-imperial-theme](https://github.com/lothus/vador-imperial-theme)

> “The Force is with you, young Skywalker. But you are not a Jedi yet.”
