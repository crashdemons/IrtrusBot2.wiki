This page discusses the advanced topic of how Event notifications received by plugins can be blocked, sent to a specific plugin, or cancelled.

To understand this, we have to introduce two concepts to our explanation of plugins so far, first is Plugin Priority, and the second is the Event Action.

# Plugin Priority
As mentioned before, when an event is posted to the Plugin Manager, it is dispatched to the plugins that are loaded. However, the order in which these plugins receive messages is not arbitrary - rather, it is well defined.

First, in a plugin's constructor, a plugin can define it's priority value. This is numerical value is given where a lower value means a higher priority (receiving events first).  Depending on your use-case, the list of values in IrcPluginPriority are categorized so as you offer you an easy option of values.

Second, when the plugin is loaded, if another plugin has the same priority value, the new plugin's value is incremented (lower priority).

## Some common plugin priority options (from IrcPluginPriority)
In order of highest priority to lowest
 * RAW - Used for connection/IRC protocol level plugins that must not have interference.
 * FILTER - Plugins concerned with filtering spam, translating commands
 * PREPROCESS - Plugins that manipulate data before processed by regular plugins
 * DEFAULT - Your normal plugin that does text response and other operations, tolerable of interference
 * POSTPROCESS - Plugins that manipulate data after being processed by regular plugins before any frontend
 * FRONTEND - Plugins that interact with a user or display information, already processed by other plugins.
 * BOT - A reserved priority level for the bot process used when processing outgoing commands, etc.

Generally, you will not need to use any of these values other than DEFAULT.  If you are planning on creating a Connection Manager of some sort (similar to Plugin_AutoLogin), RAW is suggested.

# Event Actions
You may have noticed that the return type of your plugin's handleEvent method is an IrcEventAction value. The reason for this is relatively simple; Because events are sent to plugins in a defined order, a plugin receiving the event is given a choice of what should happen to the event:

 * CONTINUE - Allow the event to continue to be sent to plugins of lower priority
 * STOP_PROPAGATING - Stop the event from being sent to any lower priority plugins, however it will still be processed by the Bot afterwards.
 * CANCEL_EVENT - Stops the event from being sent, and prevents the bot from processing it.

Note: STOP_PROPAGATING and CANCEL_EVENT only differ with outgoing IRC Commands which are processed by plugins before being sent to the server by the bot.

# Event Filtering / Addressing
Another feature in IrtrusBot is not just the ability for plugins to control whether the next plugin can get a event, but for events to be addressed to specific priority values.

Each event has two properties: priority_min and priority_max.  By default these are set to the minimum and maximum priority values so as to be dispatched to all plugins and the Bot itself.

However, if we set more specific values for min and max priority on an Event and post it to Plugin Manager, Plugin Manager will only dispatch the event to plugins that have priority values that fall between min and max (inclusively).

Furthermore, we can also set priority_min=IrcPluginPriority.BOT and the event will skip all plugin processing and only be seen by the bot itself, which may be useful for sending outgoing IRC Commands without interference.
Similarly, picking a specific plugin value for both min and max will only send the Event to that specific plugin with a matching priority value.

# Event Modification
If you pick a high priority level like FILTER, you can use Event Actions together with Event Addressing in order, this allows you to effectively modify an event before passing it to the next lower priority plugins in the following way:
 * You set your priority to FILTER or PREPROCESS
 * You handle an Event
 * You post a modified copy of the Event with event.priority_min=DEFAULT
 * You return CANCEL_EVENT

Using this, plugins of the lower priority categories only receive your modified event and not the original.