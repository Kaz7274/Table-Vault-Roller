# Table Vault Roller

Switch between spreadsheets, filter entries, and roll dice inside Obsidian.

- **Source files:** `fantasy-armory.xlsx`, `Loot Table1.xlsx`, `Creature_Loot.xlsx`
- **Bundled rows:** 2679
- **Plugin ID:** `table-vault-roller`
- **Version:** 1.0.0

## Included spreadsheets

- **Armory & Loot** (fantasy-armory.xlsx · 30 rows · 9 columns)
- **Alchemical Reagents** (fantasy-armory.xlsx · 12 rows · 7 columns)
- **Items** (Loot Table1.xlsx · 1070 rows · 11 columns)
- **Form Submissions** (Loot Table1.xlsx · 29 rows · 10 columns)
- **Creature Loot** (Creature_Loot.xlsx · 1538 rows · 4 columns)

## New Spreadsheet Recommended Format

- **Creature Loot** Quantity - Item - Description - Creature
- **General Items** Item, Description, Est. Value, Rarity, Weight, Category, Properties, Requirements, Author, Rarity Number (optional)

## Installation

1. Unzip the downloaded archive so you have a folder named `table-vault-roller` containing `manifest.json`, `main.js`, and `styles.css`.
2. Copy that folder into your Obsidian vault at:
   ```
   <Your Vault>/.obsidian/plugins/table-vault-roller/
   ```
   *(On macOS and Linux, `.obsidian` is a hidden folder. Press `Cmd + Shift + .` in Finder or enable hidden files in your file manager.)*
3. In Obsidian, open **Settings -> Community plugins**.
4. Disable **Restricted mode** if prompted, click the **Reload plugins** button, and toggle **Table Vault Roller** on.
5. **Updating an existing install:** replace the existing `table-vault-roller` folder instead of creating a duplicate copy, check that the version shown in Community plugins matches the latest version, and toggle the plugin off and back on (or restart Obsidian).

## Usage

- Use the **dropdown** at the top of the plugin pane to switch between spreadsheets—each keeps its own column format, filters, and dice setup.
- Click the **dice icon** in the left ribbon (if enabled), or open the Command Palette (`Ctrl/Cmd + P`) and run:
  - `Table Vault Roller: Open roller pane`
  - `Table Vault Roller: Open quick roll modal`
  - `Table Vault Roller: Roll and insert into active note`
  - `Table Vault Roller: Roll and copy Markdown`
  - `Table Vault Roller: Open spreadsheet editor`
  - `Table Vault Roller: Toggle dark mode`
- Switch to the **Spreadsheet** tab inside the plugin to add, edit, or remove items (saved automatically in `data.json`), export/import CSV files, click **Add CSV table** to add a new spreadsheet with any column format directly in Obsidian, or reset a bundled table back to its original rows.
- Click the **Dark / Light** button in the plugin header or change **Color theme** under **Settings -> Table Vault Roller** to force Dark mode, Light mode, or match your Obsidian theme.
- Adjust default dice sides, mapping mode, insert format, and callout type under **Settings -> Table Vault Roller**.

## Sources
- One Loot Table to Rule Them All from The Solution Hole
- https://solutionhole.wordpress.com/2016/08/15/the-one-loot-table-to-rule-them-all/
- Creature Loot PDF from GM Binder
- https://www.gmbinder.com/share/-L9zV7_eIrs3bqQ_cNd5
