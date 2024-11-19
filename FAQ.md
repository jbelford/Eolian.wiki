# YouTube limitation for Eolian bot (2024 Update)

Streaming YouTube to voice has become more expensive and is only allowed on select guilds. As such, only SoundCloud streaming will be permitted for the public. If you want YouTube / Spotify it is recommended to follow the guides to self-host.

# Can I play private Spotify playlists?

Yes! But you won't be able to search for them. To use a private Spotify playlist, you need to copy a link to the playlist and provide that to the `add` command.

For easier access in the future, you can create an identifier to your private playlist so you don't have to copy the link each time.

## Update!

New versions of Eolian support Spotify Authentication Code flow. This means that the bot will now provide you an authentication link asking for you to sign into your account to provide authentication. The bot can store a token which it can use to read information about your account and will be able to fetch private playlists when searching.

See more details https://github.com/jbelford/Eolian/wiki/Linking-Spotify-&-SoundCloud


# Can I change the command prefix?

Yes. Admins of a server are allowed to change the bot prefix. You can use the `config` command to do this.

*Note: If you forget the prefix that you set for the bot you can execute commands by @ mentioning the bot instead to reconfigure

# Can I assign a DJ?

Yes. 
See this page https://github.com/jbelford/Eolian/wiki/Server-Configurations

# What can I configure for my server?

See this page https://github.com/jbelford/Eolian/wiki/Server-Configurations

# Will playlist management be supported?

No.

ShuffleBot had basic support for playlists, but the feature was mostly used as a cache for Spotify playlists.

Eolian takes a different direction. Managing playlists through a bot, even with a UI is usually a poor experience and likely to be a wasted effort in terms of development.

It is much easier for users to create and manage playlists on sites such as YouTube, SoundCloud or Spotify. Identifiers were added to the bot to allow users to reference these playlists they create elsewhere very quickly and easily.

Recommendation: use YouTube, SoundCloud, or Spotify to create and manage your playlists. Then save an identifier to that playlist so you can queue it up on the bot easily :)

# Is there shorthand for commands and keywords?

Yes. Use `help <command>` to see shorthand you can use