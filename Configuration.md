# Configuration

## Main Configuration (config.yml)

The main configuration file contains the following options:

```yaml
# Enable debug mode for troubleshooting
Debug: false

# When enabled, the plugin will override commands from other plugins
# that have the same command name as your custom commands
Override_Other_Commands: false
```

## Messages (messages.yml)

Customize the plugin's messages in this file. Available placeholders:
- `{usage}` - Shows command usage
- `{label}` - Main command label
- `{sublabel}` - Subcommand label
- `{description}` - Command description
- `{arg}` - Command argument
- `{time}` - Remaining time (for cooldowns)
- `{cmdUses}` - Maximum allowed command uses

### Available Messages:

```yaml
# Permission denied message
No_Perms: "&cYou don't have permission to do this."

# Command usage message
Usage: "&cUsage: {usage}."

# Error when console tries to use a player-only command
Must_Be_Player: "&cOnly players can use this command."

# Error when a player tries to use a console-only command
Must_Be_Console: "&cThis command can only be executed from the console!"

# Help command format
Help_Message:
  Header:
    - "&b----------------------------------------------------"
    - "               &3&lCustomCommands Sub Commands"
    - ""
  Each: "&8/{label} &7{sublabel} {usage}&8: &7{description}"
  Footer:
    - ""
    - "&b----------------------------------------------------"

# Player not found message
Player_Is_Not_Online: "&cPlayer {arg} is not online!"

# Command usage limit reached
Cannot_Use_Command_Limited: "&4You are not allowed to run this command more than {cmdUses} times!"

# Cooldown messages
Cooldown: "&4&lERROR &cplease wait {time}!"
You_Can_Use_This_Command_In: "&cYou can use this command again in {time}."
```

## Conditions (conditions.yml)

Conditions allow you to add requirements to your commands. The format is:

```yaml
# Unique condition ID (number):
1:
  # Condition type and expression
  Condition: "type: expression"
  # Message to show if condition fails (optional)
  Message: "Error message"
```

### Available Condition Types:

1. **PlaceholderAPI Integer Check**
   ```yaml
   Condition: "papi_int: %placeholder% operator value"
   # Example: Check if player level is at least 10
   Condition: "papi_int: %player_level% >= 10"
   ```

2. **PlaceholderAPI String Check**
   ```yaml
   Condition: "papi_string: %placeholder% operator 'value'"
   # Example: Check player name
   Condition: "papi_string: %player_name% = 'TitanDev'"
   ```

3. **PlaceholderAPI Boolean Check**
   ```yaml
   Condition: "papi_boolean: %placeholder% = true/false"
   # Example: Check if a custom PAPI placeholder is true
   Condition: "papi_boolean: %vault_has_permission_some.permission% = true"
   ```

4. **Permission Check**
   ```yaml
   Condition: "has_permission: permission.node"
   # Example: Check if player has a specific permission
   Condition: "has_permission: myperms.perm"
   ```

### Using Arguments in Conditions

You can reference command arguments in conditions using `{arg:N}` where N is the argument index (1-based):

```yaml
# Check if first argument equals 'me'
Condition: "papi_string: {arg:1} = 'me'"

# Check if second argument is greater than 5
Condition: "papi_int: {arg:2} > 5"
```

### Example Conditions

```yaml
# Check if player has at least 10 levels
1:
  Condition: "papi_int: %player_level% >= 10"
  Message: "You must have at least 10 levels!"

# Check if player has a specific permission
2:
  Condition: "has_permission: myperms.vip"
  Message: "You need VIP to use this command!"
```
