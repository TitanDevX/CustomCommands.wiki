# Installation Guide

## Requirements
- Spigot/Paper server (1.8 - 1.17)
- Java 8 or higher

## Installation Steps

1. Download the latest version of CustomCommands from the [Releases](https://github.com/yourusername/CustomCommands/releases) page.
2. Place the downloaded JAR file in your server's `plugins` folder.
3. Start your server to generate the configuration files.
4. Stop the server.
5. Configure your commands in the `plugins/CustomCommands/commands.yml` file.
6. (Optional) Configure messages in `plugins/CustomCommands/messages.yml`.
7. (Optional) Set up conditions in `plugins/CustomCommands/conditions.yml`.
8. Start your server again.

## Updating

1. Stop your server.
2. Delete the old JAR file from the `plugins` folder.
3. Place the new JAR file in the `plugins` folder.
4. Start your server (the plugin will update the configuration files if needed).

## Permissions

The plugin uses the following permission nodes by default:
- `customcommands.admin` - Gives access to all admin commands
- `customcommands.create` - Allows creating new commands
- `customcommands.reload` - Allows reloading the plugin configuration
- `customcommands.edit` - Allows editing existing commands

You can manage these permissions using a permission plugin like LuckPerms or PermissionsEx.
