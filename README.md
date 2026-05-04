This is a module for Screeps standalone server. See [main repository](https://github.com/screeps/screeps) for more info.

## WebSocket / SockJS Interface

The backend server exposes a SockJS endpoint at `/socket`.
Upon connection, the server immediately writes two messages:
- `time <timestamp>`
- `protocol <protocol_version>`

### Accepted Commands

The websocket interface accepts the following commands:
- `auth <token>` - Authenticates the user with the given token.
- `subscribe <channel>` - Subscribes to the specified channel.
- `unsubscribe <channel>` - Unsubscribes from the specified channel.
- `gzip on` - Enables gzip compression for outgoing messages.
- `gzip off` - Disables gzip compression for outgoing messages.