You can configure some properties of the bot to function differently for your server.
This page will list these items and provide a brief explanation.

See the `config` command as well to do this.

# Default Volume

The default volume of the bot is 10% however you can configure this for your server. While you can always manually change it each time you start listening, the volume you reconfigure with the `volume` command will eventually reset after you haven't used the bot for a little while.

You can set a server default if you would like to not have to update the volume each time you use the bot

Ex:
Set the default to 50%

`config volume 50`

# Command Prefix

You can change the command prefix to any single character you like

`config prefix $`

If you forget your prefix, you can @ mention the bot to execute commands and change it

# Syntax Style

The default syntax for Eolian is keyword-based and this means you always must wrap your searches with parenthesis to distinguish your search terms from keywords `ex: (what is love)`. The benefit and goal of this syntax is so that you do not have to type many extra characters for the keywords themselves by using traditional flag notation `ex: -shuffle -next`.

However, the downside of keyword syntax is that many users do not know that they need to wrap their search terms in parenthesis.

As such, traditional syntax parsing logic has been built into the bot. This allows you to make Eolian use a more traditional, flag-based syntax and you no longer need to wrap searches in parenthesis

Examples using `traditional` syntax:

## Keyword Syntax (Default)
```
add my spotify playlist (awesome playlist)
play (what is love) next
```

## Traditional Syntax
```
add -my -spotify -playlist awesome playlist
play what is love -next
```

In traditional syntax, the SEARCH pattern means you must provide free-form text and no parenthesis is required. However, all other keywords now must be provided with a dash `-` prefix and even some patterns such as TOP and BOTTOM also have this requirement.

The `help` details show examples of usage using the preferred server syntax however in DMs the bot will currently always only show examples using keyword-based syntax. 

You can configure the bot to use either syntax using `config`:

`config syntax traditional`

`config syntax keyword`

# DJ Roles

You can configure the bot so that only users with a certain role may use commands related to manipulating the player and queue. By default, everyone in the server is a DJ.

You can assign a role DJ permission like so:

`config dj_add @role`

If you would like to unset the role you can do so:

`config dj_remove @role`

If you want to know if a command is only available to a DJ role, use `help <command>`. The footer of the help details will indicate `Yes`, `Limited`, or `No`.

`Yes` means only DJs can use this command / keyword. (If no DJ role is set then everyone can use this command)

`Limited` means that users can use this command / keyword if you have enabled limited DJ.

`No` means that non-DJs can use this command.

_Note: Admins are always DJs_

## Limited DJ

You may want to allow non-DJs to still have _some_ abilities such as adding songs to the queue as well as look at the queue.

Use the following command to enable/disable limited DJ:

`config dj_limited true`

`config dj_limited false`

Note that the `dj_limited` config will not have any effect if DJ role is not set.

Note that limited DJs are not allowed to use the `next` keyword and so are only allowed to add songs to the end of the queue.



