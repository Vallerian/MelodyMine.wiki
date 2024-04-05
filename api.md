# MelodyMine Plugin API Documentation

Welcome to the documentation for MelodyMine plugin's API. This page provides details about the available events and methods for our plugin.

## Events

### PlayerJoinWebEvent 🎮

This event occurs when a player joins the website.

### PlayerLeaveWebEvent 🚪

This event occurs when a player leaves the website.

### PlayerStartVoiceEvent 🗣️

This event occurs when a player enables voice on the website.

### PlayerEndVoiceEvent 🤫

This event occurs when a player disables voice on the website.

### PlayerChangeServerEvent 🌐

This event occurs when a player switches from one game mode to another.

### PrePlayerEnableAdminModeEvent 🛡️

This event occurs before a player's admin mode is enabled on the server.
- `(Event Cancellable)`

### PostPlayerEnableAdminModeEvent 🚀

This event occurs after a player's admin mode is enabled on the server.

### PrePlayerDisableAdminModeEvent ⛔

This event occurs before a player's admin mode is disabled on the server.
- `(Event Cancellable)`
### PostPlayerDisableAdminModeEvent 🛠️

This event occurs after a player's admin mode is disabled on the server.

### PrePlayerMuteEvent 🔇

This event occurs before a player is muted.
- `(Event Cancellable)`

### PostPlayerMuteEvent 🔕

This event occurs after a player is muted.

### PrePlayerUnMuteEvent 🔈

This event occurs before a player is unmuted. 
- `(Event Cancellable)`

### PostPlayerUnMuteEvent 🔊

This event occurs after a player is unmuted.

### PreSendQRCodeEvent 📆

This event is triggered before sending a QRCode to a player.
- `(Event Cancellable)`

### PostSendQRCodeEvent 📨

This event is triggered after sending a QRCode to a player.

### PreEnableVoiceEvent 🪪

This event is triggered before enabling voice for two players.
- `(Event Cancellable)`

### PostEnableVoiceEvent 🗣️

This event is triggered after enabling voice for two players.

### PreDisableVoiceEvent 🔇

This event is triggered before disabling voice for two players.
- `(Event Cancellable)`

### PostDisableVoiceEvent 🔇

This event is triggered after disabling voice for two players.

### PreSetVolumeEvent 🎛

This event is triggered before setting the volume for player to another player.
- `(Event Cancellable)`

### PostSetVolumeEvent 🎙

This event is triggered after setting the volume for two players.


### PlayerChangeControlWebEvent 🌐

This event is triggered when a player mutes or deafens themselves on the website.


### PrePlayerSetSelfMuteEvent 🚧

This event occurs before a player mutes or unmutes themselves in the Minecraft server.
- `(Event Cancellable)`


### PostPlayerSetSelfMuteEvent 🏁

This event occurs after a player mutes or unmutes themselves in the Minecraft server.


### PrePlayerSetDeafenEvent 🔈

This event occurs before a player deafens or undeafens themselves in the Minecraft server.
- `(Event Cancellable)`


### PostPlayerSetDeafenEvent 🔇

This event occurs after a player deafens or undeafens themselves in the Minecraft server.

### Call Events ✨

- 📢 **PostAcceptCallEvent**: This event is triggered after accepting a call.
- 📢 **PostDenyCallEvent**: This event is triggered after denying a call.
- 📢 **PostEndCallEvent**: This event is triggered after ending a call.
- 📢 **PostPendingCallEndEvent**: This event is triggered after ending a pending call.
- 📢 **PostStartCallEvent**: This event is triggered after starting a call.
- 📢 **PostToggleCallEvent**: This event is triggered after toggling call requests.
- 📢 **PreAcceptCallEvent**: This event is triggered before accepting a call.
- `(Event Cancellable)`
- 📢 **PreDenyCallEvent**: This event is triggered before denying a call.
- `(Event Cancellable)`
- 📢 **PreEndCallEvent**: This event is triggered before ending a call.
- `(Event Cancellable)`
- 📢 **PreEndPendingCallEvent**: This event is triggered before ending a pending call.
- `(Event Cancellable)`
- 📢 **PreStartCallEvent**: This event is triggered before starting a call.
- `(Event Cancellable)`
- 📢 **PreToggleCallEvent**: This event is triggered before toggling call requests.
- `(Event Cancellable)`


### Sound Events ✨
- 📢 **PostPauseSoundEvent**: This event is triggered after Pause sound.
- 📢 **PostPlaySoundEvent**: This event is triggered after Play sound.
- 📢 **PostStopSoundEvent**: This event is triggered after Stop sound.
- 📢 **PrePauseSoundEvent**: This event is triggered before Pause sound.
- `(Event Cancellable)`
- 📢 **PrePlaySoundEvent**: This event is triggered before toggling Play sound.
- `(Event Cancellable)`
- 📢 **PreStopSoundEvent**: This event is triggered before toggling Stop sound.
- `(Event Cancellable)`

### PlayerChangeTalkEvent 🔈

### PreRenewConnectionDataEvent🔈
### PostRenewConnectionDataEvent🔈

### PreRenewDistanceDataEvent🔈
### PostRenewDistanceDataEvent🔈

### PreChangeSoundVolumeEvent🔈
### PostChangeSoundVolumeEvent🔈

## MelodyManager Methods

The following methods are available in the `MelodyManager` class that you can use to manage your plugin:

- `mute` 🔇: Mute a player.
- `unMute` 🔊: Unmute a player.
- `sendStartLink` 🚀: Send a start link to a player.
- `sendStartQRCode` 📔: Send QRCode to player.
- `enableAdminMode` 🛡️: Enable admin mode for a player.
- `disableAdminMode` ⛔: Disable admin mode for a player.
- `enableLogger` 📝: Enable logging for the plugin.
- `disableLogger` 📴: Disable logging for the plugin.
- `enableVoice` 🎤 : Send Player data to website for enable voice connection between two player.
- `disableVoice` 🔕: Send Player data to website for disable voice connection between two player.
- `setVolume` 🎚: Set volume for player to another player.
- `setPlayerSelfMute` ⌚️: Used for muting a player on the website.
- `setPlayerDeafen` 💡: Used for deafening a player on the website.
- `startCall` 🛠️: This method is used to initiate a call.
- `endCall` 🛠️: This method is used to end a call.
- `endPendingCal` 🛠️: This method is used to end a pending call.
- `acceptCall` 🛠️: This method is used to accept a call.
- `denyCall` 🛠️: This method is used to deny a call.
- `toggleCall` 🛠️: This method is used to toggle call requests.
- `playSound` 🛠️: Method to play sounds.
- `pauseSound` 🛠️: Method to pause sounds.
- `stopSound` 🛠️: Method to stop sounds.
- `changeSoundVolume` 🛠️: Method to change Sound Volume.
- `showPlayerIsTalking` 🛠️:  Method to update player talk status.
- `renewData` 🛠️: Method to renew all players data.


Feel free to explore and utilize these events and methods in your Minecraft plugin to enhance your server's functionality.