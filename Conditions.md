# Using Conditions

Conditions allow you to control when commands can be executed based on various criteria. The plugin supports several types of conditions that can be used to create powerful command restrictions.

## Available Condition Types

The plugin supports the following condition types:

1. **PAPI_INT** - Numeric comparison using PlaceholderAPI placeholders
2. **PAPI_STRING** - String comparison using PlaceholderAPI placeholders
3. **PAPI_BOOLEAN** - Boolean comparison using PlaceholderAPI placeholders
4. **HAS_PERMISSION** - Checks if a player has a specific permission

## Condition Syntax

Conditions are defined in the `conditions.yml` file with the following format:

```yaml
# Numeric comparison using PlaceholderAPI
1:
  Condition: "papi_int: %player_level% >= 10"
  Message: "You must be at least level 10!"

# String comparison using PlaceholderAPI
2:
  Condition: "papi_string: %player_name% = 'TitanDev'"
  Message: "You must be TitanDev to use this!"

# Boolean check using PlaceholderAPI
3:
  Condition: "papi_boolean: %vault_has_permission_some.permission% = true"
  Message: "You don't have the required permission!"

# Permission check
4:
  Condition: "has_permission: myperms.perm"
  Message: "You don't have the required permission!"
```

## Using Command Arguments in Conditions

You can reference command arguments in conditions using `{arg:N}` where N is the argument index (0-based):

```yaml
# Check if first argument equals 'me'
Condition: "papi_string: {arg:0} = 'me'"

# Check if second argument is greater than 5
Condition: "papi_int: {arg:1} > 5"
```

## Comparison Operators

For numeric comparisons (`papi_int`), you can use the following operators:
- `=` or `==` - Equal to
- `!=` - Not equal to
- `>` - Greater than
- `<` - Less than
- `>=` - Greater than or equal to
- `<=` - Less than or equal to

For string comparisons (`papi_string`), you can use:
- `=` or `==` - Equal to (case-sensitive)
- `!=` - Not equal to (case-sensitive)
- `~=` - Case-insensitive equals
- `!~=` - Case-insensitive not equals

## Using Conditions in Commands

To use a condition with a command, reference it by its ID in the `conditions.yml` file:

```yaml
MyCommand:
  ExecuteCommands:
    - "[If:1] say {player} is at least level 10!"
    - "[If:!1] say {player} needs to be at least level 10!"
  ReplyMessages:
    - "[If:2]&6Welcome back, TitanDev!"
    - "[If:!2]&7Welcome, {player}!"
```

## Best Practices

1. **Clear Error Messages**: Always provide clear messages when conditions fail
2. **Test Thoroughly**: Test conditions with various inputs before using them in production
3. **Use PlaceholderAPI**: Leverage PlaceholderAPI for complex conditions
4. **Combine Conditions**: Use multiple simple conditions instead of complex ones when possible
5. **Documentation**: Document your conditions in the `conditions.yml` file with comments

## Example Conditions

```yaml
# Check if player has at least 10 levels
1:
  Condition: "papi_int: %player_level% >= 10"
  Message: "You must be at least level 10!"

# Check if player has a specific permission
2:
  Condition: "has_permission: myperms.vip"
  Message: "You need VIP to use this command!"

# Check if player's name matches (case-sensitive)
3:
  Condition: "papi_string: %player_name% = 'TitanDev'"
  Message: "You must be TitanDev to use this command!"

# Check if a custom placeholder is true
4:
  Condition: "papi_boolean: %some_plugin_some_condition% = true"
  Message: "The condition was not met!"
```

## Troubleshooting Conditions

- **Placeholder not working**: Make sure PlaceholderAPI and the required expansion are installed
- **Condition always fails**: Check for typos in placeholder names and ensure the condition syntax is correct
- **Argument placeholders not working**: Ensure the command is being called with the correct number of arguments
- **Permission issues**: Verify the permission node exists and is assigned correctly
