# The `help` command

The `help` command can be used to get information about any command, keyword, or pattern.

The syntax for help is `help <Category | Command | Keyword | Pattern>`

Using the `help` command with no arguments will show the list of categories.

Commands are grouped by category. Provide the number or name of the category to see which commands are available.

### Note: You can use the `help` command in DMs with the bot. To know what other commands you can use in DMs see the footer in the command details for the commands

If you use `help help` you will be provided details of how to use the `help` command.

# Commands, Keywords and Patterns

Eolian bot uses an unconventional command structure.

For every command there are 3 components which determine the execution and expected output of a command.

* Command name
* Keywords
* Pattern

*The only command which does not follow this convention is the `help` command. 

Using `help <Command>` will show details about that command. It will also show the list of Keywords and Patterns which can be used to modify the behavior of that command.

Every command that the bot accepts will include a list of example usages. There should be an example for every keyword and pattern.

## Keywords

Keywords are re-usable names that when supplied with a command will modify the behavior of the command.

They function similarly to flag arguments. You can include a keyword in a command by simply specifying the name of the keyword.

Example:

The default behavior of `add (what is love)` will add the song to the end of the queue.
However, `add` allows you to use the `next` keyword to make it instead add it to the top of the queue.

Calling `add (what is love) next` will add the song result to the front of the queue.

## Patterns

Patterns are special syntax used for certain types of information which can be provided to a command.

The most common patterns which you will use are SEARCH, IDENTIFIER, and URL.

### SEARCH Pattern

The SEARCH pattern is used for SEARCHING. If a command accepts the SEARCH pattern it means that you can search for something.

From the previous example, the command `add (what is love)` is an example of using the SEARCH pattern to supply the search terms for a song "what is love". This will result in the bot searching YouTube and providing you a list of results to choose from. It will then add your chosen result to the queue.

Anytime a command allows you to search for something it will support the SEARCH pattern and will always use this same syntax `(<search terms>)`

### IDENTIFIER Pattern

The identifier pattern is very similar to the SEARCH pattern except it uses square brackets to indicate to the bot that you are referring to a personal identifier.

For example, `add [secret_album]` indicates to add songs from the identifier `secret_album`.

Identifiers are covered in another section. An identifier is a special keyword which you can give to any song, album, playlist, or artist tracks. These act as shortcuts and they are saved to your discord profile.

You can see the commands in the `Account` category to learn more about commands for adding or deleting identifiers. 

### URL Pattern

The URL pattern simply indicates that you may supply a URL from YouTube, Spotify, or SoundCloud.








