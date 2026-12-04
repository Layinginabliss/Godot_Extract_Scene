# Extract Scene

A Godot Editor addon that lets you extract a selected node and its children into a new independent scene with a single right-click.

## Features

- Extract a selected node and its entire child hierarchy.
- Automatically creates a new folder beside the current scene.
- Copies attached GDScript files into the new folder.
- Supports built-in scripts by saving them as separate `.gd` files.
- Preserves node hierarchy, groups and signals.
- Automatically assigns ownership to the extracted scene.
- Generates unique folder and script names to avoid overwriting existing files.

## How to Use

1. Open your scene in the Godot editor.
2. Right-click the node you want to extract in the Scene dock.
3. Select **Extract as New Scene**.
4. The addon creates a new folder beside your current scene containing the extracted `.tscn` and copied scripts.

![How to use Extract Scene](docs/how-to-use.png)

## Important Limitations

**This addon currently extracts nodes and scripts only.**

- Mesh resources are not copied.
- Packed scenes are not copied.
- Other external resources are not independently collected or copied.

The extracted scene may still reference resources from the original project.

## Installation

1. Download or clone this repository.
2. Copy the `addons/extract_scene` folder into your Godot project's `addons` directory.
3. Open Godot.
4. Go to **Project → Project Settings → Plugins**.
5. Enable **Extract Scene**.

## Requirements

- Godot 4.6 +
- EditorPlugin support

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
