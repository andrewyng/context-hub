---
name: shell-extensions
description: Create a GNOME Shell 48 extension in JavaScript, manage a panel indicator and its signals, and package it with gnome-extensions.
metadata:
  languages: "javascript"
  versions: "48.7"
  revision: 1
  source: community
  tags: "gnome,gnome-shell,extensions,gjs,javascript,panel"
  updated-on: "2026-12-26"
---

# GNOME Shell extensions

GNOME Shell loads `extension.js` into its own process. Shell supplies `global`
and the `resource:///org/gnome/shell/` modules. A standalone `gjs -m` process
cannot load this example. For standalone modules, use `chub get gnome/gjs --lang js`.

## Show the workspace count in the panel

Create a directory named `workspace-count@example.org` with the two files below.
Use the same UUID for the directory, metadata and CLI commands. This example
targets Shell 48 and uses the ES module layout introduced in Shell 45.

### `metadata.json`

```json
{
  "uuid": "workspace-count@example.org",
  "name": "Workspace Count",
  "description": "Display the number of workspaces in the top panel.",
  "shell-version": ["48"]
}
```

`shell-version` lists compatible Shell major versions as strings. Check the
desktop version with `gnome-shell --version` before installing.

### `extension.js`

```js
import Clutter from 'gi://Clutter';
import St from 'gi://St';
import {Extension} from 'resource:///org/gnome/shell/extensions/extension.js';
import * as Main from 'resource:///org/gnome/shell/ui/main.js';
import * as PanelMenu from 'resource:///org/gnome/shell/ui/panelMenu.js';

export default class WorkspaceCount extends Extension {
    enable() {
        const manager = global.workspace_manager;
        const label = new St.Label({y_align: Clutter.ActorAlign.CENTER});
        const refresh = () => {
            label.text = `Workspaces: ${manager.get_n_workspaces()}`;
        };

        this._indicator = new PanelMenu.Button(0, this.metadata.name, true);
        this._indicator.reactive = false;
        this._indicator.add_child(label);
        Main.panel.addToStatusArea(this.uuid, this._indicator);
        this._changedId = manager.connect('notify::n-workspaces', refresh);
        refresh();
    }

    disable() {
        global.workspace_manager.disconnect(this._changedId);
        this._changedId = null;
        this._indicator.destroy();
        this._indicator = null;
    }
}
```

`enable()` reads the initial count and subscribes to changes. The workspace
manager outlives the indicator, so `disable()` disconnects its handler before
destroying the actor. Keep these side effects out of module scope so the
extension can be disabled and enabled again in the same session.

## Pack and verify

From the directory **containing** `workspace-count@example.org/`, run:

```sh
gnome-extensions pack ./workspace-count@example.org
unzip -l workspace-count@example.org.shell-extension.zip
```

Check that `metadata.json` and `extension.js` are at the archive root. Packing
checks the bundle layout. To test the UI, install the archive as the desktop
user in a GNOME Shell 48 test session:

```sh
gnome-extensions install workspace-count@example.org.shell-extension.zip
```

Log out and back in so Shell discovers the extension, then run:

```sh
gnome-extensions enable workspace-count@example.org
gnome-extensions info workspace-count@example.org
```

Check that the count changes when a workspace is added or removed. Switching
between existing workspaces should leave the count alone. Run
`gnome-extensions disable workspace-count@example.org` and check that the
label disappears. Enable it again and verify that only one label appears.

## References

- [Extension layout and metadata](https://gjs.guide/extensions/overview/anatomy.html)
- [GNOME Shell development guide](https://gjs.guide/extensions/development/creating.html)
- [Workspace manager API](https://mutter.gnome.org/meta/class.WorkspaceManager.html)
- [Extension lifecycle and cleanup](https://gjs.guide/extensions/review-guidelines/review-guidelines.html)
- [gnome-extensions commands](https://manpages.debian.org/trixie/gnome-shell/gnome-extensions.1.en.html)
