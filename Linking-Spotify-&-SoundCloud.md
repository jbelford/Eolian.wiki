You can link your Spotify and/or SoundCloud accounts to your profile.

This allows you to more easily search for things related to your account such as playlists.

For SoundCloud, this could be your public playlists, likes, or tracks.
For Spotify, this would just be your public playlists, as likes are not public information.

# Link & Unlink Commands

Use `help link` to see information about how to use this command.

The `link` command is what you will use to associate your account.

For SoundCloud, you may provide the SEARCH pattern to search for your account name. Example, `link (Jack Belford) soundcloud` would be an easy way to link my SoundCloud account.

## Linking Spotify (Old Flow)
> Note: This flow is only if OAUTH is disabled for Spotify.

The Spotify API does not support searching for Spotify user profiles. To add your Spotify account, you must instead provide a URL to your Spotify profile OR a Spotify URI.

This information can be found by either going to your profile on the web browser and copying the URL or in the desktop client on your profile you can hit the "..." and you can find a link that way.

## Linking Spotify (New Flow)

Eolian requires you to provide permission from Spotify. Whenever you make a query using the `MY` keyword indicating to fetch a `Spotify` resource such as a playlist, the bot will ask you to authenticate (if you have not yet provided permission or if you revoked access).

Eolian will DM you a link which you need to click. This will open the Spotify authentication portal and show you the information being provided. Eolian only requests to READ your user information and does not have permission to modify anything related to your account, playlists, likes, etc.

Once you accept you will be redirected to a page showing confirmation. You can then exit this page and return to Discord.

You can initiate this flow by either searching for your playlist using a query such as `!add my spotify playlist (some playlist)` or you can call `!link spotify`


You can use the `unlink` command with SoundCloud and/or Spotify keywords to remove the linked account from your profile. To revoke Eolian's access completely you should sign into your Spotify account and navigate to authorized apps page.

# The MY Keyword

Once you link your account, you can use the MY keyword in commands that allow it.

Depending on the context of the command this will make it so that the resource will be found from either your Spotify or SoundCloud account.

Examples:

`add my tracks`
* Adds your public tracks from your SoundCloud profile

`add my spotify likes` (When OAUTH is configured)

`add my soundcloud likes`

`add my likes` (Default to Spotify if OAUTH is configured - otherwise will default to SoundCloud)

`add my playlist (cool playlist) spotify`
* Searches your Spotify profile for "cool playlist", will ask you to select the result and then it will add that playlist's tracks to the queue