# **Administrator Commands**
### These are administrator commands that can only be accessed by people with the "Admin" role. The prefix remains the same, but you still need the required role to execute the commands.

## filter
Toggles the expletive filter on or off. Entering no arguments will simply
print which state the filter is currently in.

**USAGE:** `mod:filter [on/off]`  
**DEFAULT:** `on`

## mod
Toggles whether or not moderation is turned on or off. Entering no arguments 
will simply print what state moderation is currently in.

**USAGE:** `mod:mod [on/off]`  
**DEFAULT:** `on`

## deletemessages
Toggles whether or not messages from the bot will automatically be deleted. Toggling this on will automatically delete any new messages created by the bot after 10 seconds (with exceptions to a few predetermined messages).

**USAGE:** `mod:deletemessages`  
**DEFAULT:** `off`

## panic
Toggles whether or not server-wide panic mode is enabled. If panic is enabled, all messages from anyone will be deleted instantly. This command should only be used as a sort of "code red" or "last resort", as anyone at all who tries to chat will automatically have their message removed.

**USAGE:** `mod:panic`  
**DEFAULT:** `off`
