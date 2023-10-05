# 🚀 MelodyMine Plugin Installation Guide

Follow these steps to install the MelodyMine plugin on your Minecraft server:

## Step 1: Download the Plugin

1. **Download the Latest Version** 📥 - Visit the [MelodyMine GitHub releases page](https://github.com/Vallerian/MelodyMine/releases).


## Step 2: Place the Plugin

1. **Plugin Placement** 📂 - After downloading the plugin, place it in the 'plugins' folder of your server directory.
2. Run the server once to create the 'MelodyMine' folder.

## Step 3: Configure 'config.yml'

1. **Open Configuration File** 🛠️ - Navigate to the 'MelodyMine' folder and open the 'config.yml' file.

2. **Database Configuration** 🗃️ - Fill out the database configurations like host, user, password, port, database_name .

<img src="https://cdn.discordapp.com/attachments/1159034838783893567/1159411929757007923/image.png?ex=6530ed80&is=651e7880&hm=f0b34cc23c5778c05e4af78ffda69033a1b67158d506e09818d4873d02b50d77&"/>

3. **Server Configuration** 🎮 - If you have multiple game modes, ensure the name you set in the 'server' section is unique.

4. **Website Configuration** 🌐 - In the 'website' section, provide the complete URL of your website. [Link to the website installation guide]

5. **WebSocket Configuration** 🔗 - In the 'websocket-url' section, enter the full URL of the WebSocket server you've installed. [Link to the WebSocket server installation guide]

6. **WebSocket Auth Key** 🔐 - Configure the 'websocket-auth-key' carefully. Do not share this key with anyone, and ensure it matches the key in the .env file of your WebSocket server. [Link to the .env file installation guide for the WebSocket server]

## Step 4: Customize Configuration (Optional)

You can customize or modify other configurations as needed in relation to your server, or you can leave them as the default settings.