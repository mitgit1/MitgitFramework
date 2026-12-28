# MitgitFramework

> **Status: In Development (Alpha)**
> This framework is currently under active development. The API is subject to change. It is not recommended for production use until a stable `v1.0.0` release.

MitgitFramework is a lightweight, opinionated UI wrapper for PyQt5 designed to implement Material Design 3 (M3) principles. It abstracts the complexities of QSS (Qt Style Sheets) and custom event handling, providing a declarative API for building modern, responsive desktop applications.

The framework handles theme parsing via XML, dynamic widget rendering (including custom ripple animations), and provides a configuration-driven entry point using YAML.

## Navigation

[Header | ](#mitgitframework)
[Architecture Overview | ](#architecture-overview)
[Prerequisites | ](#prerequisites)
[Installation | ](#installation)

[Quick Start](#quick-start)
  - [1. Configuration](#1-configuration-mitgitfwconfigyml)
  - [2. Entry Point](#2-entry-point-mainpy)
  - [3. Application Logic](#3-application-logic-app_mainpy)

[Configuration Schema | ](#configuration-schema-mitgitfwconfigyml)
[API Documentation | ](#api-documentation)
[Theming System | ](#theming-system)
[License & Disclaimer | ](#license--disclaimer)
[History | ](#history)

## Architecture Overview

The framework is decoupled from the business logic of the application. It consists of the following core modules inside `src/` (exposed as the `MitgitFramework` package):

- `runner.py`: Bootstraps the `QApplication`, parses `mitgitfwconfig.yml`, initializes the theme engine, and executes the entrypoint function.
- `theme.py`: Parses XML theme files, maintains the global `COLORS` and `RADIUS` dictionaries, and generates the global QSS.
- `widgets.py`: Contains low-level custom-drawn primitives (`RippleButton`, `MaterialComboBox`).
- `components.py`: High-level, composite widgets (`Frame`, `Button`, `NavButton`, `Input`, `Checkbox`, `ComboBox`, `MaterialDialog`) that utilize the low-level primitives.
- `window.py`: Provides `FramelessWindow` and `TitleBar` for custom window decoration.
- `utils.py`: Utility helpers (`WorkerThread` for background tasks and `get_resource_path` for PyInstaller-safe asset resolution).

---

## Prerequisites

- Python 3.9+
- PyQt5
- PyYAML (for configuration parsing)

## Installation

Install in editable mode directly from the cloned repository:

```bash
pip install -e .
```

This installs `PyQt5` and `PyYAML` automatically and exposes `src/` as the `MitgitFramework` package (including bundled `themes/*.xml`).

Alternatively, if you prefer not to install it as a package, copy the `src/` directory into your project root and rename it to `MitgitFramework`, then install the dependencies manually:

```bash
pip install PyQt5 PyYAML
```

---

## Quick Start

### 1. Configuration (`mitgitfwconfig.yml`)

Create a YAML file in the root of your project:

```yaml
entrypoint: "app_main:setup"
window:
  title: "Mitgit App"
  width: 1024
  height: 768
  custom_frame: false
  icon: "assets/icon.ico"
theme: "md3"
qt_style: "Fusion"
```

### 2. Entry Point (`main.py`)

```python
from MitgitFramework import run

if __name__ == "__main__":
    run()  # or run("path/to/config.yml")
```

### 3. Application Logic (`app_main.py`)

```python
from MitgitFramework import Frame, Button, MaterialDialog

def setup(window):
    # Initialize root container
    root = Frame(variant="surface_container", padding=24, layout="vbox")

    # Create and bind an event to a button
    btn = Button("Initialize", variant="primary")
    btn.clicked.connect(lambda: MaterialDialog(window, "System", "Initialization complete.").exec_())

    root.add(btn)
    window.setCentralWidget(root)
```

---

## Configuration Schema (`mitgitfwconfig.yml`)

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `entrypoint` | `str` | *required* | Format: `"module_name:function_name"`. The function must accept a `QMainWindow` (or `FramelessWindow`) instance. |
| `window.title` | `str` | `"App"` | Application title. |
| `window.width` | `int` | `1100` | Default window width in pixels. |
| `window.height` | `int` | `700` | Default window height in pixels. |
| `window.custom_frame` | `bool` | `false` | If `true`, uses `FramelessWindow` with a custom title bar. If `false`, uses standard OS decoration. |
| `window.icon` | `str` | `None` | Relative path to the window icon. |
| `theme` | `str` | `"md3"` | Name of the built-in theme (e.g., `"md3"`) or a path to a custom `.xml` file. |
| `qt_style` | `str` | `"Fusion"` | Qt application style. `"Fusion"` is recommended for consistent QSS behavior. |

---

## API Documentation

All public symbols are exported directly from `MitgitFramework`.

### Runner

#### `run(config_path="mitgitfwconfig.yml")`
Loads the YAML configuration, creates the `QApplication`, loads the theme, initializes either `QMainWindow` or `FramelessWindow`, invokes the entrypoint function with the window instance, and starts the Qt event loop.

### Layout Containers

#### `Frame`
A stylized container widget with optional background, rounded corners, and border.

```python
Frame(
    parent=None,
    variant="surface_container",
    padding=15,
    layout="vbox",
    spacing=8,
    border=False
)
```

- `variant` (str): Background color token from the theme (e.g., `surface_container`, `surface_container_low`, `transparent`).
- `layout` (str): `"vbox"` for `QVBoxLayout`, or any other value (such as `"hbox"`) for `QHBoxLayout`.
- `border` (bool): If `True`, draws a 1px border using the `outline_variant` color.

**Methods:**
- `add(widget, stretch=0)`: Appends a widget to the frame's layout and returns `widget`.
- `add_layout(layout)`: Appends a nested layout.

### Input Components

#### `Button`
A button widget with a built-in material ripple effect on mouse press.

```python
Button(
    text="",
    variant="primary",
    parent=None,
    icon=None,
    border_radius=None
)
```

- `variant` (str):
  - `"primary"`: Theme primary color.
  - `"play"`: Custom green (`#3D891C`), usually for launch actions.
  - `"surface"`: Elevated surface color (`surface_container_high`).
  - `"danger"`: Theme error color.
  - `"text"` (or any other value): Fallback branch with transparent background and `primary` text color.
- `icon` (`QIcon`): Optional icon to prepend.
- `border_radius` (`int | None`): Optional override for corner radius; defaults to `RADIUS['small']`.

#### `Input`
A standard text input styled for M3.

```python
Input(placeholder="", parent=None)
```

#### `ComboBox`
A dropdown menu that overrides the native OS rendering to match the theme. Features custom item delegation and rounded popup.

```python
ComboBox(parent=None)
```

#### `Checkbox`
An animated checkbox that animates the fill state on toggle. Supports mutually exclusive grouping.

```python
Checkbox(text="", group_id=None, parent=None)
```

- `group_id` (str): If multiple checkboxes share the same `group_id`, checking one will automatically uncheck the others (mimicking radio button behavior while retaining checkbox visuals).

### Navigation

#### `NavButton`
A specialized button designed for side navigation rails.

```python
NavButton(text="", icon=None, parent=None)
```

Renders an icon centered in a capsule (when active) with text positioned below. `setCheckable(True)` and `setAutoExclusive(True)` are automatically enabled in `__init__`.

### Dialogs

#### `MaterialDialog`
An in-app modal overlay. Instead of spawning a new OS window, it renders a semi-transparent scrim over the parent window and displays a centered card.

```python
MaterialDialog(
    parent,
    title,
    text,
    is_confirm=False
)
```

- Returns a `QDialog` instance. Use `.exec_()` to block execution.
- `is_confirm` (bool): If `True`, renders "Yes" and "No" buttons. If `False`, renders a single "OK" button.

### Other Exports

The following symbols are also exported from `MitgitFramework`:

- `COLORS`, `RADIUS`: Global dictionaries populated by `load_theme(...)`.
- `load_theme(theme_name_or_path="md3")`: Loads a built-in theme by name or a custom theme from an `.xml` path.
- `get_global_stylesheet()`: Returns the rendered QSS string with placeholders resolved.
- `RippleButton(text="", parent=None, border_radius=10)`: Low-level button with ripple animation.
- `MaterialComboBox(parent=None)`: Low-level custom-styled combo box.
- `FramelessWindow(title="App", icon=None)` and `TitleBar(window, title="App")`: Custom frameless window and draggable title bar.
- `WorkerThread(func, *args, **kwargs)`: `QThread` wrapper emitting `finished(object)` and `error(str)`.
- `get_resource_path(relative_path)`: Resolves asset paths both normally and inside PyInstaller bundles (`sys._MEIPASS`).

---

## Theming System

Themes are defined via XML files. The framework ships with `src/themes/md3.xml` (Material Design 3 Dark).

### XML Structure

```xml
<?xml version="1.0" encoding="UTF-8"?>
<theme name="Material Design 3">
    <colors>
        <color name="primary">#D0BCFF</color>
        <color name="surface">#141218</color>
        <!-- Define all required color tokens here -->
    </colors>
    <radius>
        <value name="extra_small">4</value>
        <value name="small">8</value>
        <value name="medium">12</value>
        <value name="large">16</value>
        <value name="extra_large">28</value>
    </radius>
    <template><![CDATA[
        QWidget {
            background-color: {surface};
            color: {on_surface};
        }
        QPushButton {
            border-radius: {radius_small}px;
        }
    ]]></template>
</theme>
```

### Placeholder Resolution

During boot, the framework iterates through the `<colors>` and `<radius>` nodes. It then parses the `<template>` block and replaces all occurrences of `{token_name}` with the corresponding value.

*Note: Unlike Python's `.format()` or Jinja2, the substitution engine only replaces exact bracket matches (e.g., `{surface}`). It does not interfere with CSS block syntax (e.g., `QWidget { ... }`).*

### Loading a Custom Theme

Specify the path in the configuration file:

```yaml
theme: "path/to/custom_theme.xml"
```

Or load it manually in code:

```python
from MitgitFramework import load_theme, get_global_stylesheet

load_theme("path/to/custom_theme.xml")
app.setStyleSheet(get_global_stylesheet())
```

---

## License & Disclaimer

This project is licensed under the GPLv3 License.

**PyQt5 Licensing Notice:** PyQt5 is dual-licensed under the GPLv3 and a commercial license from Riverbank Computing. By using this framework (which relies on PyQt5), your application must also comply with the GPLv3 (meaning your application must be open-source) unless you purchase a commercial PyQt5 license. If you require closed-source distribution, consider porting this framework to PySide6 (LGPL).

## History:

- 1. ### Just For Fun
     One evening, I was sitting at my PC and, to put it mildly, had nothing to do. I was scrolling through old chats and remembered the Minecraft [launcher](https://github.com/looztm/INLauncher). He had abandoned the project about eight months ago because it was written in Flet, which was in beta and was on its way to release; my friend was afraid that a lot would change in the API and decided to shelve the project until better times. I decided to take it on.

- 2. ### Engineering form and design boom.
     Half an hour later, the prototype was ready, but it was truly eye-searing, even though it was functional. I started working on the design because I liked Flet's design. I started googling what it was called: it returned Material Design 3 by Google. I implemented it; but at that moment I realized that everything was bad, since I had no unified API — the checkboxes were simply simulated and hardcoded into a specific class. I created a new folder — MitgitFramework.

- 3. ### «Present day.»
     I somehow got it working. I uploaded the files. There’s nothing more to say.
