# StockMaster Plugin Marketplace

This repository hosts the official plugin marketplace index for [StockMaster](https://github.com/frankljk/StockMaster).

## marketplace.json

The `marketplace.json` file contains the index of all available plugins. Each entry includes:

| Field | Description |
|-------|-------------|
| `id` | Unique plugin identifier |
| `name` | Technical name |
| `displayName` | User-friendly name |
| `version` | Semantic version |
| `description` | Short description |
| `author` | Plugin author |
| `category` | Plugin category (data, ai, browser, etc.) |
| `tags` | Search tags |
| `capabilities` | Permission capabilities (Read, Write, Interactive) |
| `sourceUrl` | Download URL for the plugin package |
| `manifestUrl` | URL to the plugin manifest |

## Contributing

To submit a plugin to the marketplace, open a Pull Request with your plugin entry added to `marketplace.json`.
