Various system level functions.

***
## Autoleave

If enabled, bot will leaving if invited to unmanaged groups.  
It's better to fine tuning bots privacy settings, e.g, only allow contacts to invite bots into a group.

Command | Description
--------|------------
`!autoleave enable` | Bot will leaving if invited to unmanaged groups.  
`!autoleave enable` | Bot will stays if invited to unmanaged groups.  

***

## Shell Commands

Run bots host shell system command. The command is executed by the same user who is running the bot.

**WARNING**: _This plugin interfaces with your operating system. Even without root privileges, a bad command can be harmful._

Command | Description
--------|-----------------
`!bin <command>` | Run a system shell `command`.
`!run <command>` | Run a system shell `command`.

**Example**:  
- `!bin git pull`

***

## Bot API

Latest `telegram-cli` already able to send bold, italic, and monospace formatted message. But, no for link.  
So, we need an api bot account to send messages that contains link.  
When first deploying `tdcliBot`, the installation wizard will asking for a bot API token.  
If need to change the token, use following command:

Command | Description
--------|-----------------
`!settoken <bot_api_key>` | Set token or bot API key.

**Example**:  
`!bot token 123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11`

***

## Version

Shows bot version.

Command | Description
--------|-----------------
`!version` | Shows bot version.

***

## Bots Language

Set bots language.

Command | Description
--------|-----------------
`!setlang` [language_code]` | Set bots language. Language ID is in a form of [ISO 639-1 language code](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes).

***

## Message Dumping

Returns the raw json of a message.

Command | Description
--------|-----------------
`!dump` | Returns the raw json of a message or replied message.
`!dumptext` | Returns the raw json of a message or replied message, then send it as a file to bot private.

***

## Sudo Management

Manage Sudo users.

Command | Description
--------|-----------------
`!sudo` | Promote replied user as a sudoer.
`!sudo [username]` | Promote `username` as a sudoer.
`!sudo [user_id]` | Promote `user_id` as a sudoer.
`!sudolist` | Returns a list of sudo users.
`!desudo` | Demote replied user from sudoer.
`!desudo [username]` | Demote `username` from sudoer.
`!desudo [user_id]` | Demote `user_id` from sudoer.

***

## Download Bots configurations file

Executes this command in a bot's private message to get system wide configuration file (`config.lua`).  
Executes this command inside a managed group to get group wide configuration file (`config-[chat_id].lua`)

Command | Description
--------|-----------------
`!getconfig` | Download `config.lua` or `config-[chat_id].lua`. `chat_id` is group's id.