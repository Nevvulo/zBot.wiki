# **Mod Commands**
### These are moderator commands that can only be accessed by people with the "Fleece Police" role.

## ping / pong
Simply replies back to the user with one of five random responses.
Serves the same purpose as `_bot:ping_` / `_bot:pong_`.

**USAGE:** `_mod:ping_`
           `_mod:pong_`

## help
Prints a message that displays all of the available commands and their usage.
Displays the normal user help, then prints all available mod commands shortly after.

**USAGE:** `_mod:help_`

## filter
Toggles the expletive filter on or off. Entering no arguments will simply
print which state the filter is currently in.

**USAGE:** `_mod:filter [on/off]_`  
**DEFAULT:** `_on_`

## mod
Toggles whether or not moderation is turned on or off. Entering no arguments 
will simply print what state moderation is currently in.

**USAGE:** `_mod:mod [on/off]_`  
**DEFAULT:** `_on_`

## deletemessages
Toggles whether or not messages from the bot will automatically be deleted. Toggling this on will automatically delete any new messages created by the bot after 10 seconds (with exceptions to a few predetermined messages).

**USAGE:** `_mod:deletemessages_`  
**DEFAULT:** `_off_`

## warn
Gives a warning to a specified user with a reason. Entering `mod:warn [user] [reason]` at first will prompt you to confirm this action. Typing `mod:warn` after this will confirm the warning and successfully warn the user. The `user` argument currently only works if you mention the user.

**USAGE:** `_mod:warn [user] [reason]_`  

## ban
Bans a specified user with a reason. Entering `mod:ban [user] [reason]` at first will prompt you to confirm this action. Bans should only be established if you have a legitimate reason to ban said user. Typing `mod:ban` again will confirm the ban and will ban the user from the server. In addition to this, `mod:ban` will also automatically remove their previous messages from 7 days ago. 

**USAGE:** `_mod:ban [user] [reason]_`  

## softban
Bans and then immediately unbans a user from the server with a reason. Entering `mod:softban [user] [reason]` at first will prompt you to confirm this action. Softbans should only be established if you have a legitimate reason to ban said user. Typing `mod:ban` again will confirm the ban and will ban the user from the server, and then instantly unban them, at which they can then rejoin the server if given an invite code. Most commonly used to quickly get rid of any incriminating messages from the user.

**USAGE:** `_mod:softban [user] [reason]_`  

## reboot
Tells XailBot to re-establish a connection to the server. Keep in mind this is different from 'restarting' the bot, which will terminate the process and clear all memory.

**USAGE:** `_mod:reboot_` 

## cancel
Cancels a pending operation. For example, say you accidentally used `mod:warn` on the wrong user. When it tells you to confirm the operation, simply type `mod:cancel`, and it will stop the warn command from commencing.

**USAGE:** `_mod:cancel_` 

## uinfo
Grabs any known information about the user and sends it as an "embed". This information includes the current username, the current nickname, the time of account creation, the time the user joined the server, as well as their User ID.

**USAGE:** `_mod:uinfo [mention user]_` 

## rm
Deletes a specified number of messages from the current channel. It's important to note that any messages from more than 14 days ago will not be deleted, as Discord has a hard-coded cap on deleting messages.

**USAGE:** `_mod:rm [number of messages]_` 

## say
Simply gets what you say in the command, and sends that as a message under the bot account. You can also use formatting and emojis in this command.

**USAGE:** `_mod:say [message]_` 

## poll
Creates a poll where people can post reactions to and you can tally the total number of reactions as votes. This command is very useless, and it may be removed.

**USAGE:** `_mod:poll [message]_` 

## setgame
**Note; _only people with the "Adept Fleece Police" role can execute this command._  **
Allows the user to set what the bot is playing to a custom message.

**USAGE:** `_mod:setgame [message]_` 
***
