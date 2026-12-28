# MitgitFramework Tutorial

> **Status: In Development (Alpha)**
> All examples below match the current API in `src/` (exposed as the `MitgitFramework` package).

This tutorial walks through setting up a project, writing `mitgitfwconfig.yml` and `main.py`, using every component in the framework, and building a complete multi-page desktop application.

## Navigation

[1. Project Setup | ](#1-project-setup)
[2. Entry Point (`main.py`) | ](#2-entry-point-mainpy)
[3. Component Examples | ](#3-component-examples)
[4. Background Tasks (`WorkerThread`) | ](#4-background-tasks-workerthread)
[5. Custom Themes | ](#5-custom-themes)
[6. Complete Example Application | ](#6-complete-example-application)

---

## 1. Project Setup

Install the framework in editable mode from the cloned repository:

```bash
git clone https://github.com/mitgit1/mitgitframework.git
cd mitgitframework
pip install -e .
```

Then create a separate folder for your app (do **not** name a subfolder inside your app `MitgitFramework`, or it will shadow the installed package):

```text
my_app/
├── mitgitfwconfig.yml
├── main.py
├── app_main.py
└── assets/
    └── icon.ico        # optional
```

### `mitgitfwconfig.yml`

```yaml
entrypoint: "app_main:setup"
window:
  title: "My Mitgit App"
  width: 1024
  height: 680
  custom_frame: true    # true = FramelessWindow, false = standard OS window
  icon: "assets/icon.ico"
theme: "md3"
qt_style: "Fusion"
```

---

## 2. Entry Point (`main.py`)

Minimal `main.py`:

```python
from MitgitFramework import run

if __name__ == "__main__":
    run()
```

Using a custom configuration file path:

```python
from MitgitFramework import run

if __name__ == "__main__":
    run("configs/dev.yml")
```

> **Note:** `run()` creates `QApplication`, applies `qt_style`, loads `theme`, builds the window, calls `entrypoint(window)`, and starts the Qt event loop.

---

## 3. Component Examples

### `Frame`

```python
from MitgitFramework import Frame, Button

card = Frame(variant="surface_container", padding=20, layout="vbox", spacing=10, border=True)
ok_btn = card.add(Button("Save", variant="primary"))  # add() returns the widget
