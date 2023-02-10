## Note
The UI displayed here is subject to changes.

## General Usage
Even when not refereeing, Brigitta serves as a great IRC client to work with. Here is a diagram of the standard layout as of v2.1.0

![Brigitta Standard View](images/std-view.png)

## Chat Notification Coloring
- No new messages: purple
- Currently selected channel: filled purple
- Standard message: light blue
- Incoming DM: red
- Username mentioned outside of DM: filled red
- Multiplayer lobby, user mentiones "ref" or "referee": filled yellow

![Chat display 1](images/chat-1.png)

![Chat display 2](images/chat-2.png)

## Referee Interface

### Notes
- Currently, to get access to the suite of features available as a referee using Brigitta, create your multiplayer lobbies by messaging BanchoBot with `!mp make <name>`. This will then switch your view into the referee view.
- As of v2.1.0, joining an existing multiplayer lobby via `/join` or other means will not grant the referee view. However, this is a planned feature.

### Interface
When in referee mode, the following is added to the UI:
- Lobby information

![Lobby information](images/ref-1.png)

- Lobby timer settings and buttons

![Lobby timer settings](images/ref-2.png)

- Mod Selection

![Mod selection](images/ref-3.png)

- Player view

![Player view](images/ref-4.png)

#### Lobby information
- Updates automatically when !mp settings is called
- Dynamically updates based on commands entered throughout the course of the lobby (e.g. `!mp set` updates things like win condition and format)

#### Timers and buttons
- Allows users to start and end all types of timers in one click.
- `!mp settings`, `!mp lock` toggle, and `!mp abort` buttons are also featured here.

#### Mod Selection
- Graphical interface for deploying all possible mods into the lobby.
- Compatability checks are not made due to the server processing it all.