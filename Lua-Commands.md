### ⚠ This Wiki page is under active construction, and will receive frequent updates as features are added.

Lua commands are a powerful way to extend Administrator's own functionality into truly, fully custom commands for your server. You control everything - the name, description, options, and even what the command physically does!

## Quick tips
- Lua commands utilize a basic Lua installation **ONLY**. Other flavors or variants of Lua are not supported, though they may share some syntax with Lua.
- The below libraries are enabled by default. If you have a good reason to request another standard library be enabled, feel free to ask.
  - Base
  - Math
  - String
  - Table


## Getting started
This feature is intended for power users who know what they are doing. Basic programming knowledge is a must, and knowledge of Lua itself will only make things easier. There are plenty of resources and tutorials out there, but you're always welcome to start with [Lua's official site](https://www.lua.org/start.html).

### Command file structure
When you submit your file to `/lua-command set`, a certain file structure is expected for the sake of how Lua commands are parsed and handled. Your submitted file **must** have the `.lua` file extension, and **must** follow the below design, or an error will be returned when attempting to create it.
```lua
-- A 'metadata' object MUST be defined.
local metadata = {
    name = "echo",
    permissions = Permission.MANAGE_MESSAGES,
    description = "Repeat some text back to yourself.",
	options = {
		text = {
			description = "The text to echo."
		}
	}
}

-- The END METADATA comment must appear exactly like the below line to indicate an unambiguous metadata/command separation.

-- END METADATA --

-- After the END METADATA comment, you should begin the "execution" section of your command. This is the code that is actually called when a user uses your custom command.

return ctx.parameters.text
```

### Metadata
Command metadata is defined and expressed via the `metadata` object. While this section is far from exhaustive, it can give you a good idea of what to expect when defining metadata for a command. Any options commented with `(optional)` are not required for command metadata. Again using our `/echo` example:
<details> 
  <summary>Metadata example</summary>

```lua
local metadata = {
    -- The name of the command. This is what is displayed in the command menu.
    -- This is absolutely required.
    name = "echo",

    -- (optional) The permissions required to see and execute this command.
    -- For a full list of permission names, see https://discord.com/developers/docs/topics/permissions#permissions-bitwise-permission-flags
    permissions = Permission.MANAGE_MESSAGES,

    -- (optional) The description of the command. This is displayed under the name in the command menu.
    description = "Repeat some text back to yourself.",
    
    -- (optional) The options for this command. These are displayed after the name in the command menu.
    options = {
    
        -- The name of the option. This is required, can only be lowercase characters, hyphens (-), and underscores (_), and must be unique per-command.
        text = {
            -- (optional) The description for this option.
            description = "The text to echo.",
            
            -- (optional) The type for this option. Defaults to "string".
            --[[
                Available options are:
                "string"
                "integer"
                "boolean"
                "user"
                "channel"
                "role"
                "mentionable"
                "number"
                "attachment"
                "subcommand"
                "subcommandgroup"
            --]]
            type = "string",
            
            -- (optional) Whether this option is required (true) or optional (false) for the command. Defaults to required (true).
            required = true,
            
            -- (optional) If type = "channel", an array of channel types this option accepts.
            --[[
                Available options are:
                "text"
                "direct"
                "voice"
                "group"
                "category"
                "news"
                "newsthread"
                "publicthread"
                "privatethread"
                "stage"
                "directory"
                "forum"
            --]]
            -- channelTypes = { "text", "publicthread" },
            
            -- (optional) The minimum value for an "integer" or "number" option, or the minimum length for a "string" option. Defaults to no minimum.
            -- minimum = 5,
            
            -- (optional) The maximum value for an "integer" or "number" option, or the maximum length for a "string" option. Defaults to no maximum.
            -- maximum = 500,
            
            -- (optional) If type = "subcommand" or "subcommandgroup", specifies a table of nested options below this option.
            -- More detailed documentation on this Discord feature can be found here: https://discord.com/developers/docs/interactions/application-commands#application-command-object-application-command-option-structure
            --[[
                This is used for more advanced command structure, such as the following:
                /something create <name>
                /something delete <name>
                /something modify <name>
            --]]
            -- options = { },
        }
    }
}
```
</details>

### The `ctx` Table
Your command's "context" table, `ctx`, stores various data pertaining to the command, where it was executed, who executed it, and what information was passed to the command, if any. Several methods and properties are available to you, including but not limited to:
