Welcome to the IrtrusBot2 wiki!

# What is IrtrusBot
IrtrusBot is the base for an IRC Bot or IRC Client, it supplies easy connection control and IRC Command processing capability, but it's behavior is defined solely by plugins - that is, it starts and then listens for data and instructions from plugins only.


By default the base program only does several things:

1. Loads plugins into the bot and enables them to receive Event messages
2. Sends a standard "Starting" event message (BOT_START)
3. If a connection is open, processes any incoming commands to events. (COMMAND)
4. When the bot is told to Quit, it stops processing and sends a standard "Stopping" message (BOT_STOP)

# What is a plugin?
An IrtrusBot plugin is a Java program built specifically to handle event messages supplied by the Bot, and which can control aspects of the bot's connection and behavior.

Generally, to use a plugin, there should be a directory named 'plugins' along with your IrtusBot.jar program - plugins you want to be loaded when IrtrusBot starts should be placed in that directory.

# How does one write a plugin?
You can get started writing plugins for IrtrusBot by doing some small things:

1. Download the newest IrtrusBot.jar file from the respository and add it as a library to your project.
2. Import irtrusbot.* classes (or as needed).
3. Make sure your main class Extends IrcPlugin.
4. Override the handleEvents method and perform actions based on the events received.

NOTE:  Your main class must be set as your Main-Class in the manifest file of your JAR

NOTE:  IrcPlugin supplies a blank main() method so that you can use your plugin class as the entry-point without writing one.  The method is unused by the bot itself.

#Are there any existing plugins/examples to make life easier?
Several plugins are in development at this time including:

Plugin_AutoLogin (performs automatic IRC login and channel joining), and 

Plugin_UserCommands (which will allow better organization and use of IRC Bot commands from channels and private messages).

