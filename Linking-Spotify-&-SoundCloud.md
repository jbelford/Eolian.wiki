You can link your Spotify and/or SoundCloud accounts to your profile.

This allows you to more easily search for things related to your account such as playlists.

For SoundCloud, this could be your public playlists, likes, or tracks.
For Spotify, this would just be your public playlists, as likes are not public information.

# Link & Unlink Commands

Use `help link` to see information about how to use this command.

The `link` command is what you will use to associate your account.

For SoundCloud, you may provide the SEARCH pattern to search for your account name. Example, `link (Jack Belford) soundcloud` would be an easy way to link my SoundCloud account.

Searching for Spotify user profiles is not supported by the Spotify API. To add your Spotify account, you must instead provide a URL to your Spotify profile OR a Spotify URI.

This information can be found by either going to your profile on the web browser and copying the URL or in the desktop client on your profile you can hit the "..." and you can find a link that way.

You can use the `unlink` command with SoundCloud and/or Spotify keywords to remove the linked account from your profile.

# The MY Keyword

Once you link your account, you can use the MY keyword in commands that allow it.

Depending on the context of the command this will make it so that the resource will be found from either your Spotify or SoundCloud account.

Examples:

`add my tracks`
* Adds your public tracks from your SoundCloud profile

`add my likes`
* Add your liked songs from your SoundCloud profile

`add my playlist (cool playlist) spotify`
* Searches your Spotify profile for "cool playlist", will ask you to select the result and then it will add that playlist's tracks to the queue