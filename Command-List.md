⚠ **This section is under construction. This command list IS complete, but is not very well organized.**
|Command|Description|
|---|---|
|`/admin api-key`|Generates a new key for third-party API access.<br>**Required Permissions:** Administrator|
|`/backpack profile`|Gets a user's basic backpack.tf profile information, if they have any.|
|`/backpack bans`|Get detailed Steam and backpack.tf site ban information about a user.|
|`/backpack convert`|Converts a certain amount of one currency to another.|
|`/backpack price-check`|Checks the price of an item.|
|`/button-role list`|Lists all button roles for this server.<br>**Required Permissions:** Manage Roles|
|`/button-role create`|Creates a new button role, granting a role when the button is pressed on a message.<br>**Required Permissions:** Manage Roles|
|`/button-role modify`|Modifies an existing button role.<br>**Required Permissions:** Manage Roles|
|`/button-role remove`|Removes an existing button role.<br>**Required Permissions:** Manage Roles|
|`/channel info`|Displays information about a channel.<br>**Required Permissions:** Manage Channels|
|`/channel clone`|Clones an existing channel.<br>**Required Permissions:** Manage Channels|
|`/channel modify`|Modifies an existing channel.<br>**Required Permissions:** Manage Channels|
|`/channel move`|Moves a channel above or below another channel.<br>**Required Permissions:** Manage Channels|
|`/channel delete`|Deletes an existing channel permanently.<br>**Required Permissions:** Manage Channels|
|`/channel slowmode`|Modifies a channel's slowmode (how often users can send messages).<br>**Required Permissions:** Manage Channels|
|`/config join-role`|Sets or updates the server's join role, given to users upon joining the server.<br>**Required Permissions:** Manage Guild|
|`/config level-up-emoji`|Sets or updates the server's custom level-up emoji.<br>**Required Permissions:** Manage Guild|
|`/config tag-limits`|Sets or updates the maximum number of tags users can create.<br>**Required Permissions:** Manage Guild|
|`/config punishment-text`|Sets or updates the server's custom punishment text sent to users.<br>**Required Permissions:** Manage Guild|
|`/config xp-rate`|Sets or updates the server's custom XP rate.<br>**Required Permissions:** Manage Guild|
|`/config default-ban-prune-days`|Sets the default number of days' worth of messages pruned by default via the /ban command.<br>**Required Permissions:** Manage Guild|
|`/demerit-points view`|Views a user's current demerit points.<br>**Required Permissions:** Moderate Members|
|`/demerit-points set`|Sets a user's demerit points to a specified value.<br>**Required Permissions:** Moderate Members|
|`/demerit-points add`|Adds (or subtracts) demerit points from a user.<br>**Required Permissions:** Moderate Members|
|`/emoji info`|Displays information for any emoji.<br>**Required Permissions:** Manage Emojis and Stickers|
|`/emoji create`|Creates a new server emoji from an image or GIF.<br>**Required Permissions:** Manage Emojis and Stickers|
|`/emoji clone`|Clones an existing emoji into this server.<br>**Required Permissions:** Manage Emojis and Stickers|
|`/emoji rename`|Renames an existing server emoji.<br>**Required Permissions:** Manage Emojis and Stickers|
|`/emoji delete`|Deletes an existing server emoji.<br>**Required Permissions:** Manage Emojis and Stickers|
|`/help`|Displays help information related to the bot.|
|`/mention-command`|Provide's a command's mention to include it in other messages.|
|`/highlight clear`|Clears all your highlights for this server. If in DMs, clears all global highlights.|
|`/highlight list`|Lists all your highlights for this server. If in DMs, lists all your global highlights.|
|`/highlight create`|Creates a new highlight for a server. If in DMs, adds a new global highlight instead.|
|`/highlight remove`|Deletes one of your highlights.|
|`/level-reward list`|Lists all level rewards in this server.<br>**Required Permissions:** Manage Guild|
|`/level-reward clear`|Clears all level rewards in this server.<br>**Required Permissions:** Manage Guild|
|`/level-reward add`|Adds a new (or replaces an existing) role level reward for this server.<br>**Required Permissions:** Manage Guild|
|`/level-reward remove`|Removes an existing role level reward from this server.<br>**Required Permissions:** Manage Guild|
|`/lua-command set`|Creates or overwrites a custom Lua command for this server.<br>**Required Permissions:** Manage Guild|
|`/lua-command remove`|Removes an existing custom Lua command from this server.<br>**Required Permissions:** Manage Guild|
|`/message send`|Sends a message as the bot.<br>**Required Permissions:** Manage Messages|
|`/message modify`|Modifies a message that was sent by the bot.<br>**Required Permissions:** Manage Messages|
|`/ban`|Banishes a user or member from this server.<br>**Required Permissions:** Ban Members|
|`/timeout`|Times out a member in the server, preventing them from chatting and interacting.<br>**Required Permissions:** Moderate Members|
|`/kick`|Kicks a member from this server.<br>**Required Permissions:** Kick Members|
|`/block`|Blocks a member from a channel, preventing them from chatting or interacting in it.<br>**Required Permissions:** Moderate Members|
|`/timed-role-grant`|Grants a member a role as a punishment. Can be temporary or permanent.<br>**Required Permissions:** Manage Roles|
|`/timed-role-revoke`|Revokes a member's role as a punishment. Can be temporary or permanent.<br>**Required Permissions:** Manage Roles|
|`/warn`|Gives a member a warning. (May stack additional punishments.)<br>**Required Permissions:** Moderate Members|
|`/revoke`|Revokes a specific punishment that has not already been revoked.<br>**Required Permissions:** Ban Members|
|`/appeal`|Appeals one of your un-revoked punishments.|
|`/reason`|Sets or updates the reason for an existing punishment.<br>**Required Permissions:** Moderate Members|
|`/nickname-admin set`|Sets another user's nickname.<br>**Required Permissions:** Manage Nicks|
|`/nickname-admin remove`|Removes another user's nickname.<br>**Required Permissions:** Manage Nicks|
|`/nickname set`|Sets your nickname.<br>**Required Permissions:** Set Nick|
|`/nickname remove`|Removes your current nickname, if any.<br>**Required Permissions:** Set Nick|
|`/prune all`|Prunes all messages in a channel.<br>**Required Permissions:** Manage Messages|
|`/prune user`|Prunes all messages from a user or member in a channel.<br>**Required Permissions:** Manage Messages|
|`/prune bot`|Prunes all messages from bots in a channel.<br>**Required Permissions:** Manage Messages|
|`/prune text`|Prunes all messages containing specific text content in a channel.<br>**Required Permissions:** Manage Messages|
|`/prune stickers`|Prunes all messages containing stickers in a channel.<br>**Required Permissions:** Manage Messages|
|`/prune attachments`|Prunes all messages containing attachments (like images) in a channel.<br>**Required Permissions:** Manage Messages|
|`/prune emoji`|Prunes all messages containing emojis in a channel.<br>**Required Permissions:** Manage Messages|
|`/punishments case`|Views detailed information about a single punishment case in this server.<br>**Required Permissions:** Moderate Members|
|`/reminder list`|Lists all your reminders.|
|`/reminder create`|Creates a new non-repeating reminder.|
|`/reminder repeat`|Creates a new repeating reminder.|
|`/reminder remove`|Removes one of your existing reminders.|
|`/role info`|Displays information about a role.<br>**Required Permissions:** Manage Roles|
|`/role mention`|Mentions a role, temporarily making it mentionable if needed.<br>**Required Permissions:** Manage Roles|
|`/role grant`|Grants (gives) a role to a member.<br>**Required Permissions:** Manage Roles|
|`/role grant-all`|Grants (gives) a role to all members.<br>**Required Permissions:** Manage Roles|
|`/role revoke`|Revokes (removes) a role from a member.<br>**Required Permissions:** Manage Roles|
|`/role revoke-all`|Revokes (removes) a role from all members.<br>**Required Permissions:** Manage Roles|
|`/role create`|Creates a new role.<br>**Required Permissions:** Manage Roles|
|`/role clone`|Clones an existing role, including all of its information and permissions.<br>**Required Permissions:** Manage Roles|
|`/role modify`|Modifies an existing role.<br>**Required Permissions:** Manage Roles|
|`/role move`|Moves an existing role above or below another role.<br>**Required Permissions:** Manage Roles|
|`/role delete`|Deletes an existing role permanently.<br>**Required Permissions:** Manage Roles|
|`/self timezone`|Sets your timezone. Used for specifying and converting your local time into UTC.|
|`/self demerit-points`|Views your current demerit points in a server.|
|`/self punishments`|Views your current punishments in a server.|
|`/server info`|Displays detailed information about this server.|
|`/tag-admin send`|Sends a tag to a specified channel.<br>**Required Permissions:** Manage Guild|
|`/tag-admin modify`|Modifies a user's tag.<br>**Required Permissions:** Manage Guild|
|`/tag-admin delete`|Deletes any user's tag.<br>**Required Permissions:** Manage Guild|
|`/tag-admin transfer`|Force transfers a tag to another member, making them the owner.<br>**Required Permissions:** Manage Guild|
|`/tag-admin link`|Links a tag to another via a button.<br>**Required Permissions:** Manage Guild|
|`/tag-admin unlink`|Unlinks a linked tag button from an existing tag.<br>**Required Permissions:** Manage Guild|
|`/tag list`|Lists all tags in this server.|
|`/tag create`|Creates a new tag.|
|`/tag show`|Recalls a specific tag and sends it.|
|`/tag info`|Displays information for a specific tag.|
|`/tag modify`|Modifies one of your tags.|
|`/tag delete`|Deletes one of your tags.|
|`/tag transfer`|Transfers a tag to another member, making them the owner.|
|`/tag claim`|Claims a dormant tag of a member who has left the server.|
|`/user search`|Searches for users matching your input.<br>**Required Permissions:** Moderate Members|
|`/user info`|Displays information for a user or member.|
|`/user server-avatar`|Displays a member's server avatar.|
|`/user avatar`|Displays a user or member's global avatar.|