
# Create your first Custom Command

 You can create commands from in-game by executing the command `/cuc createCommand <lable>`, but the command the actual command can be configured from the config (commands.yml) in its own section.
Execute the command and you will see this in your commands.yml now:

### When you first create command it should look like this:
```yaml
# Your command label goes here.
Label:

  # Your command aliases so players can do /excmd instead of typing whole /exmaplecommand.
  Aliases: ['excmd']

  # permission node, only people with this permission will be able to use this command.
  Permission: 'mypermission.example'

  # Command description, completely optional.
  Description: "Custom commands example command."

  # Required args, will be shown in the usage message between < and > and is required..
  # in this case: /examplecommand <example player>
  # the ':OnlinePlayer' suffix is to make plugin check if the given arg is an online player.
  # valid suffixes are: num, offlinePlayer, onlinePlayer.
  RequiredArgs: ['example player:OnlinePlayer']

  # Optiona args, will be shown in the usage message between [ and ] and is not required..
  # in this case: /examplecommand [example optional player]
  OptionalArgs: ['example optional player']

  # Who can use players, console or all!
  Who_Can_Use_Command: all

  # Commands will be executed when this command used.
  # If this command sender is player, commands starting with / will be executed as the player.
  # If the command sender is console, commands starting with / will be ignored.
  # You can use given args like this {arg:<number>}.
  # For example, if this executed command like this '/examplecommand player1 player2', {arg:0} is player1
  # and {arg:1} is player2.
  # do note if you use optional args in execute commands and is not provided the command will be ignored.
  # You can also use {player} for player name.
  ExecuteCommands:
    - 'give {arg:0} diamond'
    - 'give {arg:1} gold_ingot'

  # Messages will be sent to sender as a reply.
  # Like execute commands, you can use {arg:<number} variable(s).
  # And {player} for player name.
  ReplyMessages:
    - '&bYou have given {arg:0} a diamond!'
    - '&6You have also given {arg:1} a gold ingot!'
```

Great! you have created your own first command with your own label with custom commands.

Now you might need to add a shorter 'alias' to the command so that it's easier for players to use it.
This can be done by changing the Aliases list.

### Adding & Changing Command Aliases

Let's say for example you want to create a command that teleport player to the market warp. 
In this case, custom commands is helpful you can just create a /market command that execute `/warp market` for the player.
But /market is very long work for the players to type every time they want to go the market, so how do we make it so if they type /mar or /ma or /market they execute the same /market command? Using command aliases.

Now in your config, there is a list of text called 'Aliases' every word you put on here will represent an alias for the command, so when the players type any of these aliases it will execute the main command for them. like so:
```
Market:
  Aliases: 
   - mar
   - ma
```

### Command Permission
Now you might want to create an admin only command, in this case just specify the admin permission in the 'Permission' option. like so:
```
Market:
 Permission: 'market.warp'
```
Now this will allow only players with 'market.warp' permission to execute the command.

### Command Users
Commands in minecraft can only be executed by players and console, but a console should not be able to use the /market command right?
You can make that easily with the `Who_Can_Use_Command` option. Which accepts either players, console or all.
Like so:
```
Market:
 Who_Can_Use_Command: 'players'
```
This will let players only to execute the command and not console.

### Reply Messages & Execute commands.
Now let




