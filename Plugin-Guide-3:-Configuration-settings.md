This page discusses the use of configuration files and defaults in your plugin in order to save and load settings.  

IrtrusBot seeks to make loading and saving configuration settings as easy as possible by eliminating the need for you to create and access a file. You simply define default values, and decide when to save the config, and IrtrusBot will maintain the configuration files for you and load the config automatically when your plugin starts.

# Review - Java Properties
In IrtrusBot, Properties objects are used as a collection of your settings
Individual settings can be changed or read by using the .getProperty(name) and .setProperty(name,value) methods on a Property object.

For more information, refer to this specification: https://docs.oracle.com/javase/8/docs/api/java/util/Properties.html

# Plugin configuration
In a particular plugin, you have two Property objects: 'defaults' and 'config' representing the default values of your settings, and the currently loaded values of your settings.  There are also two methods: saveConfig() and loadConfig() which save or load the 'config' property object to your plugin's configuration file.

By default, IrtrusBot plugins save configuration settings in Java ".properties" files in the "/config/" directory of IrtrusBot, with the filename being defined by the plugin's name. The format of this file is very similar to the INI file format.


Configuration settings are generally used in the following order:

1. Your plugin class is loaded by IrtrusBot during startup
1. Your constructor is run, You set any default values (in 'defaults')
1. The Plugin Manager initializes your plugin, which loads configuration settings from your configuration file into 'config' (or 'defaults' if configuration is missing)
1. IrtrusBot sends BOT_START event to your plugin when plugins have been initialized, and you read any values you'd like with config.getProperty(...)
1. (Normal Events), the config can be accessed or saved as desired.
1. When the bot is being shutdown, BOT_STOP event is sent to the plugin. You save your config

For good form in keeping with step 2, firstly you should set all default property values you want to use in your constructor, for example:

	public Plugin_autologin(){
		name="autologin";
		version="2.1";
		description="Performs automatic connection, login, and channel join operations.";
		
		defaults.setProperty("server","irc.freenode.net");
		defaults.setProperty("port","6667");
		defaults.setProperty("nick","IrtrusBot");
	}

Next, when your your plugin is ready and you receive BOT_START, you can retrieve settings for the first time, if desired:

        switch(event.type){
            case BOT_START:
                server=config.getProperty("server");
                port=config.getProperty("port");
                nick=config.getProperty("nick");
                break;
			...
Which of course you can get or set during other events and normal operation as well.
You can also save your config during this time if desired.

                nick=config.getProperty("nick");
                ...
                config.setProperty("nick","bob");
                saveConfig();// IrcPlugin method

When the bot is being shutdown with BOT_STOP you may also want to save your config since this is the last opportunity to do so:

        switch(event.type){
            ...
            case BOT_STOP:
                saveConfig()
                break;
            ...

# Sample configuration file
Example of file /config/autologin.properties :

	#AutoLogin plugin configuration
	#This file should be places in your IrtrusBot 'config' folder (which is located in the same directory as the jar)
	#IRC Server and Port to connect to
	server=irc.freenode.net
	port=6667
	#Nickname for to use for this session
	nick=IrtrusBot