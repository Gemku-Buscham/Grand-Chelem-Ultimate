# Editable game data

This folder contains JSON content files that can be edited locally with any text editor.

- `editable-game-data.json` is a starter content pack. It includes sample tracks, drivers, traits, car/powertrain settings, championship calendar and manager settings.
- In the game, open **Super Editor → Save → Export editable data** to export the complete live content pack.
- Edit that JSON file, then use **Import edited data** to apply it. The importer validates required fields before changing the active career.
- Career results and award history are preserved when importing a content pack. Use career-save export/import for full save backups.

Keep `format` as `UGCH_DATA_PACK` and `version` as `1`. Preserve field names and numeric types. Make a career backup before experimenting.
