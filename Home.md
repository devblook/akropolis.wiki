# Akropolis

Welcome to the Akropolis wiki! This wiki is a work in progress, so don't expect to see a lot here.

## How to

### Install

To use this plugin just a grab a binary from the [releases page](https://github.com/devblook/akropolis/releases)
or [compile it](#compile) yourself and drop it into your `plugins/` directory. Take in mind that you will need to be
running Paper 1.19+ so Akropolis can run properly. You can download Paper from [here](https://papermc.io/downloads).

### Compile

Compiling Akropolis is pretty simple, just one command and you're ready to go:

**Linux (and other UNIX derivatives):**

```bash
./gradlew shadowJar
```

**Windows:**

```batch
gradlew.bat shadowJar
```

Then you will find the binary under the `build/libs/` directory.

## Commands and permissions

### Commands

`/akropolis info` - Displays information about the current config

`/akropolis scoreboard` - Toggle the scoreboard

`/akropolis holo` - Displays hologram commands

`/vanish` - Toggle vanish mode

`/fly` - Toggle flight mode

`/setlobby` - Set the spawn location

`/lobby` - Teleport to the spawn location

`/gamemode <gamemode>` - Set your gamemode

`/gmc` - Go into creative mode

`/gma` - Go into adventure mode

`/gmsp` - Go into spectator mode

`/clearchat` - Clear global chat

`/lockchat` - Lock/unlock global chat

### Permissions 

`akropolis.command.help` - For the plugin help command

`akropolis.command.reload` - Reload command

`akropolis.command.scoreboard` - To toggle the scoreboard

`akropolis.command.openmenu` - To open a custom menu

`akropolis.command.holograms` - Manage holograms

`akropolis.command.gamemode` -  Change your own gamemode

`akropolis.command.gamemode.others` - Change others gamemode

`akropolis.command.clearchat` - To clear the chat

`akropolis.command.lockchat` - Lock the chat

`akropolis.command.fly` - Toggle the flight mode

`akropolis.command.fly.others` - Toggle others flight mode

`akropolis.command.setlobby` - Set the lobby location

`akropolis.command.vanish` -  Toggle vanish mode

`akropolis.bypass.antiswear` - Bypass the antiswear check

`akropolis.bypass.commands` -  Bypass blocked commands

`akropolis.bypass.lockchat` - Bypass chat lock

`akropolis.bypass.antiwdl` - Bypass world downloading prevention

`akropolis.bypass.doublejump` - Bypass double jump

`akropolis.alert.antiswear` - Receive anti swear alerts

`akropolis.alert.antiwdl` - Receive anti world downloading alerts

`akropolis.item.drop` - Allow to drop items

`akropolis.item.pickup` - Allow to pickup items

`akropolis.player.pvp` - Allow pvp

`akropolis.block.break` - Allow breaking blocks

`akropolis.block.place` - Allow placing blocks

`akropolis.block.interact` -  Allow interacting with blocks