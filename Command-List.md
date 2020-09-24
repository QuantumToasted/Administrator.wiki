## Aliases
Management of custom command aliases.
|Command|Description|
|---|---|
|`!!alias <alias> <command...>`<br>`!!alias create <alias> <command...>`|Creates a custom alias for a command.<br>`alias`: The name of the custom alias you are creating.<br>`command`: The full name of the command you are creating an alias for.|
|`!!alias list`|Lists all currently created custom command aliases.|
|`!!alias remove <alias...>`<br>`!!alias rem <alias...>`<br>`!!alias rm <alias...>`|Removes a specified custom command alias.<br>`alias`: The name of the custom alias you are removing.|
## Backpack
Provides various information from backpack.tf.
|Command|Description|
|---|---|
|`!!backpack <user...>`<br>`!!backpack profile <user...>`<br>`!!backpack info <user...>`<br>`!!bp <user...>`<br>`!!bp profile <user...>`<br>`!!bp info <user...>`|Gets a user's basic backpack.tf profile information, if they have any.<br>`user`: The Steam profile link or SteamID64 of the user you wish to view information for.|
|`!!backpack bans <user...>`<br>`!!bp bans <user...>`|Get detailed Steam and backpack.tf site ban information about a user, if they have either.<br>`user`: The Steam profile link or SteamID64 of the user you wish to view ban information for.|
|`!!backpack convert <amount> <type>`<br>`!!bp convert <amount> <type>`|Convert a certain amount of one currency to another.<br>`amount`: The amount of currency to convert.<br>`type`: The type of currency. Can be Ref, Keys, Buds, CraftHats.|
|`!!backpack pricecheck <options...>`<br>`!!backpack price <options...>`<br>`!!bp pricecheck <options...>`<br>`!!bp price <options...>`|Attempts to get a price check for a specific TF2 item on backpack.tf.<br>`options`: Options to use when searching for items. Use `--help` for a list of options.|
## Channels
Management of text, voice, and category channels in your server.
|Command|Description|
|---|---|
|`!!channel [channel...]`<br>`!!channel info [channel...]`|Provides basic information about a channel in your server.<br>`channel`: The channel you wish to view information for. Defaults to the current text channel if no channel is provided. **(optional)**|
|`!!channel clone <oldChannel> [newName...]`<br>`!!channel copy <oldChannel> [newName...]`|Clones an existing channel, including its permissions and position.<br>`oldChannel`: The channel you wish to clone.<br>`newName`: The name of the new channel. Defaults to the name of the channel being cloned. **(optional)**|
|`!!channel rename <channel> <newName...>`|Renames an existing channel.<br>`channel`: The channel you wish to rename.<br>`newName`: The new name of the channel.|
|`!!channel delete <channel...>`|Deletes an existing channel.<br>`channel`: The channel you wish to delete.|
|`!!channel slowmode [channel]`|Shows the current slowmode setting, if any, of a specific text channel.<br>`channel`: The channel you wish to view the slowmode for. Defaults to the current channel if no channel is provided. **(optional)**|
|`!!channel slowmode <duration> [channel]`|Updates the slowmode for a specific text channel.<br>`duration`: The duration of time per message for the slowmode.<br>`channel`: The channel you wish to modify slowmode for. Defaults to the current channel if no channel is provided. **(optional)**|
|`!!channel create text <name...>`<br>`!!channel create voice <name...>`<br>`!!channel create category <name...>`|Creates a new text, voice, or category channel.<br>`name`: The name of the channel you wish to create.|
|`!!channel log`|View currently logged events as well as the channel(s) they are logged in.|
|`!!channel log disable`|Disables all logging events that were enabled in the current channel.|
|`!!channel log ban`<br>`!!channel log bans`|Logs users being banned to the current channel.|
|`!!channel log kick`<br>`!!channel log kicks`|Logs users being kicked to the current channel.|
|`!!channel log mute`<br>`!!channel log mutes`|Logs users being muted via the bot to the current channel.|
|`!!channel log warning`<br>`!!channel log warnings`<br>`!!channel log warn`<br>`!!channel log warns`|Logs users being warned via the bot to the current channel.|
|`!!channel log revoke`|Logs users having punishments revoked to the current channel.|
|`!!channel log appeals`<br>`!!channel log appeal`|Logs users appealing punishments to the current channel.|
|`!!channel log messageupdate`|Logs messages being updated to the current channel.|
|`!!channel log messagedelete`|Logs messages being deleted to the current channel.|
|`!!channel log join`<br>`!!channel log joins`<br>`!!channel log joined`|Logs users joining the server to the current channel.|
|`!!channel log leave`<br>`!!channel log left`|Logs leaving the server to the current channel.|
|`!!channel log usernames`<br>`!!channel log username`|Logs users changing their username to the current channel.|
|`!!channel log nicknames`<br>`!!channel log nickname`|Logs users changing their nickname to the current channel.|
|`!!channel log avatar`<br>`!!channel log avatars`|Logs users changing their avatar to the current channel.|
|`!!channel log roles`|Logs users having roles removed or added to the current channel.|
|`!!channel log reactionremove`|Logs users removing reactions from messages to the current channel.|
|`!!channel log announcements`|Logs announcements or status updates from the bot owners to the current channel.<br>**HIGHLY RECOMMENDED.**|
|`!!channel log errors`|Logs non-command errors that occur with the bot, such as permissions being missing, to the current channel.|
|`!!channel log punishments`|Logs the following punishment-related events to the current channel:<br>Ban, Kick, Appeal, Revoke, Mute, and Warn.|
|`!!channel log tally`|Logs users joining AND leaving the server to the current channel|
|`!!channel log messages`|Logs message-related (Update, Delete) events to the current channel.|
|`!!channel settings [channel]`|Views custom bot settings for a specific text channel, as well as their current values.<br>`channel`: The channel you wish to view settings for. Defaults to the current channel if no channel is provided. **(optional)**|
|`!!channel settings enable <setting> [channel]`<br>`!!channel settings disable <setting> [channel]`|Enables or disables a custom bot setting for a specific text channel.<br>`setting`: The setting you wish to enable or disable.<br>`channel`: The channel you wish to change the setting for. Defaults to the current channel is no channel is provided. **(optional)**|
## Emoji
Management of custom server emoji.
|Command|Description|
|---|---|
|`!!emoji <emoji>`<br>`!!emoji info <emoji>`<br>`!!e <emoji>`<br>`!!e info <emoji>`|Views info about a custom emoji from any server.<br>`emoji`: The custom emoji you wish to view info for. Must not be a default Discord emoji.|
|`!!emoji big <emoji>`<br>`!!e big <emoji>`|Blows up an emoji to a much bigger size.<br>`emoji`: The emoji you wish to view. Can be any emoji.|
|`!!emoji delete <emoji>`<br>`!!e delete <emoji>`|Deletes an existing emoji from this server.<br>`emoji`: The emoji you wish to delete.|
|`!!emoji size`<br>`!!e size`|Views the current size emoji will be resized to with the `e big` command.|
|`!!emoji size <size>`<br>`!!e size <size>`|Updates the size emoji will be resized to with the `e big` command.<br>`size`: The new size to resize emoji to. Must be a power of 2, and `16 <= size <= 512`. The default size is 256.|
|`!!emoji create [name...]`<br>`!!e create [name...]`|Creates a new custom emoji from an image you upload.<br>`name`: The name of the new emoji you are creating. Will default to the name of the image you upload. **(optional)**|
|`!!emoji clone <emoji> [newName...]`<br>`!!emoji copy <emoji> [newName...]`<br>`!!emoji steal <emoji> [newName...]`<br>`!!e clone <emoji> [newName...]`<br>`!!e copy <emoji> [newName...]`<br>`!!e steal <emoji> [newName...]`|Clones a custom emoji to your server.<br>`emoji`: The custom emoji you wish to clone.<br>`newName`: The name of the new emoji you are creating. Will default to the name of the emoji you are cloning. **(optional)**|
|`!!emoji blacklist`<br>`!!e blacklist`|Views blacklisted emoji servers and server emoji managers.|
|`!!emoji blacklist <guild...>`<br>`!!e blacklist <guild...>`|Adds or removes a specific server from having its emoji used with `e big`.<br>`guild`: The server you wish to add or remove.|
|`!!emoji blacklist <user...>`<br>`!!e blacklist <user...>`|Adds or removes a specific user from having servers they manage from having emoji used with `e big`.<br>`user`: The user in the server you with to add or remove.|
|`!!emoji blacklist <userId>`<br>`!!e blacklist <userId>`|Adds or removes a specific user ID from having servers they manage from having emoji used with `e big`.<br>`userId`: The ID of the user you wish to add or remove.|
## Highlights
Management of personal text highlights à la IRC.
|Command|Description|
|---|---|
|`!!highlights`<br>`!!highlights list`|If used in a server, lists all your highlights for that server.<br>If used in DMs, lists all highlights across all servers, including global highlights.|
|`!!highlights add <text...>`<br>`!!highlights create <text...>`|If used in a server, adds a new server highlight.<br>If used in DMs, adds a new highlight for all servers you are in.<br>`text`: The text you wish to highlight you.|
|`!!highlights remove <text...>`<br>`!!highlights rem <text...>`<br>`!!highlights rm <text...>`|If used in a server, removes an existing server highlight.<br>If used in DMs, removes all highlights across all servers with that text.<br>`text`: The text you wish to no longer highlight you.|
|`!!highlights remove <highlight>`<br>`!!highlights rem <highlight>`<br>`!!highlights rm <highlight>`|Removes an existing highlight.<br>`highlight`: The ID of the highlight you wish to remove.|
|`!!highlights clear`|If used in a server, removes all your existing server highlights.<br>If used in DMs, removes all your existing highlights across all servers.|
|`!!highlights blacklist`|Views your current highlight blacklist channels and users.|
|`!!highlights blacklist add <user...>`|Adds a user to your highlight blacklist.<br>`user`: The user you wish to exclude from highlighting you.|
|`!!highlights blacklist add <channel...>`|Adds a channel to your highlight blacklist.<br>`channel`: The channel you wish to exclude from highlighting you.|
|`!!highlights blacklist add <targetId>`|Adds a channel or user to your highlight blacklist by ID.<br>`targetId`: The ID of the user or channel you wish to exclude from highlighting you.|
|`!!highlights blacklist remove <user...>`|Removes a user from your highlight blacklist.<br>`user`: The user you wish to remove from your blacklist.|
|`!!highlights blacklist remove <channel...>`|Removes a channel from your highlight blacklist.<br>`channel`: The channel you wish to remove from your blacklist..|
|`!!highlights blacklist remove <targetId>`|Removes a channel or user from your highlight blacklist by ID.<br>`targetId`: The ID of the user or channel you wish to remove from from your blacklist.|
## Info
Provides information about the bot and its commands.
|Command|Description|
|---|---|
|`!!modules`|Lists all currently available command modules.|
|`!!commands <module...>`<br>`!!module <module...>`|Lists information for a module, as well as its commands.<br>`module`: The full name of the module you wish to view commands for.|
|`!!help <commandName...>`|Displays help information for a specific command.<br>`commandName`: The name of the command you wish to view help for.|
|`!!help`|Sends a general bot help message in your DMs.|
|`!!stats`|Displays various bot statistics and information.|
|`!!ping`|Attempts to get the bot's current Discord WebSocket latency.|
|`!!cooldown <commandName...>`|Views a command's custom cooldown, if it exists.<br>`commandName`: The name of the command whose cooldown you wish to view.|
|`!!cooldown <commandName> <cooldown>`|Updates a command's custom cooldown.<br>`commandName`: The name of the command whose cooldown you wish to update.<br>`cooldown`: The new duration of the command's new cooldown.|
|`!!cooldown remove <commandName>`|Restores a command's custom cooldown to the default global cooldown.<br>`commandName`: The name of the command whose cooldown you with to remove.|
## Moderation
Tools to moderate and punish misbehaving users in your server.
|Command|Description|
|---|---|
|`!!ban <target> [reason...]`|Bans a user from the server.<br>`target`: The user you wish to ban.<br>`reason`: The reason for the ban. **(optional)**|
|`!!ban <targetId> [reason...]`|Bans a user from the server by ID.<br>`targetId`: The ID of the user you wish to ban.<br>`reason`: The reason for the ban. **(optional)**|
|`!!tempban <target> <duration> [reason...]`|Temporarily bans a user from the server.<br>`target`: The user you wish to ban.<br>`duration`: The duration of the ban.<br>`reason`: The reason for the ban. **(optional)**|
|`!!tempban <targetId> <duration> [reason...]`|Temporarily bans a user from the server by ID.<br>`targetId`: The ID of the user you wish to ban.<br>`duration`: The duration of the ban.<br>`reason`: The reason for the ban. **(optional)**|
|`!!massban [arguments...]`|Provides the ability to ban multiple users at once.<br>`arguments`: TODO: Display all arguments, or post a link. **(optional)**|
|`!!kick <target> [reason...]`|Kicks a user from the server.<br>`target`: The user you wish to kick.<br>`reason`: The reason for the kick. **(optional)**|
|`!!mute <target> <duration> [reason...]`|Temporarily mutes a user in the server.<br>`target`: The user you wish to mute.<br>`duration`: The duration of the mute.<br>`reason`: The reason for the mute. **(optional)**|
|`!!mute <target> [reason...]`|Permanently mutes a user in the server.<br>`target`: The user you wish to mute.<br>`reason`: The reason for the mute. **(optional)**|
|`!!warn <target> [reason...]`|Gives a user a warning. Will automatically apply additional punishments if defined.<br>`target`: The user you wish to warn.<br>`reason`: The reason for the warning. Will be added to additional punishments. **(optional)**|
|`!!block <target> [reason...]`<br>`!!channelmute <target> [reason...]`|Blocks a user from the current channel.<br>`target`: The user you wish to block.<br>`reason`: The reason for the block. **(optional)**|
|`!!block <target> <channel> [reason...]`<br>`!!channelmute <target> <channel> [reason...]`|Blocks a user from a channel.<br>`target`: The user you wish to block.<br>`channel`: The channel you wish to block the user from.<br>`reason`: The reason for the block. **(optional)**|
|`!!block <target> <duration> [reason...]`<br>`!!channelmute <target> <duration> [reason...]`|Temporarily blocks a user from the current channel.<br>`target`: The user you wish to block.<br>`duration`: The duration of the block.<br>`reason`: The reason for the block. **(optional)**|
|`!!block <target> <channel> <duration> [reason...]`<br>`!!channelmute <target> <channel> <duration> [reason...]`|Temporarily blocks a user from a channel.<br>`target`: The user you wish to block.<br>`channel`: The channel you wish to block the user from.<br>`duration`: The duration of the block.<br>`reason`: The reason for the block. **(optional)**|
## Modmail
Management of user <-> server modmail communications.
|Command|Description|
|---|---|
|`!!modmail <guild> <message...>`<br>`!!modmail anon <guild> <message...>`<br>`!!modmail anonymous <guild> <message...>`<br>`!!mm <guild> <message...>`<br>`!!mm anon <guild> <message...>`<br>`!!mm anonymous <guild> <message...>`|Opens a new modmail thread.<br>**Can only be used in DMs.**<br>`guild`: The server you wish to open a modmail thread with.<br>`message`: The message you wish to send.|
|`!!modmail reply <modmail> <message...>`<br>`!!mm reply <modmail> <message...>`|Replies to an existing modmail thread.<br>`modmail`: The ID of the modmail thread you're replying to.<br>`message`: The message you wish to send.|
|`!!modmail close <modmail>`<br>`!!mm close <modmail>`|Closes an existing modmail thread.<br>`modmail`: The ID of the modmail thread you wish to close.|
|`!!modmail toggleblacklist <target...>`<br>`!!modmail blacklist <target...>`<br>`!!mm toggleblacklist <target...>`<br>`!!mm blacklist <target...>`|Toggles blacklisting of a specific user from making new modmail threads.<br>`target`: The user you wish to toggle blacklisting on.|
|`!!modmail toggleblacklist <modmail>`<br>`!!modmail blacklist <modmail>`<br>`!!mm toggleblacklist <modmail>`<br>`!!mm blacklist <modmail>`|Toggles blacklisting of the author of a modmail thread from making new ones.<br>`modmail`: The ID of the modmail thread whose author you are toggling blacklisting on.|
|`!!modmail toggleblacklist <userId>`<br>`!!modmail blacklist <userId>`<br>`!!mm toggleblacklist <userId>`<br>`!!mm blacklist <userId>`|Toggles blacklisting of a specific user from making new modmail threads by ID.<br>`userId`: The ID of the user you wish to toggle blacklisting on.|
|`!!modmail show <modmail> [page]`<br>`!!modmail thread <modmail> [page]`<br>`!!mm show <modmail> [page]`<br>`!!mm thread <modmail> [page]`|Displays all messages from a modmail thread.<br>`modmail`: The ID of the modmail thread you wish to view.<br>`page`: The page you wish to view. Defaults to page 1. **(optional)**|
|`!!modmail channel`<br>`!!mm channel`|Views the server's currently set modmail channel.|
|`!!modmail channel <channel>`<br>`!!mm channel <channel>`|Updates the server's modmail channel.<br>`channel`: The channel you wish to use as the new modmail channel.|
## Permissions
Management of custom bot command and module permissions.
|Command|Description|
|---|---|
|`!!permissions [page]`<br>`!!permissions list [page]`|Lists all custom bot command permissions.<br>Permissions are displayed (and checked) in the reverse order they were created, newest first.<br>`page`: The page you wish to view. Defaults to page 1. **(optional)**|
|`!!permissions remove <permission>`<br>`!!permissions rem <permission>`<br>`!!permissions rm <permission>`|Removes a specific custom bot command permission.<br>`permission`: The ID of the permission you wish to remove.|
|`!!permissions clear`|Clears ALL custom bot command permissions.|
|`!!permissions enable command <name>`<br>`!!permissions enable module <name>`<br>`!!permissions disable command <name>`<br>`!!permissions disable module <name>`|Enables or disables a command or module for the entire server.<br>`name`: The name of the command or module.|
|`!!permissions enable command <name> <user...>`<br>`!!permissions enable module <name> <user...>`<br>`!!permissions disable command <name> <user...>`<br>`!!permissions disable module <name> <user...>`|Enables or disables a command or module for a specific user.<br>`name`: The name of the command or module.<br>`user`: The user you are modifying permissions for.|
|`!!permissions enable command <name> <role...>`<br>`!!permissions enable module <name> <role...>`<br>`!!permissions disable command <name> <role...>`<br>`!!permissions disable module <name> <role...>`|Enables or disables a command or module for a specific role.<br>`name`: The name of the command or module.<br>`role`: The role you are modifying permissions for.|
|`!!permissions enable command <name> <channel...>`<br>`!!permissions enable module <name> <channel...>`<br>`!!permissions disable command <name> <channel...>`<br>`!!permissions disable module <name> <channel...>`|Enables or disables a command or module for a specific channel.<br>`name`: The name of the command or module.<br>`channel`: The channel you are modifying permissions for.|
|`!!permissions enable all`<br>`!!permissions disable all`|Enables or disables ALL commands for the entire server.|
|`!!permissions enable all <user...>`<br>`!!permissions disable all <user...>`|Enables or disables ALL commands for a specific user.<br>`user`: The user you are modifying permissions for.|
|`!!permissions enable all <role...>`<br>`!!permissions disable all <role...>`|Enables or disables ALL commands for a specific role.<br>`role`: The role you are modifying permissions for.|
|`!!permissions enable all <channel...>`<br>`!!permissions disable all <channel...>`|Enables or disables ALL commands for a specific channel.<br>`channel`: The channel you are modifying permissions for.|
## Prune
Utilities to remove messages from a channel.
|Command|Description|
|---|---|
|`!!prune`<br>`!!purge`|Prunes the bot's last 10 messages in this channel.|
|`!!prune <limit>`<br>`!!purge <limit>`|Prunes messages from this channel.<br>`limit`: The number of messages to prune.|
|`!!prune <limit> <direction> <messageId>`<br>`!!purge <limit> <direction> <messageId>`|Prunes messages from this channel after or before a specific message.<br>`limit`: The number of messages to prune.<br>`direction`: The direction (after or before) to prune.<br>`messageId`: The message ID to start from.|
|`!!prune <limit> <user...>`<br>`!!purge <limit> <user...>`|Prunes messages from this channel that were posted by a specific user.<br>`limit`: The number of messages to prune.<br>`user`: The user whose messages you wish to prune.|
|`!!prune <limit> <userId>`<br>`!!purge <limit> <userId>`|Prunes messages from this channel that were posted by a specific user ID.<br>`limit`: The number of messages to prune.<br>`userId`: The ID of the user whose messages you wish to prune.|
|`!!prune text <limit> <text...>`<br>`!!purge text <limit> <text...>`|Prunes messages from this channel that contain specific text.<br>`limit`: The number of messages to prune.<br>`text`: The text to match for pruning.|
## Punishments
Managment of bot punishment cases and punishment-related configuration.
|Command|Description|
|---|---|
|`!!appeal <punishment> <reason...>`|Appeals an existing, appealable punishment.<br>`punishment`: The ID of the punishment you are appealing.<br>`reason`: The reason for your appeal.|
|`!!punishments [page]`<br>`!!cases [page]`|Views all punishment cases on this server, sorted by newest first.<br>`page`: The page you wish to view. Defaults to page 1. **(optional)**|
|`!!punishments <user> [page]`<br>`!!cases <user> [page]`|Views all punishment cases on this server for a specific user.<br>`user`: The user you wish to view punishment cases for.<br>`page`: The page you wish to view. Defaults to page 1. **(optional)**|
|`!!punishments <userId> [page]`<br>`!!cases <userId> [page]`|Views all punishment cases on this server for a specific user by ID.<br>`userId`: The ID of the user you wish to view punishment cases for.<br>`page`: The page you wish to view. Defaults to page 1. **(optional)**|
|`!!punishment <punishment>`<br>`!!case <punishment>`|Views detailed information about a single punishment case.<br>`punishment`: The ID of the punishment you wish to view.|
|`!!revoke <punishment> [reason...]`|Revokes a punishment case (which has not already been revoked).<br>`punishment`: The ID of the revocable punishment.<br>`reason`: The reason this punishment is being revoked. **(optional)**|
|`!!reasons <firstPunishment> <secondPunishment> <reason...>`|Adds or updates a reason for one or more punishment cases.<br>`firstPunishment`: The ID of the first punishment you wish to give a reason.<br>`secondPunishment`: The ID of the last punishment you wish to give a reason. All punishments between these two will be modified.<br>`reason`: The new reason for these punishments.|
|`!!reason <punishment> <reason...>`|Adds or updates a reason for an existing punishment case.<br>`punishment`: The ID of the punishment you wish to update the reason for.<br>`reason`: The new reason for this punishment.|
|`!!warningpunishment <count>`<br>`!!warnp <count>`|Views automatic punishments given out for warnings.<br>`count`: The warning count you wish to view punishments for.|
|`!!warningpunishment <count> <type> [duration]`<br>`!!warnp <count> <type> [duration]`|Sets an automatic punishment for a certain number of warnings.<br>`count`: The warning count you wish to set a punishment for.<br>`type`: The punishment type (ban, kick, mute) you wish to be given.<br>`duration`: The duration of the ban or mute that is given. **(optional)**|
|`!!warningpunishments`<br>`!!warnps`|Views all currently set automatic punishments for warnings.|
## ReactionRoles
Management of custom roles given out as a result of reactions to a message.
|Command|Description|
|---|---|
|`!!reactionrole list`<br>`!!rr list`|Views all current reaction roles for this server.|
|`!!reactionrole add <messageId> <emoji> <role...>`<br>`!!reactionrole create <messageId> <emoji> <role...>`<br>`!!rr add <messageId> <emoji> <role...>`<br>`!!rr create <messageId> <emoji> <role...>`|Creates a new reaction role.<br>`messageId`: The ID of a message in the current channel you wish to use.<br>`emoji`: The emoji which is reacted with to give or remove the role.<br>`role`: The role to give or remove.|
|`!!reactionrole add <channel> <messageId> <emoji> <role...>`<br>`!!reactionrole create <channel> <messageId> <emoji> <role...>`<br>`!!rr add <channel> <messageId> <emoji> <role...>`<br>`!!rr create <channel> <messageId> <emoji> <role...>`|Creates a new reaction role.<br>`channel`: The channel the message you wish to use is in.<br>`messageId`: The ID of a message in the channel.<br>`emoji`: The emoji which is reacted with to give or remove the role.<br>`role`: The role to give or remove.|
|`!!reactionrole add <message> <emoji> <role...>`<br>`!!reactionrole create <message> <emoji> <role...>`<br>`!!rr add <message> <emoji> <role...>`<br>`!!rr create <message> <emoji> <role...>`|Creates a new reaction role.<br>`message`: The link to the message you wish to use.<br>`emoji`: The emoji which is reacted with to give or remove the role.<br>`role`: The role to give or remove.|
|`!!reactionrole remove <reactionRole>`<br>`!!reactionrole rem <reactionRole>`<br>`!!reactionrole rm <reactionRole>`<br>`!!rr remove <reactionRole>`<br>`!!rr rem <reactionRole>`<br>`!!rr rm <reactionRole>`|Removes an existing reaction role.<br>`reactionRole`: The ID of the reaction role you wish to remove.|
## Reminders
Creation and management of personal bot reminders.
|Command|Description|
|---|---|
|`!!reminder <duration> [text...]`<br>`!!reminder create <duration> [text...]`<br>`!!remind <duration> [text...]`<br>`!!remind create <duration> [text...]`<br>`!!remindme <duration> [text...]`<br>`!!remindme create <duration> [text...]`|Creates a new reminder.<br>`duration`: The duration of the reminder.<br>`text`: The text you wish to be reminded about. **(optional)**|
|`!!reminder list`<br>`!!remind list`<br>`!!remindme list`|If used in a server, lists all of your reminders created in that server.<br>If used in DMs, lists all of your reminders created across all servers.|
|`!!reminder remove <reminder>`<br>`!!reminder rem <reminder>`<br>`!!reminder rm <reminder>`<br>`!!remind remove <reminder>`<br>`!!remind rem <reminder>`<br>`!!remind rm <reminder>`<br>`!!remindme remove <reminder>`<br>`!!remindme rem <reminder>`<br>`!!remindme rm <reminder>`|Removes an existing reminder.<br>`reminder`: The ID of the reminder you wish to remove.|
## Roles
Management and creation of custom server roles.
|Command|Description|
|---|---|
|`!!role <role...>`<br>`!!role info <role...>`|Views basic information about an existing role.<br>`role`: The role you wish to view information for.|
|`!!role create <name> [color...]`|Creates a new role.<br>`name`: The name of the new role.<br>`color`: The color of the new role. **(optional)**|
|`!!role delete <role...>`|Deletes an existing role.<br>`role`: The role you wish to delete.|
|`!!role color <role...>`|Views an existing role's color.<br>`role`: The role whose color you wish to view.|
|`!!role color <role> <color...>`|Updates an existing role's color.<br>`role`: The role whose color you wish to modify.<br>`color`: The new color for the role. Can be `none` or `default` to restore the default color.|
|`!!role give <user> <role...>`<br>`!!role grant <user> <role...>`|Gives an existing role to a user.<br>`user`: The user you wish to give a role.<br>`role`: The role you wish to give to the user.|
|`!!role remove <target> <role...>`<br>`!!role revoke <target> <role...>`|Removes an existing role from a user.<br>`target`: The user you wish to remove a role from.<br>`role`: The role you wish to remove from the user.|
|`!!role move <target> <direction> <move...>`|Moves an existing role above or below another one.<br>`target`: The role you wish to move.<br>`direction`: The direction (above, below) you wish to move the role.<br>`move`: The role you wish to move the first role above or below.|
|`!!role rename <target> <newName...>`|Renames an existing role.<br>`target`: The role you wish to rename.<br>`newName`: The new name for the role.|
|`!!role mention <role...>`|Mentions an existing role in the current channel.<br>If the role is not already able to be mentioned, temporarily makes it able to be mentioned.<br>`role`: The role you wish to mention.|
## SelfRoles
Management and creation of self-assignable roles via commands.
|Command|Description|
|---|---|
|`!!selfrole list`<br>`!!sr list`|Lists all currently available self-assignable roles on this server.|
|`!!selfrole add <role...>`<br>`!!sr add <role...>`|Adds an existing self-assignable role to yourself.<br>`role`: The role you wish to add.|
|`!!selfrole remove <role...>`<br>`!!selfrole rem <role...>`<br>`!!selfrole rm <role...>`<br>`!!sr remove <role...>`<br>`!!sr rem <role...>`<br>`!!sr rm <role...>`|Removes an existing self-assignable role from yourself.<br>`role`: The role you wish to remove.|
|`!!selfrole create <role...>`<br>`!!sr create <role...>`|Creates a new self-assignable role.<br>`role`: The role you wish to mark as self-assignable.|
|`!!selfrole delete <role...>`<br>`!!sr delete <role...>`|Deletes an existing self-assignable role.<br>`role`: The role you wish to remove the self-assingable mark for.|
|`!!selfrole group add <group> <role...>`<br>`!!sr group add <group> <role...>`|Adds an existing self-assignable role to an exclusive group which only one role can be picked from.<br>`group`: The ID of the group you wish to assign the role to.<br>`role`: The role you wish to assign to a group.|
|`!!selfrole group remove <group> <role...>`<br>`!!sr group remove <group> <role...>`|Removes an existing self-assignable role from an exclusive group.<br>`group`: The ID of the group you wish to remove the role from.<br>`role`: The role you wish to remove from a group.|
## Server
Management of server features and settings.
|Command|Description|
|---|---|
|`!!server`<br>`!!server info`<br>`!!guild`<br>`!!guild info`|Views basic information about the current server.|
|`!!server banprune`<br>`!!guild banprune`|Views the current number of days of messages that are pruned when users are banned via the bot.|
|`!!server banprune <days>`<br>`!!guild banprune <days>`|Updates the number of days of messages that are pruned when users are banned via the bot.<br>`days`: The number of days of messages to prune. Can be 0 to not prune any messages.|
|`!!server xprate`<br>`!!guild xprate`|Views the server's custom XP gain rate.|
|`!!server xprate <rate> <interval...>`<br>`!!guild xprate <rate> <interval...>`|Sets the server's custom XP gain rate.<br>`rate`: The amount of XP you should gain every interval you send a message. The default is 50.<br>`interval`: The minimum interval between XP gains. The default is 5 minutes.|
|`!!server levelemoji`<br>`!!guild levelemoji`|Views the server's custom level-up emoji.|
|`!!server levelemoji <emoji>`<br>`!!guild levelemoji <emoji>`|Updates the server's custom level-up emoji.<br>`emoji`: The emoji you wish to use. The default is 🎉.|
|`!!server upvote`<br>`!!guild upvote`|Views the server's custom upvote emoji.|
|`!!server upvote <emoji>`<br>`!!guild upvote <emoji>`|Updates the server's custom upvote emoji.<br>`emoji`: The emoji you wish to use. The default is ⬆️.|
|`!!server downvote`<br>`!!guild downvote`|Views the server's custom downvote emoji.|
|`!!server downvote <emoji>`<br>`!!guild downvote <emoji>`|Updates the server's custom downvote emoji.<br>`emoji`: The emoji you wish to use. The default is ⬇️.|
|`!!server muterole`<br>`!!guild muterole`|Views the server's mute role. Given to users who are muted by the bot.|
|`!!server muterole <role...>`<br>`!!guild muterole <role...>`|Updates the server's mute role. Given to users who are muted by the bot.<br>`role`: The role you wish to use.|
|`!!server joinrole`<br>`!!guild joinrole`|Views the server's join role. Given to users who join the server.|
|`!!server joinrole <role...>`<br>`!!guild joinrole <role...>`|Updates the server's join role. Given to users who join the server.<br>`role`: The role you wish to use.|
|`!!server cooldownimmunityrole`<br>`!!guild cooldownimmunityrole`|Views the server's cooldown immunity role. Users with this role are immune to all custom server command cooldowns.|
|`!!server cooldownimmunityrole <role...>`<br>`!!guild cooldownimmunityrole <role...>`|Updates the server's cooldown immunity role. Users with this role are immune to all custom server command cooldowns.<br>`role`: The role you wish to use. **Note: This does not make the role immune to globally enforced cooldowns.**|
|`!!server messagefilter blacklist`<br>`!!server mf blacklist`<br>`!!guild messagefilter blacklist`<br>`!!guild mf blacklist`|Views the current message filter channel blacklist.|
|`!!server messagefilter blacklist <channel>`<br>`!!server mf blacklist <channel>`<br>`!!guild messagefilter blacklist <channel>`<br>`!!guild mf blacklist <channel>`|Toggles blacklisting for a channel from the message filters.<br>Channels which are blacklisted will not have text on the message filters deleted.<br>`channel`: The channel you wish to add or remove from the blacklist.|
|`!!server messagefilter [page]`<br>`!!server mf [page]`<br>`!!guild messagefilter [page]`<br>`!!guild mf [page]`|Views all current automatic message filters.<br>`page`: The page you wish to start at. Defaults to page 1. **(optional)**|
|`!!server messagefilter add <filterText...>`<br>`!!server mf add <filterText...>`<br>`!!guild messagefilter add <filterText...>`<br>`!!guild mf add <filterText...>`|Adds a new message filter.<br>Any messages containing this text will be automatically deleted if the author lacks Manage Messages permissions.<br>`filterText`: The text you wish to filter.|
|`!!server messagefilter remove <filter>`<br>`!!server messagefilter rem <filter>`<br>`!!server messagefilter rm <filter>`<br>`!!server mf remove <filter>`<br>`!!server mf rem <filter>`<br>`!!server mf rm <filter>`<br>`!!guild messagefilter remove <filter>`<br>`!!guild messagefilter rem <filter>`<br>`!!guild messagefilter rm <filter>`<br>`!!guild mf remove <filter>`<br>`!!guild mf rem <filter>`<br>`!!guild mf rm <filter>`|Removes an existing message filter.<br>`filter`: The ID of the filter you wish to remove.|
|`!!server messagefilter clear`<br>`!!server mf clear`<br>`!!guild messagefilter clear`<br>`!!guild mf clear`|Clears all message filters on this server.|
|`!!server settings`<br>`!!guild settings`|Lists all available server settings for this server, as well as their current values.|
|`!!server settings enable <setting>`<br>`!!server settings disable <setting>`<br>`!!guild settings enable <setting>`<br>`!!guild settings disable <setting>`|Enables or disables a specific setting for this server.<br>`setting`: The setting you wish to enable or disable.|
|`!!server prefixes`<br>`!!server prefixes list`<br>`!!server prefix`<br>`!!server prefix list`<br>`!!guild prefixes`<br>`!!guild prefixes list`<br>`!!guild prefix`<br>`!!guild prefix list`|Lists all custom bot prefixes for this server.|
|`!!server prefixes add <prefix>`<br>`!!server prefix add <prefix>`<br>`!!guild prefixes add <prefix>`<br>`!!guild prefix add <prefix>`|Adds a new custom bot prefix.<br>`prefix`: The prefix you wish to add.|
|`!!server prefixes remove <prefix>`<br>`!!server prefix remove <prefix>`<br>`!!guild prefixes remove <prefix>`<br>`!!guild prefix remove <prefix>`|Removes an existing custom bot prefix.<br>`prefix`: The prefix you wish to remove.|
|`!!server prefixes clear`<br>`!!server prefix clear`<br>`!!guild prefixes clear`<br>`!!guild prefix clear`|Removes ALL existing custom bot prefixes, if any exist.|
|`!!server levelwhitelist enable <notification>`<br>`!!server levelwhitelist disable <notification>`<br>`!!guild levelwhitelist enable <notification>`<br>`!!guild levelwhitelist disable <notification>`|Enables or disables a specific type of level up notification for this server.<br>`notification`: The level-up notification you wish to enable or disable. Can be `Channel` or `Reaction`.|
|`!!server levelwhitelist`<br>`!!guild levelwhitelist`|Displays the current level-up notification whitelist for this server.|
|`!!server levelrewards [page]`<br>`!!server levelrewards list [page]`<br>`!!guild levelrewards [page]`<br>`!!guild levelrewards list [page]`|Lists all currently defined level-up rewards.<br>`page`: The page you wish to start at. Defaults to page 1. **(optional)**|
|`!!server levelrewards remove <level>`<br>`!!guild levelrewards remove <level>`|Removes all existing level-up rewards for a Tier 1 level.<br>`level`: The level you wish to remove all rewards for.|
|`!!server levelrewards remove <tier> <level>`<br>`!!guild levelrewards remove <tier> <level>`|Removes all existing level-up rewards for a tier and level.<br>`tier`: The tier you wish to remove all rewards for.<br>`level`: The level you wish to remove all rewards for.|
|`!!server levelrewards clear`<br>`!!guild levelrewards clear`|Removes all existing level-up rewards for all tiers and levels.|
|`!!server levelrewards add role <level>`<br>`!!guild levelrewards add role <level>`|Adds or modifies a custom role level-up reward for Tier 1.<br>`level`: The level you wish to set a reward for.|
|`!!server levelrewards add role <tier> <level>`<br>`!!guild levelrewards add role <tier> <level>`|Adds or modifies a custom role level-up reward.<br>`tier`: The tier you wish to set a reward for.<br>`level`: The level you wish to set a reward for.|
|`!!server greeting`<br>`!!guild greeting`|Views the server's current greeting message, if it is set.|
|`!!server greeting <text...>`<br>`!!guild greeting <text...>`|Updates the server's greeting message.<br>`text`: The greeting message you wish to use. Can be a JSON embed, or "disable" to disable it.|
|`!!server greeting channel`<br>`!!guild greeting channel`|Views the server's greeting channel.|
|`!!server greeting channel <newChannel>`<br>`!!guild greeting channel <newChannel>`|Updates the server's greeting channel. Disables greeting DMs.<br>`newChannel`: The channel you wish to have greetings posted in.|
|`!!server greeting duration`<br>`!!guild greeting duration`|Views the server's greeting auto-delete duration, if set.|
|`!!server greeting duration <duration>`<br>`!!guild greeting duration <duration>`|Updates the server's greeting auto-delete duration. Only applies to channel greetings.<br>`duration`: The duration of time after which greetings are deleted, or `none` to disable deletion.|
|`!!server greeting dm`<br>`!!guild greeting dm`|Toggles greeting DMs on or off. Disables the greeting channel if enabled.|
|`!!server goodbye`<br>`!!guild goodbye`|Views the server's current goodbye message, if it is set.|
|`!!server goodbye <text...>`<br>`!!guild goodbye <text...>`|Updates the server's goodbye message.<br>`text`: The goodbye message you wish to use. Can be a JSON embed, or "disable" to disable it.|
|`!!server goodbye channel`<br>`!!guild goodbye channel`|Views the server's goodbye channel.|
|`!!server goodbye channel <newChannel>`<br>`!!guild goodbye channel <newChannel>`|Updates the server's goodbye channel.<br>`newChannel`: The channel you wish to have goodbyes posted in.|
|`!!server goodbye duration`<br>`!!guild goodbye duration`|Views the server's goodbye auto-delete duration, if set.|
|`!!server goodbye duration <duration>`<br>`!!guild goodbye duration <duration>`|Updates the server's goodbye auto-delete duration.<br>`duration`: The duration of time after which goodbyes are deleted, or `none` to disable deletion.|
## Starboard
Management and stats for the server's custom starboard, where messages are reacted to and put on a board for all to see.
|Command|Description|
|---|---|
|`!!starboard [messageId]`<br>`!!starboard show [messageId]`<br>`!!star [messageId]`<br>`!!star show [messageId]`|Views an existing star.<br>`messageId`: The ID of the star message. If no ID is provided, a random star will be shown. **(optional)**|
|`!!starboard stats`<br>`!!star stats`|Displays various starboard stats for this server.|
|`!!starboard emoji <emoji>`<br>`!!star emoji <emoji>`|Updates the server's custom starboard emoji.<br>`emoji`: The emoji you wish to use. The default emoji is ⭐.|
|`!!starboard emoji`<br>`!!star emoji`|Views the server's current starboard emoji.|
|`!!starboard channel <channel>`<br>`!!star channel <channel>`|Updates the channel where new stars will be posted.<br>`channel`: The new starboard channel. Can be "disable" to disable the channel.|
|`!!starboard channel`<br>`!!star channel`|Views the current channel where stars are posted.|
|`!!starboard minimum <count>`<br>`!!star minimum <count>`|Updates the minimum required stars for a message to reach the starboard.<br>`count`: The new minimum amount of stars. The default is 3.|
|`!!starboard minimum`<br>`!!star minimum`|Views the the current minimum required stars for a message to reach the starboard.|
|`!!starboard blacklist`<br>`!!star blacklist`|Views the current starboard blacklist.|
|`!!starboard blacklist add <user...>`<br>`!!star blacklist add <user...>`|Adds a user to the starboard blacklist.<br>`user`: The user you wish to add.|
|`!!starboard blacklist add <channel>`<br>`!!star blacklist add <channel>`|Adds a channel to the starboard blacklist.<br>`channel`: The channel you wish to add.|
|`!!starboard blacklist remove <member...>`<br>`!!star blacklist remove <member...>`|Removes a user from the starboard blacklist.<br>`member`: The user you wish to remove.|
|`!!starboard blacklist remove <channel>`<br>`!!star blacklist remove <channel>`|Removes a channel from the starboard blacklist.<br>`channel`: The channel you wish to remove.|
## Suggestions
Management and creation of server suggestions.
|Command|Description|
|---|---|
|`!!suggestions list [page]`<br>`!!suggestion list [page]`|Lists all suggestions created on this server, sorted by newest first.<br>`page`: The page you wish to view. Defaults to page 1. **(optional)**|
|`!!suggestions <suggestion>`<br>`!!suggestion <suggestion>`|Views a suggestion by ID, as well as its status.<br>`suggestion`: The ID of the suggestion you wish to view.|
|`!!suggestions create <text...>`<br>`!!suggestions add <text...>`<br>`!!suggestion create <text...>`<br>`!!suggestion add <text...>`|Creates a new server suggestion. Supports a single image upload.<br>`text`: The text detailing your suggestion.|
|`!!suggestions edit <suggestion> <text...>`<br>`!!suggestion edit <suggestion> <text...>`|Edits your existing suggestion. Does not support image uploads.<br>`suggestion`: The ID of the suggestion you wish to modify.<br>`text`: The edited text for your suggestion.|
|`!!suggestions remove <suggestion>`<br>`!!suggestions rem <suggestion>`<br>`!!suggestions rm <suggestion>`<br>`!!suggestion remove <suggestion>`<br>`!!suggestion rem <suggestion>`<br>`!!suggestion rm <suggestion>`|Removes an existing suggestion.<br>`suggestion`: The ID of the suggestion you wish to remove.|
|`!!suggestions approve <suggestion> [reason...]`<br>`!!suggestions deny <suggestion> [reason...]`<br>`!!suggestion approve <suggestion> [reason...]`<br>`!!suggestion deny <suggestion> [reason...]`|Approves or denies an existing suggestion, posting it to the suggestion archive.<br>`suggestion`: The ID of the suggestion you wish to approve or deny.<br>`reason`: The reason for this suggestion's approval or denial. **(optional)**|
|`!!suggestions channel <newChannel>`<br>`!!suggestion channel <newChannel>`|Updates the channel where server suggestions are posted.<br>`newChannel`: The channel you wish to use as the suggestion channel. Can be "disable" to disable the channel.|
|`!!suggestions channel`<br>`!!suggestion channel`|Views the server's current suggestion channel.|
|`!!suggestions archive <newChannel>`<br>`!!suggestion archive <newChannel>`|Updates the channel where server suggestions are archived to.<br>`newChannel`: The channel you wish to use as the suggestion archive. Can be "disable" to disable the channel.|
|`!!suggestions archive`<br>`!!suggestion archive`|Views the server's current suggestion archive channel.|
## Tags
Management and creation of bot tags with custom responses.
|Command|Description|
|---|---|
|`!!tag list`|Lists your personal tags in this server.|
|`!!tag <tag...>`|Displays an existing tag.<br>`tag`: The name of the tag you wish to display.|
|`!!tag create <name> [response...]`|Creates a new tag. Supports a single image upload.<br>`name`: The name of the new tag.<br>`response`: The response to the tag. Can only be empty if an image is being uploaded. Can be a JSON embed. **(optional)**|
|`!!tag info <tag...>`|Views information about an existing tag.<br>`tag`: The name of the tag you wish to view information for.|
|`!!tag remove <tag...>`<br>`!!tag rem <tag...>`<br>`!!tag rm <tag...>`|Removes an existing tag.<br>`tag`: The name of the tag you wish to remove.|
|`!!tag search <name...>`|Searches for existing tags with a similar name.<br>`name`: The name of the tag you are searching for.|
## Users
Management and information for users in your server.
|Command|Description|
|---|---|
|`!!user [user...]`<br>`!!user info [user...]`<br>`!!u [user...]`<br>`!!u info [user...]`|Displays information for a user in your server.<br>`user`: The user you wish to view information for. Defaults to you if no user is provided. **(optional)**|
|`!!user <userId>`<br>`!!user info <userId>`<br>`!!u <userId>`<br>`!!u info <userId>`|Displays basic information for any user by ID.<br>`userId`: The ID of the user you wish to view information for.|
|`!!user id [user...]`<br>`!!u id [user...]`|Quickly displays a user's ID.<br>`user`: The user whose ID you wish to view. Defaults to you if no user is provided. **(optional)**|
|`!!user avatar [user...]`<br>`!!user av [user...]`<br>`!!u avatar [user...]`<br>`!!u av [user...]`|Displays a user's avatar.<br>`user`: The user whose avatar you wish to view. Defaults to you if no user is provided. **(optional)**|
|`!!user xp [user...]`<br>`!!u xp [user...]`|Displays XP stats for a user.<br>`user`: The user to view XP stats for. Defaults to you if no user is provided. **(optional)**|
|`!!user search <input...>`<br>`!!u search <input...>`|Searches for users with a similar name or nickname.<br>`input`: The text to search for.|
|`!!user searchregex <regex...>`<br>`!!u searchregex <regex...>`|Searches for users matching a specific regular expression.<br>`regex`: The regular expression to search with. Google "regex" if you have no idea what it is.|
|`!!user nickname [target...]`<br>`!!user nick [target...]`<br>`!!u nickname [target...]`<br>`!!u nick [target...]`|Views a user's nickname.<br>`target`: The user whose nickname you wish to view. Defaults to you if no user is provided. **(optional)**|
|`!!user nickname set <user> <newNickname...>`<br>`!!user nick set <user> <newNickname...>`<br>`!!u nickname set <user> <newNickname...>`<br>`!!u nick set <user> <newNickname...>`|Updates a user's nickname.<br>`user`: The user whose nickname you wish to update.<br>`newNickname`: The user's new nickname.|
|`!!user nickname set <newNickname...>`<br>`!!user nick set <newNickname...>`<br>`!!u nickname set <newNickname...>`<br>`!!u nick set <newNickname...>`|Updates your own nickname.<br>`newNickname`: Your new nickname.|
|`!!user nickname reset <user>`<br>`!!user nickname remove <user>`<br>`!!user nick reset <user>`<br>`!!user nick remove <user>`<br>`!!u nickname reset <user>`<br>`!!u nickname remove <user>`<br>`!!u nick reset <user>`<br>`!!u nick remove <user>`|Removes a user's nickname.<br>`user`: The user whose nickname you wish to remove.|
|`!!user nickname reset`<br>`!!user nickname remove`<br>`!!user nick reset`<br>`!!user nick remove`<br>`!!u nickname reset`<br>`!!u nickname remove`<br>`!!u nick reset`<br>`!!u nick remove`|Removes your own nickname.|
## Utility
Various utlities.
|Command|Description|
|---|---|
|`!!send [text...]`<br>`!!say [text...]`|Sends a message to the current channel as the bot. Supports a single image upload.<br>`text`: The text to say. Can only be empty if an image is being uploaded. Can be a JSON embed. **(optional)**|
|`!!send <channel> [text...]`<br>`!!say <channel> [text...]`|Sends a message to a channel as the bot. Supports a single image upload.<br>`channel`: The channel to send the message to.<br>`text`: The text to say. Can only be empty if an image is being uploaded. Can be a JSON embed. **(optional)**|
|`!!edit <channel> <messageId> <text...>`|Edits an existing bot message. Does not support image uploads.<br>`channel`: The channel the message you wish to edit is in.<br>`messageId`: The ID of the message you wish to edit.<br>`text`: The new text to use for the message. Can be a JSON embed.|
|`!!edit <message> <text...>`|Edits an existing bot message. Does not support image uploads.<br>`message`: The link to the message you wish to edit.<br>`text`: The new text to use for the message. Can be a JSON embed.|
|`!!deconstruct <channel> <messageId>`|Deconstructs any target message into a JSON embed.<br>`channel`: The channel the message you wish to deconstruct is in.<br>`messageId`: The ID of the message you wish to deconstruct.|
|`!!deconstruct <message>`|Deconstructs any target message into a JSON embed.<br>`message`: The link to the message you wish to deconstruct.|
|`!!quote <channel> <messageId>`|Quotes any target message.<br>`channel`: The channel the message you wish to quote is in.<br>`messageId`: The ID of the message you wish to quote.|
|`!!quote <message>`|Quotes any target message.<br>`message`: The link to the message you wish to quote.|
