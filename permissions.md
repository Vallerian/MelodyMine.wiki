## Minecraft Plugin Permission Documentation

### Permissions

- **melodymine.*** 🌐
  - 🔒 **Description**: Permission granting access to all Melodymine commands.
  - 🔑 **Children**:
    - melodymine.admin: true

- **melodymine.admin** 🛡️
  - 🔒 **Description**: Melodymine admin permission.
  - 🔑 **Default**: op
  - 🔑 **Children**:
    - melodymine.reload: true
    - melodymine.adminmode: true
    - melodymine.mute: true
    - melodymine.unmute: true
    - melodymine.toggle: true

- **melodymine.start** 🎤
  - 🔒 **Description**: Grants the ability to obtain the website link to establish a voice connection.
  - 🔑 **Default**: true

- **melodymine.reload** 🔄
  - 🔒 **Description**: Allows the reloading of all configuration files.
  - 🔑 **Default**: op

- **melodymine.adminmode** 🎙️
  - 🔒 **Description**: Enables listening and speaking with all players in the voice.
  - 🔑 **Default**: op

- **melodymine.mute** 🔇
  - 🔒 **Description**: Enables muting of players in voice chat.
  - 🔑 **Default**: op

- **melodymine.unmute** 🔊
  - 🔒 **Description**: Enables unmuting of players in voice chat.
  - 🔑 **Default**: op

- **melodymine.toggle** 🔔
  - 🔒 **Description**: Toggles voice join and leave message logs.
  - 🔑 **Default**: op

- **melodymine.force** ⚙️
  - 🔒 **Description**: Allows ignoring forced voice joins.
  - 🔑 **Default**: false

- **melodymine.qrcode** 🏁
  - 🔒 **Description**: players can use `/melodymine start qrcode` command.
  - 🔑 **Default**: true

- **melodymine.control** 🚧
  - 🔒 **Description**: This permission is required for accessing the `/melodymine control` command and using shortcuts.
  - 🔑 **Default**: true
  
- **melodymine.call** 🛡️
  - 🔒 **Description**: player can use /melodymine call.
  - 🔑 **Default**: true
  - 🔑 **Children**:
    - melodymine.call.start: true
    - melodymine.call.end: true
    - melodymine.call.accept: true
    - melodymine.call.deny: true
    - melodymine.call.toggle: true

- **melodymine.call.start** 🏁
  - 🔒 **Description**: Required to start a call.
  - 🔑 **Default**: true

- **melodymine.call.end** 🏁
  - 🔒 **Description**: Required to end a call.
  - 🔑 **Default**: true

- **melodymine.call.accept** 🏁
  - 🔒 **Description**: Required to accept a call.
  - 🔑 **Default**: true

- **melodymine.call.deny** 🏁
  - 🔒 **Description**: Required to deny a call.
  - 🔑 **Default**: true

- **melodymine.call.toggle** 🏁
  - 🔒 **Description**: Required to toggle call requests.
  - 🔑 **Default**: true

- **melodymine.status** 🏁
  - 🔒 **Description**: Required to players can use `/melodymine status` command.
  - 🔑 **Default**: true

- **melodymine.status.others** 🏁
  - 🔒 **Description**: Required to check others players voice information.
  - 🔑 **Default**: op

