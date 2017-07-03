# Getting Started

1. Visit our releases page and download the latest version of ZavMessage.
2. Place the ZavMessage.jar file in your plugins folder.
3. Restart your server.
4. Installation is done!

# Configuration

1. Once you have followed the getting started instructions, there will be a folder in your plugins folder called "ZavMessage". Locate and open up that folder.
2. Open config.yml in your preferred text editor.
3. Enter in your own messages in the configuration.

## Configuration Explained
Option | What It Does | Default Value
--- | --- | ---
enabled | This sets whether the plugin is running or not. Change to false to disable the plugin. | true
wordwrap | Should this plugin wordwrap to the next line automatically? Wordwrap should generally be set to false if you're entering your own new lines manually. | false
delay | The amount of seconds in between the processing of each message in the list | 60
permissionsenabled | Should this plugin process permissions? Unless you only want specific players to receive specific messages you can just leave this as true. | false
chatformat | This is the message format which is usually used for a prefix. "%msg" will be automatically replaced with the message in the list. | '[&6ZavMessage&f]: %msg'
messageinrandomorder | Sets weather or not the messages will appear in a random order or in a regular order | false
messages | Set the messages that will be displayed in the chat | List of chat messages
messagesinconsole | Set if you want messages to appear in console | true
requireplayersonline | Set if you want messages to send only if a player is online | true
dontrepeatrandommessages | Set to true if you don't want random messages to be repeated | true
