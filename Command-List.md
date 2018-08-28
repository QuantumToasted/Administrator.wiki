## Utility
|Command|Summary|Usage|
|---|---|---|
|`!!commandcooldown`<br>`!!cmdcd`|Add a custom cooldown for a command.|`!!cmdcd xpstats 1m`|
|`!!removecommandcooldown`<br>`!!removecmdcd`|Remove a custom cooldown for a command.|`!!removecmdcd xpstats`|
|`!!lookingtoplaydms`<br>`!!ltpdms`|Modify your Looking to Play DM preferences.<br>Specify no arguments to view your current preferences.<br>Disabling this will cause the bot to no longer DM you when a Looking to Play role expires.|`!!ltpdms`<br>`!!ltpdms disable`|
|`!!lookingtoplay`<br>`!!ltp`|Toggle "Looking to Play" status on yourself for a duration.<br>This role lasts as long as you specify (up to the guild's maximum allowed time).<br>To remove the role from yourself early, simply use the command with no time specified.|`!!ltp 2h`<br>`!!ltp`|
|`!!say`|Send a message in a specified channel (defaults to the current channel).<br>Supports TOML embeds.|`!!say #somechannel no u`<br>`!!say no memes`|
|`!!edit`|Edit a message created by the bot by channel and message ID.<br>Supports TOML embeds.|`!!edit #somechannel 0123456789 haha my message is edited!`|
|`!!mentionrole`|Mention a role in the current channel.<br>If the role is not already mentionable, it will be temporarily made mentionable.|`!!mentionrole Some Role`|
|`!!remindme`<br>`!!remind`<br>`!!remind me`|Set a reminder for yourself. Limited to 5 per user, minimum of 1 minute duration.<br><br>*Note: You must be able to receive DMs from the bot to be notified when a reminder expires.*|`!!remind 1h do dishes or something.`|
|`!!reminders`|Display a list of reminders for yourself.|`!!reminders`|
|`!!removereminder`<br>`!!remindrm`|Remove one of your reminders by ID.|`!!remindrm 3`|
## Suggestions
|Command|Summary|Usage|
|---|---|---|
|`!!suggest`|Create a suggestion for the guild. Requires the suggestion channel to be set up.<br>You may attach an image to your message to have it embedded into the suggestion.|`!!suggest delete #somedeadchannel pls`|
|`!!suggestionremove`<br>`!!suggestionrem`|Remove a suggestion by ID.<br>If in a guild, removes another's suggestion.<br>If in DMs, removes only your own suggestion.|`!!suggestionrem 1`|
|`!!approvesuggestion`<br>`!!approve`|Approve a suggestion by ID with an optional reason.|`!!approve 5`<br>`!!approve 10 we'll have to work on implementing this.`|
|`!!denysuggestion`<br>`!!deny`|Deny a suggestion by ID with an optional reason.|`!!deny 5`<br>`!!deny 10 STOP SUGGESTING THIS`|
|`!!suggestiondms`|Enable or disable the bot's DM to you when you make a suggestion.|`!!suggestiondms disable`|
## ReactionRoles
|Command|Summary|Usage|
|---|---|---|
|`!!addreactionrole`<br>`!!addrr`<br>`!!arr`|Add a reaction role listener for this guild by channel, message, emote, and role.<br>Maximum 25 per guild.|`!!arr #somechannel 0123456789`|
|`!!getreactionroles`<br>`!!getrr`<br>`!!grr`|Get a list of reaction roles for this guild.<br><br>*Note: grrrrrrrrrrrrrrrrrrrrrr*|`!!grr`|
|`!!removereactionrole`<br>`!!removerr`<br>`!!rrr`|Remove a reaction role by ID.|`!!rrr 5`|
## Profile
|Command|Summary|Usage|
|---|---|---|
|`!!xpstats`<br>`!!xp`|Show guild and global XP stats for a user. Defaults to yourself if no user is specified.<br><br>*Note: If used in DMs, only global XP will be displayed.*|`!!xp`<br>`!!xp @SomeUser`|
|`!!xpbackgrounds`<br>`!!xpbgs`|Get the current count of XP backgrounds.|`!!xpbackgrounds`|
|`!!xpbackground`<br>`!!xpbg`|Preview an XP background by number.<br>Supply no arguments to show a random XP background.|`!!xpbackgrounds`|
|`!!setbackground`<br>`!!setbg`|Change your XP background.<br>Use `!!xpbackgrounds` to view the available backgrounds.<br><br>*Note: A value of 0 will cycle randomly through all backgrounds.*|`!!setbg 5`|
|`!!setinfo`|Set your profile's info text. Will be trimmed to 75 characters.|`!!setinfo don't look at me, i'm hideous`|
|`!!levelupnotifications`<br>`!!levelup`|Modify your level up notification preferences.<br>Supply no arguments to view your current settings.<br>You can choose any (space-separated) combination of the below, or simply use `none` to disable them entirely.<br>```<br>None<br>Reaction<br>Channel<br>DM<br>```<br><br>*Note: Level up notification settings (except for DM) must adhere to the guild's settings and may not show for you if they are disabled.*|`!!levelup none`<br>`!!levelup dm reaction`<br>`!!levelup channel`|
|`!!globalleaderboard`<br>`!!glb`|Show the current global XP leaderboard. Supply a page number to view more (default: 1).|`!!glb`<br>`!!glb 2`|
|`!!leaderboard`<br>`!!lb`|Show the current guild XP leaderboard. Supply a page number to view more (default: 1).|`!!lb`<br>`!!lb 2`|
## Phrases
|Command|Summary|Usage|
|---|---|---|
|`!!addphrase`<br>`!!setphrase`|Add your own personal phrase.<br>Messages sent in this guild containing this phrase will increment its stats.|`!!addphrase haha yes`|
|`!!removephrase`<br>`!!remphrase`|Remove your personal phrase and all data.<br>Moderators can remove another user's phrase by mentioning them after the command.|`!!remphrase`<br>`!!removephrase @SomeUser`|
|`!!phrasestats`<br>`!!phrase`|Show phrase data for a user's phrase.<br>Defaults to yourself if no user is specified.|`!!phrase`<br>`!!phrase @SomeUser`|
|`!!searchphrase`<br>`!!sphrase`|Search for a phrase by name and return the closest five matches.|`!!sphrase haha yes`|
## Permissions
|Command|Summary|Usage|
|---|---|---|
|`!!addcommandpermission`<br>`!!addcmdperm`<br>`!!acp`|Add a permission to the permission list for a command.<br>You can set a permission for the guild, a role, a channel, or a user.<br>See **Usage** for examples.<br><br>*Note: Permissions always check the most recently added permission when checking if a command can be used.*|`!!acp commandName disable @SomeUser`<br>`!!acp commandName enable #somechannel`<br>`!!acp commandName disable Some Role`<br>`!!acp commandName enable`|
|`!!addmodulepermission`<br>`!!addmodperm`<br>`!!amp`|Add a permission to the permission list for a module.<br>You can set a permission for the guild, a role, a channel, or a user.<br>See **Usage** for examples.<br><br>*Note: Permissions always check the most recently added permission when checking if a command can be used.*|`!!amp moduleName disable @SomeUser`<br>`!!amp moduleName enable #somechannel`<br>`!!amp moduleName disable Some Role`<br>`!!amp moduleName enable`|
|`!!removepermission`<br>`!!removeperm`<br>`!!rp`|Remove a permission from the permission list by ID, or removes the last permission if no ID is specified.|`!!rp 10`<br>`!!rp`|
|`!!listpermissions`<br>`!!listperms`<br>`!!lp`|List the current permission list (20 per page). Supply a page number to view additional permissions.|`!!lp`|
## Moderation
|Command|Summary|Usage|
|---|---|---|
|`!!ban`<br>`!!b`|Ban a user with a supplied reason.|`!!ban @SomeUser Your behavior is toxic.`|
|`!!unban`|Unban a user by user ID.|`!!unban 0123456789`|
|`!!hackban`|Ban a user by user ID, with a supplied reason.<br><br>*Note: this command will not work on members in the guild.*|`!!hackban 0123456789 Circumventing punishment is not allowed.`|
|`!!softban`<br>`!!sb`|Softban a user with an optional reason.<br><br>*Note: A softban is just a ban+unban, which will prune messages.*|`!!sb @SomeUser Be a considerate human being.`|
|`!!kick`<br>`!!k`|Kick a user with a supplied reason.|`!!kick @SomeUser Get out.`|
|`!!mute`|Mute a user. You may specify just a reason (for a permanent mute), or a duration and reason.<br>You may use `!!mute @SomeUser #somechannel` to mute them from a guild channel or category.<br><br>*Note: Mutes over 24 hours (including permanent mutes) may be appealed. Single channel mutes will not generate an appeal/case.*|`!!mute @SomeUser stop spamming.`<br>`!!mute @SomeUser 1h Shut up.`|
|`!!unmute`|Unmutes a muted user.<br>You may use `!!unmute @SomeUser #somechannel` to unmute them from a guild channel or category (if they are already muted).|`!!unmute @SomeUser`|
|`!!warn`|Warns a user with a specified reason.<br>If a user accumulates warnings, they will automatically be punished.<br>See the command `!!warnpunish` for more information.|`!!warn @SomeUser don't spam.`|
|`!!showwarnings`<br>`!!warnings`|Show warnings given to a specific user.|`!!warnings @SomeUser`|
|`!!warnpunishlist`<br>`!!warnpl`|View the current warning punishment list.|`!!warnpl`|
|`!!warnpunish`<br>`!!warnp`|Set a particular punishment type for a certain number of warnings.<br>Supported types are: `Mute`, `Kick`, `Softban`, `Ban`<br>You may specify no type to remove the warning punishment for that warning count.<br><br>*Note: When specifying a mute, you may specify a duration for the mute, or it will default to being permanent.*|`!!warnp 2 mute 1h`<br>`!!warnp 3 kick`<br>`!!warnp 5`|
|`!!prune`<br>`!!purge`<br>`!!delet`|Delete some messages in the current channel.<br><br>Supply no arguments to delete the bot's last 20 messages.<br>Supply a number to delete the last `x` messages.<br>Supply a user to delete the last 10 messages they sent.<br>Supply a user and a number to delete the last `x` messages they sent.|`!!prune`<br>`!!prune 50`<br>`!!prune @SomeUser`<br>`!!prune @SomeUser 50`|
|`!!revoke`|Revoke a ban or mute by ID.|`!!revoke 123`|
|`!!punishmentcase`<br>`!!case`|Show information about a given punishment case by ID.|`!!case 1234`|
|`!!punishments`<br>`!!cases`|Show a list of punishment cases, ordered by most recent first.<br>Supply a page number to view additional cases (defaults to the first page).|`!!cases 5`|
|`!!addreason`<br>`!!reason`|Supply a reason for a punishment that does not have one.|`!!reason 1234 Don't spam.`|
|`!!appeal`|Appeal a ban or mute by ID with a supplied appeal message.<br><br>*Note: This command can only be used in bot DMs.*|`!!appeal 123 I apologize for my behavior.`|
## Info
|Command|Summary|Usage|
|---|---|---|
|`!!prefix`|Gets or sets the guild's prefix.<br> Use the default prefix `!!` to see the guild's prefix if the prefix is unknown.<br><br>*Note: Prefixes are limited to {prefixmaxlength} characters in length. If you wish to have (trailing) space in your prefix, wrap it in "quotes ".*|`!!prefix`<br>`!!prefix .`|
|`!!userinfo`<br>`!!uinfo`<br>`!!whois`|Gets a user's info, including roles, join date, and other info. Defaults to yourself if no user is specified.<br>Supports searching for any user (even ones not in the guild) by ID only.|`!!uinfo`<br>`!!uinfo @SomeUser`|
|`!!avatar`<br>`!!av`|Gets a user's avatar. Defaults to yourself if no user is specified.|`!!avatar`<br>`!!avatar @SomeUser`|
|`!!guildinfo`<br>`!!ginfo`<br>`!!serverinfo`<br>`!!sinfo`|Get's the guild's information, including owner, creation date, and other information.|`!!ginfo`|
|`!!ping`|Checks the bot's Discord API latency.|`!!ping`|
|`!!help`<br>`!!h`|Have the bot DM you a help message, or get help for a specific command.|`!!help`<br>`!!help commandName`|
|`!!modules`|Get a list of module names currently available for use.|`!!modules`|
|`!!commands`<br>`!!cmds`|Get a list of command names and aliases for a specific module.|`!!commands Utility`|
|`!!stats`|Get bot stats, including total presence, commands run, and memory usage.|`!!stats`|
## Fun
|Command|Summary|Usage|
|---|---|---|
|`!!big`<br>`!!expand`|Blow up an emote or emoji.|`!!big 😩`|
|`!!startvote`<br>`!!vote`|Start a vote in the current channel.|`!!vote ban all mods`|
|`!!rate`|Rate something (or someone) out of 10.|`!!rate team fortress 2`<br>`!!rate @SomeUser`|
|`!!8ball`<br>`!!8`|Ask the Magic 8-ball a question.|`!!8ball will I die tomorrow?`|
|`!!randomtip`<br>`!!tip`|Get a random tip about a TF2 class. Supply no arguments to get a random tip about a random class.|`!!tip`<br>`!!tip scout`|
## CustomCommands
|Command|Summary|Usage|
|---|---|---|
|`!!addcustomcommand`<br>`!!addcc`<br>`!!acc`|Add a custom command with a trigger, optional cooldown, and response.<br>Supports TOML embeds.|`!!addcc hug 10s you just got hugged!`<br>`!!addcc boop booped!`|
|`!!listcustomcommands`<br>`!!listcc`<br>`!!lcc`|List custom commands for this guild.<br>Supply a page number to view more.|`!!lcc`<br>`!!lcc 2`|
|`!!removecustomcommand`<br>`!!removecc`<br>`!!rcc`|Remove a custom command by ID.|`!!rcc 10`|
## Configuration
|Command|Summary|Usage|
|---|---|---|
|`!!showconfig`<br>`!!config`|Show this guild's configuration.|`!!showconfig`|
|`!!prefix`|Gets or sets the guild's prefix.<br>Use the default prefix `!!` to see the guild's prefix if the prefix is unknown.<br><br>*Note: Prefixes are limited to {prefixmaxlength} characters in length. If you wish to have (trailing) space in your prefix, wrap it in "quotes ".*|`!!prefix`<br>`!!prefix .`|
|`!!muterole`|Gets or sets the guild's mute role.<br><br>Supply no arguments to view the current mute role (if set).<br>Use `!!mute` to automatically apply this role to a user.|`!!muterole Silenced`<br>`!!muterole disable`|
|`!!ltprole`|Gets or sets the guild's Looking to Play role.<br><br>Supply no arguments to view the current LTP role (if set).<br>Use `!!ltp` to automatically apply this role to yourself.|`!!ltprole Looking to Play`<br>`!!ltprole disable`|
|`!!ltpduration`|Gets or set the guild's Looking to Play role maximum duration.<br><br>Supply no arguments to view the current maximum duration.<br>This timeout has a minimum of 1 minute, but you may specify `0` to disable it.<br><br>*Note: Expired Looking to Play role assignments are checked every 20 seconds and may not be accurate to the second.*|`!!ltpduration 0`<br>`!!ltpduration 4h`|
|`!!log`|Log an event in the current channel.<br><br>If the current event is already being logged in this channel, it will be disabled.<br>If the current event is being logged in another channel, it will be switched to this channel.<br>Currently supported log types: ```<br>All<br>Warn<br>Appeal<br>Mute<br>Join<br>Leave<br>Ban<br>Unban<br>MessageDelete<br>MessageUpdate<br>```<br><br>*Note: some commands require events to be logged to function correctly, notably Appeal, (Un)Ban, (Un)Mute, and Warn.*|`!!log appeal`|
|`!!suggestionchannel`|Gets or sets the guild's suggestion channel.<br>Supply no arguments to view the current channel (if set).<br>Use `!!suggest` to add a suggestion to that channel.|`!!suggestionchannel #suggestions`|
|`!!suggestionarchivechannel`|Gets or sets the guild's suggestion archive channel.<br>Supply no arguments to view the current channel (if set).<br>|`!!suggestionarchive #suggestion-archive`|
|`!!greetings`|Enable or disable greeting functionality for this guild.<br>Supply no arguments to view the current status of it.<br>Use `!!greetchannel` to set the greeting channel.<br>Use `!!greetmessage` to set the greeting message.<br>Use `!!greettimeout` to set the greeting timeout.|`!!greetings enable`|
|`!!greetchannel`|Sets the guild's greeting channel.<br>Supply no arguments to view the current channel (if set).<br>Use `!!greetings enable` to enable greetings.<br>Use `!!greetmessage` to change the greeting message.<br>Use `!!greettimeout` to change the greeting timeout.|`!!greetchannel #welcome`|
|`!!greettimeout`|Sets the guild's greeting message timeout.<br>Supply no arguments to view the current timeout.<br>To disable the timeout, simply supply `0`.<br>Use `!!greetings enable` to enable greetings.<br>Use `!!greetmessage` to change the greeting message.<br>Use `!!greetchannel` to set the greeting channel.<br>|`!!greettimeout 1m`<br>`!!greettimeout 0`|
|`!!greetmessage`<br>`!!greetmsg`|Sets the guild's greeting message. Supports TOML embeds.<br>Supply no arguments to view the currently set greeting message.<br>Use the placeholder `{guild.name}` and `{user.mention}` for the guild name and user mention, respectively.<br>Use `!!greetings enable` to enable greetings.<br>Use `!!greettimeout` to change the greeting timeout.Use `!!greetchannel` to set the greeting channel.<br>|`!!greetmessage Welcome to {guild}, {user}!`|
|`!!upvotearrow`|Sets the guild's upvote arrow emote.<br>Supply no arguments to view the currently set emote.<br>The `!!vote` and `!!suggest` commands utilize this emote.|`!!upvotearrow ⬆`|
|`!!downvotearrow`|Sets the guild's downvote arrow emote.<br>Supply no arguments to view the currently set emote.<br>The `!!vote` and `!!suggest` commands utilize this emote.|`!!downvotearrow ⬆`|
|`!!levelupemote`|Sets the guild's level up emote icon.<br>Supply no arguments to view the currently set emote.<br>This emote is used when reacting to a message which results in a user leveling up.|`!!levelupemote 🎉`|
|`!!levelupwhitelist`|Sets the guild's level up notification whitelist.<br>Supply no arguments to view the current whitelist.<br>Supply either `reaction`, `channel`, or both, separated with a space.<br>You may also use `none` to disable any level up notifications.|`!!levelupwhitelist reaction channel`<br>`!!levelupwhitelist none`|
|`!!trackrespects`|Enables or disables respects-tracking functionality on this guild.<br>Supply no arguments to view the current status of it.<br>Typing "F" in any channel will pay your respects once per day.|`!!trackrespects disable`|
|`!!filterinvites`|Enables or disables invite-filtering functionality on this guild.<br>Any invites posted which are not from this guild will be automatically deleted.<br>Supply no arguments to view the current status of it.<br><br><br>*Note: in order to detect invites for this guild to ignore, the bot needs ManageGuild permissions.*|`!!filterinvites enable`|
|`!!phraseminlength`|Sets the guild's minimum phrase length.<br>Supply no arguments to view the current minimum length.<br><br>*Note: Length must be greater than or equal to {phraseminlength}.*|`!!phraseminlength 5`|
|`!!verboseerrors`|Enables or disables verbose errors for this guild.<br>Nearly all command errors will result in a more verbose error message.<br>Supply no arguments to view the current status of it.|`!!verboseerrors enable`|
|`!!trackxp`|Enable or disable guild XP stats and tracking.<br>Supply no arguments to view the current setting.|`!!trackxp disable`|
|`!!xpgaininterval`|Set the guild's XP gain interval.<br>Supply no arguments to view the current value.<br>This is the minimum rate at which users can gain guild XP.|`!!xpgaininteral 10m`|
|`!!xpgainamount`|Sets the guild's XP gain amount.<br>Supply no arguments to view the current value.<br>This is the amount of guild XP a user will gain every interval that they send a message.|`!!xpgainamount 50`|
|`!!bigemotesize`|Sets the guild's big emote size.<br>Supply no arguments to view the current value.<br>Valid values are: **128, 256, 512**<br>This is the size emotes will be when using `!!big`.|`!!bigemotesize 512`|
|`!!resetconfig`|Reset the guild config to all default values.<br>Only usable by the guild owner.|`!!resetconfig`|
|`!!permrole`|Sets the guild's permrole.<br>Supply no arguments to view the current permrole.|`!!permrole`<br>`!!permrole Moderator`|
|`!!addmessagefilter`<br>`!!amf`|Add a message filter by type and name, or just by name.<br>Messages sent matching this filter will be automatically deleted.<br>Supported filter types: `Exact, Contains, Regex` (default: Exact)|`!!amf bad word`<br>`!!amf exact MATCH ME EXACTLY`|
|`!!getmessagefilters`<br>`!!gmf`|Get a list of message filters on this guild.<br>Supply a page number to view more.|`!!gmf`|
|`!!removemessagefilter`<br>`!!rmf`|Remove a message filter by ID.|`!!rmf 5`|
## AdminBase
|Command|Summary|Usage|
|---|---|---|