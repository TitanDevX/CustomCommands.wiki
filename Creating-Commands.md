# Creating Commands

## Basic Command Structure

Each command is defined in the `commands.yml` file with the following basic structure:

```yaml
CommandName:
  Aliases: ["alias1", "alias2"]  # Optional
  Permission: "your.permission"    # Optional
  Description: "Command description" # Optional
  Cooldown: 10                    # In seconds, optional
  ExecuteCommands:
    - "command1"
    - "command2"
  ReplyMessages:
    - "&aMessage to send to the player"
```

## Command Tags

You can control who executes the commands using these tags:

- `[CONSOLE]` - Command will be executed by the console
- `[ALL_ONLINE]` - Command will be executed by every online player
- `[ALL_ONLINE_CONSOLE]` - Command will be executed for every online player by console
- `[PLAYER]` - Command will be executed by the player
- `[PLAYER_CERTAIN][player_name]` - Executes command by a specific player

## Examples

### Simple Command
```yaml
Welcome:
  Description: "Sends a welcome message"
  ExecuteCommands:
    - "say Welcome to the server!"
  ReplyMessages:
    - "&aWelcome message sent to everyone!"
```

### Command with Arguments
```yaml
Pay:
  Permission: "economy.pay"
  Description: "Pay another player"
  ExecuteCommands:
    - "eco take {player} {arg:1}"
    - "eco give {arg:0} {arg:1}"
  ReplyMessages:
    - "&aYou have paid &6{arg:0} &a${arg:1}"
    - "[SEND_OTHER][{arg:0}]&aYou received &6${arg:1} &afrom {player}"
```

### Command with Cooldown
```yaml
Heal:
  Cooldown: 60
  ExecuteCommands:
    - "[PLAYER] heal"
  ReplyMessages:
    - "&aYou have been healed!"
```

## Placeholders

You can use the following placeholders in your commands and messages:

- `{player}` - Name of the command sender
- `{arg:0}`, `{arg:1}`, etc. - Command arguments (0-based index)
- `{oplayer}` - Name of the player when using broadcast or ALL_ONLINE tags

## Best Practices

1. Always include a permission node for commands that should be restricted
2. Use cooldowns for commands that could be spammed
3. Provide clear feedback messages for players
4. Test commands thoroughly before using them on a production server
