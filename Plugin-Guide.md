On this page we will discuss IrtrusBot plugins, how they work, and the basics of creating one.

# On the structure of IrtrusBot
IrtrusBot implements plugins by loading separate java programs (classloading) that extend the IrcPlugin class. This allows different functionality to be easily swapped in and out of your bot by moving a file rather than recompiling.

To have useful functionality through plugins, this means that both IrtrusBot needs to supply useful functions to them (through the IrcPlugin class), and communicate with them.  In order to communicate, this bot implements a Plugin Manager which monitors the plugins and can dispatch "event" messages between them and the bot itself - like a post office.

Whenever an event is received by the Plugin Manager, it sends it to each plugin which is loaded.*

If a COMMAND event (see Events) sent by a plugin is not blocked by any other plugin, the corresponding IRC protocol command will be sent to the connected IRC Server.

## Major parts
The major parts of the bot are
 * the plugin itself (IrcPlugin),
 * the Plugin Manager (IrcPluginManager) which controls plugins and dispatches events,
 * the Bot process (IrcBot) which maintains program states, runs the manager and creates/handles events regarding state or in interaction with the session.
 * and the session (IrcSession) which contains connection and account information/operations.

From a plugin, you are able to access the 'session', 'bot', and 'manager' through properties of your plugin.

# Event messages
Event messages (IrcEvent) serve as the primary method of action and data transfer for plugins.  Below we see a few common types of 
## What makes up an Event object?
Events can contain a variety of different information. The fields that are actually used depends on the type of event. In particular they may contain:
 * A 'type' specifying the purpose of the event
 * Bot state change information (state and lastState)
 * 'command' - an object that can represent an IRC protocol command
 * 'message' - a processed representation of an IRC PRIVMSG Command
 * 'direction' - a value notifying if an IRC Command is incoming or outgoing
 * 'sdata' - custom text information
 * 'idata' - custom numerical information

## Common types of events
Events are used for a variety of purposes (IrcEventType):
 * BOT_START - An event notifying that the bot has started and plugins should run any startup routines at this time.
 * BOT_STOP - An event notifying that the bot is being stopped and plugins should run any shutdown routines at this time.
 * PLUGIN_DISABLED - An event notifying that the current plugin has been disabled from receiving events (by another plugin or user interaction)
 * PLUGIN_ENABLED - Notifies that the current plugin has been re-enabled to receive events.
 * TICK - An event that is sent roughly every 500ms
 * STATE - An event providing updated information on the bot's current connectivity/login state.
 * COMMAND - An event notifying of an IRC protocol command being sent or received. Always has the 'direction' and 'command' fields set.
 * CHAT - An event notifying of an IRC PRIVMSG being received. Always has the 'message' and 'direction' fields set.
 * CUSTOM - A custom event that can be used to communicate 'sdata','idata' and other fields between multiple plugins freely.

(NOTE: at this time, sent CHAT events cannot be used to communicate with the server, they must be COMMAND messages)

# Bot States
As mentioned in the Event section, the bot will go through different states (IrcState) during the connection process. Checking the current state or waiting for a state change can help you know when to correctly send a message or command to the IRC Server, etc.

By default, these states are handled by the Plugin Manager and caused by human interaction or by a connection manager plugin (such as Plugin_autologin). You may observe the following program states:
 * DISCONNECTED - The bot is not connected to any server (the default state).
 * CONNECTED - The bot is connected to an IRC server, but has sent no account information yet.
 * LOGIN_WAIT - The bot has sent account information to a server but has not received a response.
 * LOGGED_IN - The server has accepted the account information. (NOTE: this does not mean the user is identified with services)
 * JOINED - The bot is currently logged in and in a channel.
 * QUITTING - A plugin or human interaction has queued a shutdown of the bot.
 * QUIT - The bot has closed the session and is shutting down.

#Quick Reference
Below is a list of some useful properties to plugins during typical use. Please refer to the JavaDoc for further options.

## useful Plugin methods and properties
 * session, manager, bot - quick access to the other major parts of the program.
 * defaults - plugin configuration property values used in the absence of a configuration file
 * config - the currently loaded configuration values for the plugin (java.util.Properties)
 * postEvent(event) - A quick way to post a new Event to the Plugin Manager, plugins, and Bot
 * postEventNext(event) - Posts events to only plugins that appear later in priority
 * postEventBot(event) - Posts events that only the Bot can receive, not plugins.
 * loadConfig() - load the configuration for the plugin (defaults will be used in the absence of a configuration file)
 * saveConfig() - save the current configuration to the configuration file.

## useful Session methods and properties
 * account - contains information about the IRC account used (nick, user, host) in IrcOrigin format
 * other fields and methods for a Connection Manager plugin to use

## useful Plugin Manager methods and properties
 * postEvent(event) - Same as with previous definition
 * findPlugin(name) - Get the object for another plugin that is loaded
 * disablePlugin(name) - Disable a plugin from receiving events.
 * enablePlugin(name) - Re-enable a plugin to receive events.
 * Loading new plugins during runtime is not yet supported.

## useful Bot methods and properties
 * state - the current connectivity state of the program.
 * updateState(newstate) - change the state of the program and notify plugins.
 * quit() - Shutdown the bot process.
 * other fields and methods for a Connection Manager plugin to use

## useful classes to reference:
IrcCommand, IrcMessage, IrcEvent (via JavaDoc)
