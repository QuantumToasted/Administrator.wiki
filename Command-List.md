## Utility
|Command|Summary|Usage|
|---|---|---|
|`!!lookingtoplay`<br>`!!ltp`|Toggle "Looking to Play" status on yourself. This role is mentionable and lasts as long as many hours you specify (default 2), up to the guild's maximum allowed time.<br>To remove the role from yourself early, simply use the command again.|`!!ltp`|
|`!!getadmin`<br>|Get a link to invite the bot to your server.|`!!getadmin`|
|`!!stats`<br>|Get bot stats, including uptime, guilds, and other information.|`!!stats`|
|`!!getinvite`<br>`!!invite`<br>`!!inv`|Get the server invite.|`!!invite`|
|`!!emotes`<br>`!!em`|Show the guild's custom emotes.|`!!emotes`|
|`!!avatar`<br>`!!av`|Get a user's avatar. Defaults to yourself.|`!!av`<br>`!!av @SomeUser`|
|`!!help`<br>`!!h`|Get DMed a help message, or get help for an individual command.|`!!h !!phrase`<br>`!!help`|
|`!!modules`<br>|Get a list of available modules.|`!!modules`|
|`!!commands`<br>`!!cmds`|Get a list of commands for a specific module.|`!!commands Utility`|
|`!!suggest`<br>|Make a suggestion. Add an image link anywhere to have it automatically embedded.|`!!suggest Ban all mods.`<br>`!!suggest Make this the server icon: https://i.imgur.com/vnQEfqA.jpg`|
|`!!suggestions`<br>|Display a list of suggestions. The default sort order is **newest**.|`!!suggestions top`<br>`!!suggestions`|
|`!!suggestion`<br>|Approve or deny a suggestion by message ID, or show a suggestion by ID.|`!!suggestion approve 1234567890`<br>`!!suggestion deny 1234567890`<br>`!!suggestion 5`|
## ReactionRoles
|Command|Summary|Usage|
|---|---|---|
|`!!addreactionrole`<br>`!!arr`|Add a reaction role listener to a message.<br>The format is like so: `#channel messageId emote1 role1 emote2 role2 ... emoteN roleN`|`!!arr #somechannel 1234567890 :emote1: "Role 1" :emote2: "Role 2" :emote3: "Role 3"`|
|`!!removereactionrole`<br>`!!rrr`|Remove a reaction role listener given a valid message ID.|`!!rrr 1234567890`|
|`!!getreactionroles`<br>`!!grr`|Displays reaction role listeners on the current guild.|`!!grr`|
## Phrase
|Command|Summary|Usage|
|---|---|---|
|`!!addphrase`<br>`!!setphrase`|Create your own personal phrase. Messages sent in this guild containing this phrase will increment its counter.|`!!addphrase nice meme`|
|`!!removephrase`<br>`!!remphrase`|Remove your set phrase.|`!!remphrase`|
|`!!phraseblacklist`<br>`!!pbl`|Add a specific phrase to the guild's phrase blacklist.<br>Supply the `-c` flag to prevent any phrases containing the supplied text from being created.<br>Supply no arguments to view the current blacklist for this guild.|`!!pbl -c the`<br>`!!pbl poop`|
|`!!removephraseblacklist`<br>`!!rpbl`|Remove a phrase blacklist entry by ID.|`!!rpbl 5`|
|`!!phrasestats`<br>`!!phrase`|Show stats for a user's phrase.|`!!phrase`<br>`!!phrase @SomeOtherUser`|
|`!!phrasetop`<br>|Show the top 10 phrases of length `y`. Supply no length to not filter by length.<br>You may also supply a `-e` or `-m` flag to display only emotes or mentions.|`!!phrasetop`<br>`!!phrasetop 5`|
|`!!searchphrase`<br>`!!sphrase`|Search for phrases using a given keyword.|`!!sphrase nice meme`|
## Permissions
|Command|Summary|Usage|
|---|---|---|
|`!!addpermission`<br>`!!addperm`<br>`!!ap`|Add a permission to the permission list.|`!!ap !!phrase disable #some-channel`<br>`!!ap all enable Some Role`|
|`!!listpermissions`<br>`!!listperms`<br>`!!lp`|Display the permission list.|`!!lp`|
|`!!removepermission`<br>`!!remperm`<br>`!!rp`|Removes a permission given its ID.|`!!rp 5`|
|`!!addblacklistedword`<br>`!!addblw`<br>`!!ablw`|Add a blacklisted word or words to the guild.<br>Any messages sent containing the word will automatically be deleted.<br>Users with the **PermRole** are immune to word blacklisting.|`!!ablw ass`|
|`!!blacklistedwords`<br>`!!blwords`<br>`!!blws`|View this guild's blacklisted words.|`!!blws`|
|`!!removeblacklistedword`<br>`!!remblw`<br>`!!rblw`|Remove a blacklisted word or words by ID.<br>Use !!blws to view blacklisted word IDs.|`!!rblw 15`|
## GuildConfig
|Command|Summary|Usage|
|---|---|---|
|`!!permrole`<br>|Gets or sets this guild's permrole. The permrole is needed for many administrative commands.<br>Setting the permrole requires **Administrator** permissions or guild ownership.|`!!permrole Admin`|
|`!!showguildconfig`<br>`!!showgc`<br>`!!sgc`|Displays all bot configuration settings for this guild.|`!!showguildconfig`|
|`!!invitecode`<br>|Gets or sets the guild's invite code. Using !!invite will grab this code and create a link that users can share to invite others.|`!!invitecode 08bddQ`|
|`!!muterole`<br>|Gets or sets this guild's mute role. Users who are muted with !!mute will have this role applied to them.|`!!muterole Silenced`|
|`!!lookingtoplayrole`<br>`!!ltprole`|Gets or sets this guild's looking to play role. Users who use !!ltp will gain this role.|`!!ltprole Looking to Play`|
|`!!lookingtoplayhours`<br>`!!ltphours`|Gets or sets this guild's maximum looking to play hours. To disable, simply supply a 0 for the timeout.|`!!ltphours 6`|
|`!!upvotearrow`<br>|Gets or sets this guild's upvote arrow. Suggestions and the !!vote command utilize this emote. Defaults to ⬆.|`!!upvotearrow ⬆`|
|`!!downvotearrow`<br>|Gets or sets this guild's upvote arrow. Suggestions and the !! vote command utilize this emote. Defaults to ⬇.|`!!downvote arrow `|
|`!!verboseerrors`<br>`!!ve`|Gets or sets this guild's error display mode.<br>`true` will show all command errors except "Unknown command.".<br>`false` will only show pre-defined errors from within the command.|`!!ve true`|
|`!!greetusers`<br>|Gets or sets this guild's greeting mode.<br>`true` will greet users if the guild has its greeting channel set up.<br>`false` will disable greeting users.|`!!greetusers true`|
|`!!greetmessage`<br>`!!greetmsg`|Gets or sets this guild's greet message. Supports TOML embeds.<br>You may use `{user}` to mention the user you are greeting.|`!!greetmsg Welcome to the server, {user}!`|
|`!!greettimeout`<br>|Gets or sets this guild's greeting timeout, in seconds. The greeting message will be automatically deleted after that many seconds.<br>Set to 0 to disable.|`!!greetseconds 60`|
|`!!enablerespects`<br>|Gets or sets this guild's respects functionality. Sending `F` in any channel will increment a respects counter, once per day per user.<br>`true` enables this functionality.<br>`false` disables it.|`!!enablerespects true`|
|`!!invitefiltering`<br>|Gets or sets this guild's invite filtering functionality. Any discord invite links posted that are not invites to this guild will be filtered by the bot and deleted.<br>`true` enables this functionality.<br>`false` disables it.|`!!invitefiltering true`|
|`!!phraseminimumlength`<br>`!!phraseminlength`<br>`!!pml`|Gets or sets this guild's minimum phrase length, in characters. Phrases **shorter** than this number will not be created. Set to 0 to disable.|`!!phraseminlength 3`|
|`!!logchannel`<br>|Get or set this guild's log channel. User leave/join/ban/unban/kick and message deletions will be logged to this channel.|`!!logchannel #logs`|
|`!!suggestionchannel`<br>|Get or set this guild's suggestion channel. Users who suggest with !!suggest will have their suggestions posted to this channel.|`!!suggestionchannel #suggestions`|
|`!!suggestionarchive`<br>|Get or set this guild's suggestion archive channel. Approved or denied suggestions will be posted to this channel.|`!!suggestionarchive #suggestionarchive`|
|`!!greetchannel`<br>|Get or set this guild's greeting channel. Users who join will trigger a greeting message.|`!!greetchannel #welcome`|
## Fun
|Command|Summary|Usage|
|---|---|---|
|`!!respects`<br>|Show global respects stats.|`!!respects`|
|`!!crosstalk`<br>|Start or join a crosstalk call.<br>If no calls are found, starts an empty call and waits for another channel to connect.<br>You may supply the `-c` flag to generate a code that you can use to connect to your call directly.<br>Using a code is optional, omitting a code for the command will simply find the first available call.<br>You may supply a given code to automatically connect to that specific call. See **Usage** for examples.|`!!crosstalk`<br>`!!crosstalk -c`<br>`!!crosstalk 1b5dft61`|
|`!!vote`<br>|Start a vote in the current channel. Attach an image or image link to have the bot display the image in the embed.|`!!vote Ban all mods.`|
|`!!roll`<br>|Roll some dice.|`!!roll 1d20 + 5 + 1d6`|
|`!!big`<br>|Blow up an emote.|`!!big :MedGrin:`|
|`!!choose`<br>|Choose from a list of things, separated by `;`.|`!!choose eat;sleep`|
|`!!randomtip`<br>`!!tip`|Get a random TF2 class tip. You may supply a class name to get a tip for that class.|`!!tip`<br>`!!tip scout`|
|`!!rate`<br>|Rate something out of 10.|`!!rate having a gf`|
|`!!8ball`<br>`!!8`|Ask the Magic 8-ball a question.|`!!8ball will I die tomorrow?`|
## Administration
|Command|Summary|Usage|
|---|---|---|
|`!!prune`<br>`!!delet`<br>`!!clear`|Delete messages in the current channel.|`!!prune 50`<br>`!!prune 25 ignore pin`<br>`!!prune 10 @SomeSpammer`|
|`!!warn`<br>|Warn a user.|`!!warn @SomeRuleBreaker Please do not break our rules.`|
|`!!warnings`<br>|View a user's warnings. Supply no user to see warnings you've given.|`!!warnings @SomeIdiot`<br>`!!warnings`|
|`!!warnclear`<br>|Clear all warnings for a specific user, or a single warning given its ID.|`!!warnclear @SomeIdiot`<br>`!!warnclear 3`|
|`!!warnpunish`<br>`!!warnp`|Set or update a warning punishment. The first argument is the number of warnings to receive the punishment, the second argument is type of punishment. Supply no type to remove the punishment for those number of warnings.|`!!warnp 3 Kick`<br>`!!warnp 5`|
|`!!warnpunishlist`<br>`!!warnpl`|View the current warning punishments.|`!!warnpl`|
|`!!note`<br>|Add a note for a user.|`!!note @SomeEdgyDude Threatened to raid the server.`|
|`!!noteremove`<br>`!!noterm`|Remove a single note given its ID.|`!!noterm 6`|
|`!!notes`<br>|View a user's notes. Supply no user to see notes you've given.|`!!notes @SomeUser`<br>`!!notes`|
|`!!mute`<br>|Mutes a user for an optional amount of time and reason.|`!!mute @SomeSpammer`<br>`!!mute @SomeSpammer 1d`<br>`!!mute @SomeSpammer 1d shut up nerd`|
|`!!unmute`<br>|Unmutes a user by name or mute ID.|`!!unmute @SomeGoodDude`|
|`!!mutes`<br>|View guild user mutes. Supply a page number to view more.|`!!mutes`|
|`!!say`<br>|Send a message in a specified channel using the bot. Supports TOML embeds. Channel defaults to the current channel you are in.|`!!say #somechannel Please move the conversation to #someotherchannel.`|
|`!!edit`<br>|Edit a bot message with a specific channel and message ID. Supports TOML embeds. Channel defaults to the current channel you are in.|`!!edit #somechannel 1234567890 haha memes`|
|`!!kick`<br>`!!k`|Kick a user with an optional reason.|`!!kick @SomeRuleBreaker`|
|`!!softban`<br>`!!sb`|Softban a user with an optional reason. A "softban" is essentially a ban + unban, pruning the user's messages as well.|`!!sb @SomeSpammer Do not spam.`|
|`!!ban`<br>`!!b`|Ban a user with an optional reason.|`!!ban @SomeIdiot Your kind are not welcome here.`|
|`!!hackban`<br>|Ban a user, even if they aren't on the server, by their user ID.|`!!hackban 0123456789 Don't come back.`|
|`!!userinfo`<br>`!!uinfo`|Get info about a user. Defaults to yourself.|`!!uinfo`<br>`!!uinfo @SomeUser`|