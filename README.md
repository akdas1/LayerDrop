# LayerDrop .✦ ݁˖
✦ &nbsp;Created by [@akdas1](https://github.com/akdas1) on Github.

A lightweight, open-source ScriptUI panel for fast, clutter-free layer creation in Adobe After Effects.

## Description

LayerDrop is a dockable panel built to speed up workflows, letting you add the most essential layers with one click without digging through menus or memorizing keyboard shortcuts.

<img src="preview.png" alt="LayerDrop Panel" width="357">

### Supported Layers

* Adjustment: including One Frames
* Null Objects
* Cameras
* Solids

Buttons automatically match composition or layer times, trigger layer-specific actions like parenting in Null layers, and add "one framers" to the CTI.

**Note:** There are many tools just like this, and you should find which one works best for you. I made this primarily because I needed a simple customized experience, so I posted this in case it helps others.

## Getting Started

### Installation

Download the [latest release](https://github.com/akdas1/LayerDrop/releases) here. Alternatively, click Releases on the right sidebar.

### Option 1: Built-in Installer (Recommended)
1. Open After Effects.
2. Go to **File > Scripts > Install ScriptUI Panel...**
3. Select the `LayerDrop.jsx` file and click **Open**.
4. Restart After Effects.

### Option 2: Manual Installation
Copy the script file into After Effects' `ScriptUI Panels` folder:

* **Windows:**
  `C:\Program Files\Adobe\Adobe After Effects <version>\Support Files\Scripts\ScriptUI Panels\`

* **macOS:**
  `/Applications/Adobe After Effects <version>/Scripts/ScriptUI Panels/`

### Run ⋆˙⟡
1. Restart After Effects.
2. Open the panel via **Window > LayerDrop** (scroll down).
3. Drag to dock the panel and toggle the available buttons below within your project:

    `Adjust` &nbsp;`Null` &nbsp;`Solid` &nbsp;`Frame` &nbsp;`Camera`

## Help
Feel free to open an [issue ticket](https://github.com/akdas1/LayerDrop/issues) if you have problems with the script. I'll do my best to look into it.

## Version History

#### v1.0 Initial Release  .✦ ⋆
Added primary buttons: **Adjustment, Null, Solids, Frames, and Camera** built on Adobe's Scripting API and Layer Collection methods.

## .✦ ⋆ License
Released under the [MIT License](LICENSE). This script is provided "as is" without any warranty—use at your own risk.
