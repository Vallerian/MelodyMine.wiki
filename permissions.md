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
  

```yaml
  permissions:
  melodymine.*:
    description: permission that you can use all Melodymine commands
    children:
      melodymine.admin: true
  melodymine.admin:
    description: melodymine admin permission.
    default: op
    children:
      melodymine.reload: true
      melodymine.adminmode: true
      melodymine.mute: true
      melodymine.unmute: true
      melodymine.toggle: true
  melodymine.start:
    description: Get website link to establish a voice connection.
    default: true
  melodymine.reload:
    description: Reload all configuration file.
    default: op
  melodymine.adminmode:
    description: start listen and speck with all of players in the voice.
    default: op
  melodymine.mute:
    description: Mute player in voice chat.
    default: op
  melodymine.unmute:
    description: Unmute player in voice chat.
    default: op
  melodymine.toggle:
    description: voice join and leave message log
    default: op
  melodymine.force:
    description: ignore force join voice
    default: false
```