# Open Source Minecraft Kit Configuration Project

Error Fix is an open source Minecraft kit plugin configuration project containing YAML settings for kit claiming, kit preview inventories, default kit displays, player data saving, optional MySQL storage, and a 36-slot kit selection inventory with starter and VIP kit entries.

## Install

1. Back up the existing configuration files for your compatible kit plugin.
2. Copy `config.yml` into the plugin's configuration directory.
3. Copy `inventory.yml` into the same configuration directory, or merge its `inventories` section with the existing inventory configuration.
4. Review the settings before starting the server.
5. If MySQL is required, enable it and replace the placeholder database values with your own secure database configuration. Do not publish credentials.
6. Start or restart the server so the plugin loads the configuration.

## Use

1. Open the configured kit inventory using the command or menu action provided by your installed kit plugin.
2. Use the `starter` and `vip` kit entries defined in `inventory.yml`.
3. Adjust kit behavior in `config.yml`, including kit previews, claim commands, inventory closing, cooldowns, permissions, sounds, and display items.
4. Add or change inventory slots using the plugin's supported inventory syntax.
5. Reload the plugin only if it officially supports configuration reloads; otherwise, restart the server after making changes.
6. Create the referenced kits through the plugin's kit management commands before players attempt to claim them.

---

More open source project projects by EnderDevelopment: https://github.com/EnderDevelopment

Project page: https://dash.enderdevelopment.com/community/a92ad4da-b0f8-407d-8acb-54d612e11b7c?utm_source=github&utm_medium=readme&utm_campaign=auto_publish&utm_content=a92ad4da-b0f8-407d-8acb-54d612e11b7c
