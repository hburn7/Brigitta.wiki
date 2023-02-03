Welcome to the Brigitta wiki! Brigitta is the latest client osu! referees can choose from. Here you will find documentation on all of the things she can do.

As of v2.0.5, Brigitta has the following features:
1. Serves as a fully-featured IRC client for osu!, relying on [BanchoSharp](https://github.com/hburn7/BanchoSharp).
2. Integrates various buttons to save time when inside of a multiplayer lobby, e.g. buttons for `!mp settings`, starting timers, locking and unlocking lobbies, and more common referee tasks.
3. Rich display when inside of a multiplayer lobby channel. Includes displaying of ongoing timers, players and their statuses (ready, not ready, etc.), player mods at a glance and more all without any input outside of a call to `!mp settings`.
4. All standard IRC commands, plus some custom commands (format: `/command <required arg> [optional args]` (`aliases`)):
    * `/chat <recipient> [message]` (`/c`, `/msg`, `/message`) -- Message a user with an optional message to send right away.
    * (Coming Soon) `/timer <seconds>` (`/t`) -- Start a standard timer for the specified seconds.
    * (Coming Soon) `/matchtimer <seconds>` (`/mt`, `/mst`) -- Starts a match start timer for the specified seconds.
5. Ability to view chat logs with or without timestamps as well as in UTC time or local time.
6. Nicely formatted, time-zone sensitive chat log downloads.
