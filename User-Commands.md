# **User Commands**
### These are user commands that can be accessed by everybody on the server by default.
**If a command argument is surrounded by "[]", it means that that argument is *required* for the command to work. If surrounded by "<>", it means that the argument is optional.** 

## ping / pong
Simply replies back to the user with one of five random responses.

**USAGE:** _bot:ping_
           _bot:pong_

## help
Prints a message that displays all of the available commands and their usage.

**USAGE:** _bot:help_

## copyright
Displays information about the license that this program is issued under and other copyright details.

**USAGE:** _bot:copyright_

## warranty
Displays information about the warranty of this program.

**USAGE:** _bot:warranty_

## 8ball
An 8-ball in which you ask a question, and the bot will respond with a randomly generated probability repsonse.

**USAGE:** _bot:8ball [question]_

## afk
Allows the user to set an "away from keyboard" status, and when a user mentions them whilst AFK is active, they will be notified that the mentioned user is AFK.

**USAGE:** _bot:afk_

## equip
A command that allows you to equip items and customise the look of your profile in Xail Bot. This command may seem confusing to use, so I will state exactly what can be done with equip:

`bot:equip list` allows you to list what items can be equipped to your profile.

`bot:equip [slot] [item]` will equip **item** in to **slot** on your profile. For example, if you equip the **essaywriter** badge in to slot **2**, when you view your profile, the **essaywriter** badge will be in **slot 2** of the badges section on your profile. Here is an example: `bot:equip 2 essaywriter`. When equipping a background, **slot** becomes *background*, where **item** is the background you want to equip. For example: `bot:equip background beach`.

`bot:equip [slot / all] empty` will clear whatever is in **slot**, or if using **all**, will clear all slots in your profile back to default.

**USAGE:** _bot:equip [slot] [item]_

## hug
Give someone/something a hug!

**USAGE:** _bot:hug [message]_

## info
Displays information about Xail Bot, such as uptime and memory usage.

**USAGE:** _bot:info_

## items
Displays a picture which shows all of the items (not including backgrounds) that you can obtain.

**USAGE:** _bot:items_

## leaderboard
Shows a leaderboard to see the top [number] (defaults to 5) people with the most experience in the guild.

**USAGE:** _bot:leaderboard <number>_

## math
A command to do calculations with. You give an input, and if there are no errors, it'll give you an output. Can do conversions, basic algebra and other mathematics.

**USAGE:** _bot:math [message]_

## profile
Displays your profile and information about you on Rainbow Gaming, such as your level, experience, role and what badges you have earned. This can be customised using `bot:equip`.

**USAGE:** _bot:profile_

## stats
A simplified version of profile, only showing statistics like your experience and your level.

**USAGE:** _bot:stats_

## tag
A command to view pre-made tags.

**USAGE:** _bot:tag [tag]_

***


Please keep in mind that some of these commands are still in development, and may change in the future.