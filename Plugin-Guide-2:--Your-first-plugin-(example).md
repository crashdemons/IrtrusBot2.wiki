On this page we will discuss how to make a simple plugin.  In this example, we will make a plugin to automatically respond to incoming chat messages (PRIVMSGs) in a plugin as an example of handling CHAT events.



# The basics
Using the directions in previous guide pages you should have a plugin skeleton which is a java application with your main class appearing like the following, and you should also have IrtrusBot.jar added as a library/dependency.

	package irtrusbot.plugin.helloworld;
	import irtrusbot.*;
	/**
	 *
	 * @author crash
	 */
	public class Plugin_helloworld extends IrcPlugin {

		public Plugin_helloworld () { //constructor - set plugin information and defaults.
			name="helloworld";
			version="1.0";
			description="Example IrtrusBot2 Plugin";
		}
		
		@Override
		public IrcEventAction handleEvent(IrcEvent event){//handle an event notification from the bot and tell the bot what to do with it.
			switch(event.type){
				case BOT_START://any startup routines needed
				break;
				case BOT_STOP://any shutdown routines needed.
				break;
			}
			return IrcEventAction.CONTINUE;//don't block this event from being sent to other plugins.
		}
		
		public static void main(String[] args) {
			// unused
		}
		
	}

It's important to note here that your main() method is not used by IrtrusBot, however your constructor should contain some very important information:  You should define your plugin's name, version, and description strings as well as any default settings you want to use (See Configuration Settings for more information)

You should also override the 'handleEvent' method of IrcPlugin which will allow you to receive messages in the form of event notifications. (IrcEvent objects).

# Receiving Chat messages
Like other events, chat messages can be captured for you to process through the handleEvent(...) function in the form of an 'event' object.
For a chat message, there will be two separate events received: an event of type COMMAND containing the IRC Command which was not further processed, and an event of type CHAT which provides an IRC Message object with simpler to use information.  We will only be looking at the CHAT event in this example.


Firstly, we can start by adding another case under the BOT_START and BOT_STOP lines.

				case CHAT://capture any chat messages
				{
					break;
				}

Now, because IrtrusBot allows plugins to analyze both incoming and outgoing messages, the first thing we want to process for the message though is to make sure this chat message is coming in to us and not being sent to the server.  To do this we can look at the 'direction' property of the event and ignore messages that are being sent out (inside our case statement)

					if(event.direction==IrcDirection.SENDING) break;

Then we can look back at the structure of the event.  For a CHAT event, event provides us with the 'message' property which is an IrcMessage object.  This object gives is useful fields like 'from', 'to', and 'text'.  For our own ease, let's extract this property into a variable.

					IrcMessage im = event.message;

Now, let's say we want to just capture any message starting with "~helloworld"
We can do this with the following line

					if( im.text.startsWith("~helloworld") )
					{
						//reply with something here.
					}

Once you've captured the message you like, you can move on to creating a reply.
You can do this yourself as described below, or use a newer method of IrcBot that will do this for you (skip to 'using our reply method')


# Creating a reply to an IrcMessage (Chat Message) (optional)
Firstly, to be able to send anything, you will have to use an 'event' object to notify the bot and other plugins, just like the bot notifies you.  Second, you will want to make sure you send an IRC Command so that your reply can be sent and understood by the server. (NOTE: At this current time, IrtrusBot will not handle outgoing CHAT events, only COMMANDs)

So, to ease this, let's make an easy to reuse method in your plugin class called 'postReply' with a few parameters: the message you're replying to, your reply in text, and whether you'd like to reply directly to the user by Private Message or in the same channel.

	    private void postReply(IrcMessage im, String replytext, boolean direct){
	       //send reply here
	     }

First we need to create our reply to the message.  We can do this with the helpful 'getReply' method in IrcMessage made for this purpose.  'getReply' expects three parameters: the from account, the reply text, and whether the reply should be direct.  If the reply is 'direct' and the original message came from a channel, the reply will be made in a private message and not to the channel, if it not 'direct' it will be made to the same channel.  The from account can be gathered from our current 'session'.

	        IrcMessage reply = im.getReply(session.account,replytext,false);

Next we need to convert this message into a command

	        IrcCommand ic = new IrcCommand(im.toOutgoing());

And finally, we can create a COMMAND event. (State information is not needed in this event) and Posted to the plugin manager to handle:

	        IrcEvent event = new IrcEvent(IrcEventType.COMMAND,IrcState.UNDEFINED,IrcState.UNDEFINED, ic);//make an event notification to send this message
	        event.direction=IrcDirection.SENDING;//outgoing
	        postEvent(event);//notify the bot/plugin manager of event

And that's it, now we can use our function in the case from earlier.
# Using our reply method
Inside the case mentioned earlier, we can use our new reply method as follows if for instance we wanted to reply with "Hello world" to the input of "~hello world"

						postReply(im, "Hello World!", false);

As mentioned above, this function is equivalent to a newer method in the 'bot' process:

						bot.sendReply(im, replytext, false)

# Complete example
	package irtrusbot.plugin.helloworld;
	import irtrusbot.*;
	/**
	 *
	 * @author crash
	 */
	public class Plugin_helloworld extends IrcPlugin {

		public Plugin_helloworld () { //constructor - set plugin information and defaults.
			name="helloworld";
			version="1.0";
			description="Example IrtrusBot2 Plugin";
		}
		
		@Override
		public IrcEventAction handleEvent(IrcEvent event){//handle an event notification from the bot and tell the bot what to do with it.
			switch(event.type){
				case BOT_START://any startup routines needed
				break;
				case BOT_STOP://any shutdown routines needed.
				break;
				case CHAT://PRIVMSG's being received or sent (channel and private messages)
				{
					if(event.direction==IrcDirection.SENDING) break;//ignore outgoing messages.
					IrcMessage im = event.message;//gives the to, from, text part
					if(im.text.startsWith("~helloworld")){//check if post was a command
						postReply(im, "Hello World!", false);//or use bot.sendReply(im, "Hello World!", false)
					}
					break;
				}
			}
			return IrcEventAction.CONTINUE;//don't block this event from being sent to other plugins.
		}
		
		private void postReply(IrcMessage im, String replytext, boolean direct){
			IrcMessage reply = im.getReply(session.account,replytext,false);
			IrcCommand ic = new IrcCommand(im.toOutgoing());//convert IM to IRC Command tokens
			IrcEvent event = new IrcEvent(IrcEventType.COMMAND,IrcState.UNDEFINED,IrcState.UNDEFINED,ic);//make an event notification to send this message
			event.direction=IrcDirection.SENDING;//outgoing
			postEventNext(event);//notify the bot/plugin manager of event
		}
		
		public static void main(String[] args) {
			// unused
		}
	}
