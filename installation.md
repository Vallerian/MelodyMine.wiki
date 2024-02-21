# 🚀 MelodyMine Plugin Installation Guide

Follow these steps to install the MelodyMine plugin on your Minecraft server

### [Before starting the installation process you have to click on the Star ⭐ button on top-right of home page 😉](https://github.com/Vallerian/MelodyMine)

## Step 1: Download the Plugin

1. **Download the Latest Version** 📥 - Visit the [MelodyMine GitHub releases page](https://github.com/Vallerian/MelodyMine/releases).


## Step 2: Place the Plugin

1. **Plugin Placement** 📂 - After downloading the plugin, place it in the 'plugins' folder of your server directory.
2. Run the server once to create the 'MelodyMine' folder.

## Step 3: Configure 'config.yml'

1. **Open Configuration File** 🛠️ - Navigate to the 'MelodyMine' folder and open the 'config.yml' file.

2. **Database Configuration** 🗃️ - Fill out the database configurations like host, user, password, port, database_name .

```yml
database:
  host: "localhost"
  port: "3306"
  user: 'root'
  password: ''
  database_name: 'melody'
```

3. **Server Configuration** 🎮 - If you have multiple game modes, ensure the name you set in the 'server' section is unique.

```yml
server: "Lobby" # must be unique!
```

4. **Website Configuration** 🌐 - In the 'website' section, provide the complete URL of your website. [Link to the website installation guide]

```yml
website: "http://localhost:3000"
```

5. **WebSocket Configuration** 🔗 - In the 'websocket-url' section, enter the full URL of the WebSocket server you've installed. [Link to the WebSocket server installation guide]

```yml
websocket-url: "ws://localhost:4000"
```

6. **WebSocket Auth Key** 🔐 - Configure the 'websocket-auth-key' carefully. Do not share this key with anyone, and ensure it matches the key in the .env file of your WebSocket server. [Link to the .env file installation guide for the WebSocket server]

```yml
websocket-auth-key: "" # must be the same in web server auth key
```

## Step 4: Customize Configuration (Optional)

- You can customize or modify other configurations as needed in relation to your server, or you can leave them as the default settings.

```yml
# users must be online in website and active voice chat.
force-voice: false

# shortcut for toggle self mute in website (Shift + F)
mute-toggle-shortcut: true

# call configs
call-pending-time: 600 # must be Long (10L = 0.5s, 20L = 1s,...)

# Renew Player Location data from Server to Web
# !!!important!!!  (max-distance < connect-distance < volume-distance < disconnect-distance) !!!important!!!
# Example: max-distance: 30 < connect-distance: 80 < volume-distance: 130 < disconnect-distance: 230
renew-configs:
  update-interval: 30 # must be Long (10L = 0.5s, 20L = 1s,...)
  connect-distance: 80 # connect player to other players distance.
  volume-distance: 130 # update player location to other players distance.
  disconnect-distance: 230 # disconnect player to other players distance.


# The worlds in which voice chat is disabled.
disable-worlds:
  - "world_nether"
#  - "world_the_nether"


# ------ sound configs ------

3D-sound: true # player voice 3D mode.
hear-lazy: true # default player volume (when 3DSound is "false" you can use this feature).
max-distance: 30 # distance that players can hear each other.
ref-distance: 5  # distance that players can hear each other max volume.
inner-angle: 120 # angle that players can hear each other max volume.
outer-angle: 180 # angle that players can hear each other.
outer-volume: 0.3 # outer angle volume.

# ----- Message configs -----

# main plugin prefix.
prefix: "<gradient:#f20ae5:#FFF4E4>MelodyMine</gradient> <#EAEAEA><bold>|</bold> <text>"
text: "<gradient:#EAEAEA:#E3ACF9>"
text_hover: "<gradient:#f20ae5:#FFF4E4>"
count_color: "<#FFD369>"
content_header: "<st><gradient:#121F31:#F04FE7>                     </gradient></st> <bold><gradient:#F04FE7:#FFF4E4:#F04FE7>MelodyMine</gradient></bold> <st><gradient:#F04FE7:#121F31>                      </st>"
content_footer: "<st><gradient:#121F31:#F04FE7:#121F31><st>                                                             "

# open website link message.
website-message: "Click to open website and start voice chat."

# Logger messages | placeholder {PLAYER}
website-join-logger: "{PLAYER} has join the website."
website-leave-logger: "{PLAYER} has left the website."
website-start-voice-logger: "{PLAYER} has start voice."
website-end-voice-logger: "{PLAYER} has end voice."

# Commands description message
reload-description: "Reload all configuration file."
adminmode-description: "Conversation with players in voice."
start-description: "Get link to start voice chat."
mute-description: "Mute player in voice chat."
unmute-description: "Unmute player in voice chat."
toggle-description: "toggle join & leave voice logs"
control-description: "Mute / Deafen Yourself in website."
call-description: "Call to Another Player."

# Placeholder Messages
placeholder-web-online-true: "Online"
placeholder-web-online-false: "Offline"
placeholder-voice-active-true: "Active"
placeholder-voice-active-false: "Inactive"
placeholder-adminmode-true: "On"
placeholder-adminmode-false: "Off"
placeholder-mute-true: "Server Mute"
placeholder-mute-false: "Server Unmute"
placeholder-self-mute: "Mute"
placeholder-self-unmute: "unMute"
placeholder-self-deafen: "Deafen"
placeholder-self-undeafen: "UnDeafen"


# website status messages, placeholders {PLAYER}

# join website
join-website-message: "You have connected to the website."
join-website-message-type: "message" # message or actionbar

# leave website
leave-website-message: "You have disconnected from the website."
leave-website-message-type: "message" # message or actionbar

# start voice
start-voice-message: "You have start the voice chat."
start-voice-message-type: "message" # message or actionbar

# end voice
end-voice-message: "You have end the voice chat."
end-voice-message-type: "message" # message or actionbar


# force voice title
force-voice-title: true
force-voice-title-message: "<text_hover>Force Voice"
force-voice-subtitle-message: "<text>do <u>/melodymine start link</u> to start"

# control messages
mute-toggle-message: "<prefix>You have Mute from website."
unmute-toggle-message: "<prefix>You have unMute from website."
deafen-toggle-message: "<prefix>You have Deafen from website."
un-deafen-toggle-message: "<prefix>You have unDeafen from website."



# ------ Talk View Configs ------
bossbar-talk:
  # Enable Feature
  enable: true

  configs:
    # on Active Talk Configs
    active:
      enable: true
      color: "green"
      text: "<green>🎤"

    # on Inactive Talk Configs
    inactive:
      enable: false
      color: ""
      text: ""

    # on Player Self Mute Configs
    self-mute:
      enable: true
      color: "yellow"
      text: "<yellow>🔇"

    # on Player Server Mute Configs
    server-mute:
      enable: true
      color: "red"
      text: "<red>🚫"


nametag-talk:
  # Enable Feature
  enable: true

  configs:
    # on Active Talk Configs
    active:
      enable: true
      text-visible: true
      text: "<green>🎤"
      position:
        x: 0.0
        y: 2.1
        z: 0.0
      item:
        type: "AIR"
        custom-data: 0

    # on Inactive Talk Configs
    inactive:
      enable: false
      text-visible: true
      text: ""
      custom-data: 0
      position:
        x: 0.0
        y: 2.1
        z: 0.0
      item:
        type: "AIR"
        custom-data: 0

    # on Player Self Mute Configs
    self-mute:
      enable: false
      text-visible: true
      text: "<yellow>🔇"
      position:
        x: 0.0
        y: 2.1
        z: 0.0
      item:
        type: "AIR"
        custom-data: 0

    # on Player Server Mute Configs
    server-mute:
      enable: true
      text-visible: true
      text: "<red>🚫"
      position:
        x: 0.0
        y: 2.1
        z: 0.0
      item:
        type: "AIR"
        custom-data: 0
```




# 🚀 MelodyMine WebSocket Installation Guide

To set up the WebSocket server for your Minecraft plugin, follow these steps:

## Step 1: Download Nodejs

1. **Prerequisites**:
   - Make sure Node.js is installed on your system. You can download it from [here](https://nodejs.org/). ⚙️

## Step 2: Download Repository

1. **Download WebSocket Server**:
   - Click the following link to access the WebSocket Server repository: [WebSocket Server Repository](https://github.com/Vallerian/MelodyMine) 🌐
   - Download the repository by clicking the "Download" button and selecting "ZIP." 📥

## Step 3: Extract File

1. **Move Files**:  
   - After downloading, extract the contents from the ZIP file. 📂

## Step 4: Create .Env

1. **Create a '.env' File**:  
   - In the 'web/server' folder, create a new file named '.env.' 📝

2. **Configure the '.env' File**:
   - Open the '.env' file with a text editor and fill it in with the following information:

     ```plaintext
     DATABASE_URL=mysql://root:@localhost:3306/melody  # (mysql://username:password@hostname:port/database_name) Enter your MySQL database URL here. 🗄️
     PORT=4000                    # This is the server port, defaulting to 4000 (optional). 🌐
     SSL=                         # If your use self SSL without use Apache or Nginx (Boolean: Empty=false or true). 🔐
     WEBSOCKET_PLUGIN_AUTH_KEY=    # Set this value to match the key configured in your plugin. 🔑
     WEBSOCKET_WEB_AUTH_KEY=       # This key is used on the client-side; ensure it matches your configuration. Do not share it with others. 🔐
     ```

## Step 5: Install SSL

1. **Download CertBot**:
   - Go to the [CertBot](https://certbot.eff.org/instructions) website and follow their guide to navigate through the instructions. Follow the steps to select your platform (Windows / Linux, etc.) and download and install it.

2. **Create `ssl` folder**:
   - After the installation, you will be provided with several files named (`cert1.pem`, `chain1.pem`, `privkey1.pem`). Create a folder in your `web/server` directory named "ssl" and Then, copy these files into the "ssl" folder.
```plaintext
   📂server
      📂ssl               # create this folder.
         📝cert.pem
         📝chain.pem
         📝privkey.pem
```

## Step 6: Install Dependencies and Run Server

1. **Install Dependencies**:
   - Navigate to the 'web/server' folder using your terminal.

     ```bash
     cd path/to/your/web/server
     ```

   - Run the following command to install all the necessary libraries:

     ```bash
     npm i
     ```

## Step 7: **Generate Prisma**:
   - Execute the following command to set up the Prisma configuration:

     ```bash
     npx prisma generate
     ```

## Step 8: **Start WebSocket Server**:
   - Finally, you can start the WebSocket server by running the following command:

     ```bash
     npm start
     ```



# 🌐 MelodyMine Website Configuration

Now, we need to install the client-side server for your Minecraft plugin. Follow these steps carefully:

## Step 1: **Download WebSocket Server**:
   - Click the following link to access the Client Server repository: [WebSocket Client Repository](https://github.com/Vallerian/MelodyMine) 🌐
   - Download the repository by clicking the "Download" button and selecting "ZIP." 📥

## Step 2: **Create a '.env' File**:
   - Navigate to the 'web/client' folder directory.
   - Create a new file named `.env`. 📝

## Step 3: **Configure the '.env' File**:
   - Open the newly created `.env` file and enter the following data:

     ```plaintext
     DATABASE_URL=mysql://root:@localhost:3306/melody  # (mysql://username:password@hostname:port/database_name) Enter your MySQL database URL here. 📝
     NEXTAUTH_SECRET=       # Generate a secret key for NextAuth (keep it private). 🔐
     NEXTAUTH_URL=          # Your website's URL. 🌐
     WEBSOCKET_URL=         # The URL of your WebSocket server. 🚀
     WEBSOCKET_KEY=         # Use the key from your WebSocket server's .env file (keep it private). 🔑

     TURN_URL="turn:melodymine.taher7.ir:3477" # Your turn Server URL (use this one just for Development). 🌐
     TURN_USERNAME="melodymine" # Turn Server Username. 📝
     TURN_PASSWORD="melodymine" # Turn Server Password. 📝

     ```
- **You Can Make Your Own Turn Server With CoTurn [Guild](https://www.metered.ca/blog/coturn/).** ⚠️
- **Do not Use MelodyMine Turn Server in Your Production Server that is not Stable.** ⚠️

## Step 4: Install SSL (If your Install in Websocket Guide Just do `2. Create ssl Folder`).

1. **Download CertBot**:
   - Go to the [CertBot](https://certbot.eff.org/instructions) website and follow their guide to navigate through the instructions. Follow the steps to select your platform (Windows / Linux, etc.) and download and install it.

2. **Create `ssl` folder**:
   - After the installation, you will be provided with several files named (`cert1.pem`, `chain1.pem`, `privkey1.pem`). Create a folder in your `web/client` directory named "ssl" and Then, copy these files into the "ssl" folder.
```plaintext
   📂client
      📂ssl               # create this folder.
         📝cert.pem
         📝chain.pem
         📝privkey.pem
```


## Step 5: **Install Required Libraries**:
   - Go back to the 'web/client' folder and open a terminal. 🖥️

     ```bash
     npm i
     ```

## Step 6: **Generate Prisma**:
   - Execute the following command to set up the Prisma configuration:

     ```bash
     npx prisma generate
     ```

## Step 7: **Build and Start the Server**:
   - Build the project:

     ```bash
     npm run build
     ```

   - After the build is complete, start the client-side server:

     ```bash
     npm run ssl
     ```

## Step 8: **AuthMe Support**:
   - If you want AuthMe support for your server, you must have a same database for Melodymine and Authme. 🏦

##  **Support**
All the necessary tasks have been outlined for you. You can now use MelodyMine without any issues. If you encounter any problems during the installation of MelodyMine, feel free to contact us on Discord at this [link](https://discord.com/users/403446004193558531). 🚧🚀🤝