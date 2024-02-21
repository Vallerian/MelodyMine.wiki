# 🚀 MelodyMine Linux Installation Guide

### [Before starting the installation process you have to click on the Star ⭐ button on top-right of home page 😉](https://github.com/Vallerian/MelodyMine)

🔔 **Note:** All three parts of MelodyMine (Plugin, WebSocket Server, Next.js Server) need to be hosted on the same VPS.

## Plugin Installation

1. **Download the Plugin** ⬇️
   - First, download the latest version of the plugin from [GitHub here](https://github.com/Vallerian/MelodyMine).

2. **Place in "plugins" Folder** 📂
   - 📥 Once the plugin is downloaded, place it in the "plugins" folder of your Minecraft server.

3. **Start Your Server** 🚀
   - Start your server to allow the plugin files to be generated.

4. **Configure "config.yml"** 🛠️
   - 📂 After the server folder "MelodMine" is created, navigate inside it and open the "config.yml" file.

5. **Configure Database Settings** 📊
   - In the configuration file, you'll find a section for the database settings. It should look like this:
     ```yaml
     database:
       host: "localhost"
       port: "3306"
       user: 'root'
       password: ''
       database_name: 'melody'
     ```
     - 📝 Note: If you intend to use AuthMe for authentication, both AuthMe and MelodyMine should share the same database.

6. **Unique Server Name** 🏰
   - In the configuration file, find the "server" section. The "server" name should be unique, especially if you plan to use MelodyMine with different game modes. For example:
     ```yaml
     server: "Lobby" # must be unique!
     ```

7. **Set Website URL** 🌐
   - Next, in the configuration file, find the "website" section. You should set the complete URL of your Next.js server as it will be accessed from the browser. For example:
     ```yaml
     website: "http://localhost:3000"
     ```

8. **Configure WebSocket URL** 🌐
   - In the "websocket-url" section, provide the URL for your WebSocket server. If you're using Apache or Nginx, you can set this value to "http://localhost:4000". The port for the WebSocket server should match the one set in the ".env" file in the "server" folder. For example:
     ```yaml
     websocket-url: "http://localhost:4000"
     ```

9. **Generate WebSocket Auth Key** 🔒
   - In the "websocket-auth-key" section, generate a random string to be used as a security key. Only you should know this key. After generating it, set it as the value for WEBSOCKET_PLUGIN_AUTH_KEY in the ".env" file within the "server" folder. For example:
     ```yaml
     websocket-auth-key: "some-random-string"
     ```

10. **Optional Configurations** 🛠️
    - Most of the other configuration parameters are optional and can be left as is. However, you can modify them according to your needs.

```yaml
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

---

## WebSocket Server Installation

1. **Clone the Repository** 📥
    - To begin the WebSocket Server installation, navigate to the root directory of your VPS by entering / and execute the following command to clone the MelodyMine repository:
    ```bash
    git clone https://github.com/Vallerian/MelodyMine.git
    ```

2. **Enter the "web" Folder** 📂
    - After downloading the repository, you'll find a directory named "MelodyMine." Inside this directory, you will need to keep only the contents of the "web" folder, and you can delete the rest.

3. **Navigate to the "server" Folder** 📂
    - Now, enter the "web" folder. Inside this folder, you will see two additional folders, "client" and "server." The "client" folder represents the Next.js server for players in their browsers, and the "server" folder is where the WebSocket backend operates. We will first set up the WebSocket server, so navigate into the "server" folder.

4. **Ensure Node.js Installation** 📂
    - Before installing the WebSocket server, make sure you have the latest version of Node.js installed on your VPS. You can download it from [Node.js](https://nodejs.org/).

5. **Configure ".env" File** 🛠️
    - Once you have confirmed that Node.js is installed, create a file in the "server" folder named ".env." This file will hold all the server-specific configuration data.
    - Within the ".env" file, add the following items:
    ```properties
    DATABASE_URL=mysql://root:@localhost:3306/melody
    PORT=4000
    SSL= 
    WEBSOCKET_PLUGIN_AUTH_KEY=
    WEBSOCKET_WEB_AUTH_KEY=    
    ```
    - 📝 The "DATABASE_URL" item represents the URL to your database. It should match the database configuration you set in the "config.yml" file, following this pattern: `mysql://username:password@hostname:port/database_name`. Note that the password you set should only contain alphanumeric characters and should not include special characters like @#~ and others.

6. **Set Up SSL (Optional)** 🔒
    - The "SSL=" item is set to off by default. This is because MelodyMine is typically used with Apache or Nginx, which handle SSL. If you intend to use SSL within MelodyMine directly, set it to "SSL=true."
    - If you choose to enable SSL, you should create a folder named "ssl" within the "server" folder and place the SSL-related files, such as "cert.pem," "chain.pem," and "privkey.pem," within it.
    ```properties
    📂server
       📂ssl               # create this folder.
          📝cert.pem
          📝chain.pem
          📝privkey.pem
    ```

7. **Configure WebSocket Auth Key** 🔒
    - The "WEBSOCKET_WEB_AUTH_KEY=" should be set to the same value you assigned to the "websocket-auth-key" in the "config.yml" file.
    - The "WEBSOCKET_WEB_AUTH_KEY=" should be set to a random string, ensuring it remains confidential and is not shared with anyone else. You will add this value to the ".env" file in the "client" folder during the Next.js server installation.

8. **Create a Screen Session** 📺
    - With the ".env" file configured, make sure you are inside the "server" directory and create a screen session using the "screen" command.
    ```bash
    screen -R melody-server
    ```

9. **Install Dependencies** ⚙️
    - Before running the WebSocket server, execute the following command to install all the necessary dependencies:
    ```bash
    npm i
    ```

10. **Generate Prisma Database** 📊
    - After the dependencies are installed, generate the Prisma database by running:
    ```bash
    npx prisma generate
    ```

11. **Start WebSocket Server** 🚀
    - Finally, start the WebSocket server by running:
    ```bash
    npm start
    ```
    - This will launch the WebSocket server. Ensure that you keep this terminal screen running.

12. **WebSocket Server Installed** 🎉
    - The WebSocket server is now fully installed.

---

## Next.js Server (Client) Installation

1. **Configure ".env" File** 🛠️
    - Next, you will proceed to the installation of the Next.js server (client). Please navigate to the "MelodyMine/web/client" directory and create another ".env" file to store configuration items.
    - Add the following items to the ".env" file:
    ```properties
    DATABASE_URL=mysql://root:@localhost:3306/melody
    NEXTAUTH_SECRET=
    NEXTAUTH_URL=
    WEBSOCKET_URL=
    WEBSOCKET_KEY=

    TURN_URL=turn:melodymine.taher7.ir:3477 # Your turn Server URL (use this one just for Development). 🌐
    TURN_USERNAME=melodymine # Turn Server Username. 📝
    TURN_PASSWORD=melodymine # Turn Server Password. 📝

     ```

- **You Can Make Your Own Turn Server With CoTurn [Guild](https://www.metered.ca/blog/coturn/).** ⚠️
- **Do not Use MelodyMine Turn Server in Your Production Server that is not Stable.** ⚠️

    - The first item, DATABASE_URL, is the URL of your database, following the format `mysql://username:password@hostname:port/database_name`. Please make sure that the password you provide contains only alphanumeric characters and doesn't include special characters like @#~ or others.

2. **Set NextAuth Secret** 🔒
    - The second item, NEXTAUTH_SECRET=, should be set to a random string, and it should remain confidential. Don't share it with anyone else.

3. **Specify NextAuth URL** 🌐
    - The next item, NEXTAUTH_URL=, is the full URL of your website, which players will access from their web browsers, e.g., `https://melodymine.taher.ir`.

4. **Define WebSocket URL** 🌐
    - The following item, WEBSOCKET_URL=, specifies the URL of your WebSocket server, for example, `https://app.taher7.ir`. This is the WebSocket server URL for the MelodyMine demo.

5. **Set WebSocket Key** 🔒
    - The last item, WEBSOCKET_KEY=, is the same value you assigned to "WEBSOCKET_WEB_AUTH_KEY" in the ".env" file of the WebSocket server. It should be a random string.

6. **Update "config.ts"** 📂
    - After completing these items, go to the "MelodyMine/web/client/src" directory, and open the "config.ts" file. Inside this file, you'll find two values, "contactUsLink" and "serverIp." The "contactUsLink" is a link for contacting you, which could be a link to your Discord server. The "serverIp" is the IP address of your Minecraft server, which players will use to connect. Update these values accordingly.

7. **Create a Screen Session** 📺
    - Now, create another screen session, navigate to the "/MelodyMine/web/client" directory, and run the following command to install all the necessary dependencies:
    ```bash
    screen -R melody-client
    ```
    ```bash
    npm i
    ```

8. **Generate Prisma Database** 📊
    - After installing the dependencies, generate the Prisma database by executing:
    ```bash
    npx prisma generate
    ```

9. **Build the Next.js Project** 🛠️
    - Finally, build the Next.js project with the following command, which may take a few moments:
    ```bash
    npm run build
    ```

10. **Run the Server** 🚀
    - With the project built, you have two options to run your server. First, you can run it on your local machine or host it using Apache or Nginx to handle redirection for players to your local server. To run it locally, use the following command:
    ```bash
    npm start
    ```

11. **Run with SSL (Optional)** 🔒
    - For the second option, to run it with SSL and without using Apache or Nginx, create an "ssl" folder inside the "client" directory and place SSL-related files (such as "cert.pem," "chain.pem," and "privkey.pem") in this folder:
    ```properties
    📂server
       📂ssl               # create this folder.
          📝cert.pem
          📝chain.pem
          📝privkey.pem
    ```

12. **Start the Server with SSL** 🚀
    - After setting up the SSL folder, use the following command to run the server with SSL:
    ```bash
    npm run ssl
    ```

13. **Installation Completed** 🎉
    - All the necessary installation steps for MelodyMine are now complete. At this point, you should have your server up and running. Keep in mind that using SSL and configuring Apache or Nginx is recommended for a production environment.

14. **Configure Apache Virtual Hosts** 🌐
    - For SSL setup, you can use [CertBot](https://certbot.eff.org/instructions), and for Apache, you can follow the [Apache installation guide](https://ubuntu.com/tutorials/install-and-configure-apache#1-overview) for your Linux distribution. and then run this commands.

```bash
sudo a2enmod ssl
sudo a2enmod proxy
sudo a2enmod proxy_balancer
sudo a2enmod proxy_http
sudo a2enmod rewrite
sudo systemctl restart apache2
```


15. **Restart Apache** 🔄
    - After completing the SSL and Apache/Nginx setup, configure your Apache virtual hosts. Below are configurations for your "melodymine.conf" and "melodymine-le-ssl.conf" files. Update the "ServerName" and server details accordingly.

*melodymine.conf:* 📂


```properties
<VirtualHost *:80>
  ProxyPreserveHost On
  ProxyRequests Off
  ServerName melodymine.taher7.ir

  ProxyPass / http://localhost:3000/
  ProxyPassReverse / http://localhost:3000/

RewriteEngine on
RewriteCond %{SERVER_NAME} =melodymine.taher7.ir
RewriteRule ^ https://%{SERVER_NAME}%{REQUEST_URI} [END,NE,R=permanent]
</VirtualHost>

<VirtualHost *:80>
  ProxyPreserveHost On
  ProxyRequests Off
  ServerName app.taher7.ir # change to your domain.

  # allow for upgrading to websockets
  RewriteEngine On
  RewriteCond %{HTTP:Upgrade} =websocket [NC]
  RewriteRule /(.*)           ws://localhost:4000/$1 [P,L]
  RewriteCond %{HTTP:Upgrade} !=websocket [NC]
  RewriteRule /(.*)           http://localhost:4000/$1 [P,L]

  ProxyPass / http://localhost:4000/
  ProxyPassReverse / http://localhost:4000/
  
  ProxyPass "/melodymine" "ws://localhost:4000/melodymine"
  ProxyPassReverse "/melodymine" "ws://localhost:4000/melodymine"

RewriteEngine on
RewriteCond %{SERVER_NAME} =app.taher7.ir # change to your domain.
RewriteRule ^ https://%{SERVER_NAME}%{REQUEST_URI} [END,NE,R=permanent]
</VirtualHost>
```

*melodymine-le-ssl.conf:* 📂

```properties
# website NextJS client config (https) SSL

<IfModule mod_ssl.c>
<VirtualHost *:443>

  ProxyPreserveHost On
  ProxyRequests Off
  ServerName melodymine.taher7.ir # change to your domain.

  # allow for upgrading to websockets
  RewriteEngine On
  RewriteCond %{HTTP:Upgrade} =websocket [NC]
  RewriteRule /(.*)           ws://localhost:3000/$1 [P,L]
  RewriteCond %{HTTP:Upgrade} !=websocket [NC]
  RewriteRule /(.*)           http://localhost:3000/$1 [P,L]

  ProxyPass / http://localhost:3000/
  ProxyPassReverse / http://localhost:3000/

SSLCertificateFile /etc/letsencrypt/live/melodymine.taher7.ir/fullchain.pem # change to your domain.
SSLCertificateKeyFile /etc/letsencrypt/live/melodymine.taher7.ir/privkey.pem # change to your domain.
Include /etc/letsencrypt/options-ssl-apache.conf
</VirtualHost>
</IfModule>


# Websocket server config (https) SSL 
<IfModule mod_ssl.c>
<VirtualHost *:443>
  ProxyPreserveHost On
  ProxyRequests Off
  
  ServerName app.taher7.ir # change to your domain.
  
  # allow for upgrading to websockets
  RewriteEngine On
  RewriteCond %{HTTP:Upgrade} =websocket [NC]
  RewriteRule /(.*)           ws://localhost:4000/$1 [P,L]
  RewriteCond %{HTTP:Upgrade} !=websocket [NC]
  RewriteRule /(.*)           http://localhost:4000/$1 [P,L]

  ProxyPass / http://localhost:4000/
  ProxyPassReverse / http://localhost:4000/
  
  ProxyPass "/melodymine" "ws://localhost:4000/melodymine"
  ProxyPassReverse "/melodymine" "ws://localhost:4000/melodymine"

SSLCertificateFile /etc/letsencrypt/live/app.taher7.ir/fullchain.pem # change to your domain.
SSLCertificateKeyFile /etc/letsencrypt/live/app.taher7.ir/privkey.pem # change to your domain.
Include /etc/letsencrypt/options-ssl-apache.conf
</VirtualHost>
</IfModule>
```

16. **Access MelodyMine** 📝

After configuring these files, restart the Apache service with the following command:
```bash
sudo service apache2 restart
```

17. **Enjoy MelodyMine** 🚀

🎮 Now, when players enter the domains via HTTPS, they should be able to access MelodyMine. Enjoy web-based Minecraft communication with MelodyMine!
