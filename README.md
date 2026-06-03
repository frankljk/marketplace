# StockMaster Plugin Marketplace

Official curated plugin marketplace for [StockMaster](https://github.com/frankljk/StockMaster).

## Architecture

This repository follows the Codex-compatible marketplace format. StockMaster clones this repo locally and reads plugin content directly from the filesystem.

### Directory Structure

```
marketplace/
+-- marketplace.json          # Codex-format index (main registry)
+-- plugins/
|   +-- build-web-apps/
|   |   +-- .stockmaster-plugin/plugin.json
|   |   +-- SKILL.md
|   +-- analyzing-electronic-components/
|   +-- docx/
|   +-- imagegen/
|   +-- pdf/
|   +-- pptx/
|   +-- skill-creator/
|   +-- skill-installer/
|   +-- xlsx/
+-- marketplace-v1.json       # Legacy HTTP-format index (deprecated)
```

### Marketplace.json Format

Each plugin entry:
| Field | Description |
|-------|-------------|
| name | Unique plugin identifier |
| source | ``{ source: "local", path: "./plugins/<name>" }`` |
| policy | ``{ installation: "AVAILABLE", authentication: "NONE" }`` |
| category | Category (development, productivity, etc.) |

## Available Plugins

| Plugin | Category | Description |
|--------|----------|-------------|
| build-web-apps | Development | Web app builder with React/Next.js/Vue support |
| analyzing-electronic-components | Engineering | Electronic component MPN research & comparison |
| docx | Productivity | Word document creation/editing |
| imagegen | Creative | AI image generation |
| pdf | Productivity | PDF manipulation toolkit |
| pptx | Productivity | PowerPoint creation/editing |
| skill-creator | Development | Create new agent skills |
| skill-installer | Development | Install skills from GitHub |
| xlsx | Productivity | Excel spreadsheet toolkit |

## Contributing

To submit a plugin, open a Pull Request adding your plugin directory under ``plugins/`` with a valid ``.stockmaster-plugin/plugin.json`` manifest.
