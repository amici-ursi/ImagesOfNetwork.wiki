[Entrypoints](https://github.com/amici-ursi/ImagesOfNetwork/blob/master/images_of/entrypoints/blacklist_requests.py) are the tools that we use for managing the network.

* [audit_modlog](https://github.com/amici-ursi/ImagesOfNetwork/wiki/Entrypoint:-audit_modlog): reviews the modlog for inactive moderators
* [audit_mods](https://github.com/amici-ursi/ImagesOfNetwork/wiki/Entrypoint:-audit_mods): finds child subreddits without non-default moderators, and moderators that are not on the parent subreddit's mod team.
* [blacklist_requests](https://github.com/amici-ursi/ImagesOfNetwork/wiki/Entrypoint:-blacklist_requests): processes blacklist requests in the parent subreddit's modmail.
* bot: finds and crossposts relevant content.
* bulkmail: sends a message to each child subreddit's modmail.
* discord_announce: announces relevant content to Discord
* expand: creates a child subreddit based on the parent
* hot_sister: updates the network sidebars with hot posts from the network
* invite_mods: invites moderators to all child subreddits.
* oauth: sets up credentials and authenticates with reddit
* propagate: updates the children subreddits' settings
