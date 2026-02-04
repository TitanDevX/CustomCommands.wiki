
# Create your first Custom Command

 You can create commands from in-game by executing the command `/cuc createCommand <lable>`, but the command the actual command can be configured from the config (commands.yml) in its own section.
Execute the command and you will see this in your commands.yml now:

### Minimal Config
#### When you first create command it should look like this:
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
They are the actions that will happen when the command is executed.
You can make the plugin do other commands by the player, or by the console or all online players or even any online player when the command is executed.
By default if you add a command to the `ExecuteCommands` field it will make the console do that command whenever the customcommand is used, but you can use `Command Tags` to change that. These tags are explain here:
```'[CONSOLE]': command will be excuted by console.
'[ALL_ONLINE]': command will be executed BY every online player, variable '{oplayer} = other player we are executing the command by.
'[ALL_ONLINE_CONSOLE]': command will be executed for every online player BY console, variable '{oplayer} = other player we are executing the command for.
'[PLAYER]': command will be executed by the player.
'[PLAYER_CERTAIN][<player name>]': executes command by a specific player. <player name> can be a variable (like '{arg:x}').
```
Just put one of these tags **BEFORE** the command and it will do it's job. Here's an example of each one:

```
ExecuteCommands:
  - [CONSOLE]op {player} -> ops the player, this command will be run by console!
  - [ALL_ONLINE]say hi {player}, i'm {oplayer} -> this command will be executed by every other online player.
  - [ALL_ONLINE_CONSOLE]op {oplayer} -> ops every player online!
  - [PLAYER]openmenu kits -> this command will be executed by the player, makes him open the menu 'kits' for example.
  - [PLAYER_CERTAIN][{arg:0}]say hi -> arguments will be explained later.
```

Every text in the `ReplyMessages` list will be sent to the command sender when this command is used, by default messages are sent to the command sender, but you can also change that, by `Message Tags`! which are explain here:

```
'[BROADCAST]': makes it broadcast message to all online player. using {oplayer} for the other player's (that is receiving the message) name.
'[SEND_OTHER][<player>]': makes it sends the message to another player.```
```

Here's an example use of each one:
```
ReplyMessages:
  - '[BROADCAST]{player} has executed my cool command! you can also execute my cool command, {oplayer}!' -> this command will be broadcast to every online player.
  - '[SEND_OTHER][arg:0]hi there' -> will be explain later.
```

### Optional & Required Args
These are pretty simple. args are every text sender puts after the command label so for example if a player executed this command: 
`/give TitanDev apple 1`. `give` will be the label, and `TitanDev` will be the first argument (arg 0), and `apple` will be the second argument (arg 1),
And the `1` is the third argument (arg 2). 
CustomCommand allow you to have unlimited amount of args to use them in your `ReplyMessages` and `ExecuteCommands`, required arg is an arg that must be
given for the command to run properly (or else it will send an error message) while an optional arg is optional, the sender doesn't need to specify it.

You might also need to check whether an arg is a valid online/offline player, or a valid number. This can be achieved by using arg suffixes, these are (case sensitive) :
```
- OnlinePlayer: Checks if the arg is a name of an online player.
- OfflinePlayer: Checks if the arg is a name of a player, and if this player has joined the server before.
- num: Checks if the arg is a number (1, 2, 3, 4..)
```

These are used like this: `arg name:suffix`
w 






