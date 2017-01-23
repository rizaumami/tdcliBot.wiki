Various uncategorized functions.

## Shell Commands

Run bots host shell system command. The command is executed by the same user who is running the bot.

**WARNING**: _This plugin interfaces with your operating system. Even without root privileges, a bad command can be harmful._

Command | Description
--------|-----------------
`!bin <command>` | Run a system shell `command`.
`!run <command>` | Run a system shell `command`.

**Example**:  
- `!bin git pull`
- `!bin sudo restart tdcliBot`

***

## Bot API

Message formatting only enabled for bot API. Merbot uses bot API to send pretty message.  
When first deploying `merbot`, the installation wizard will asking for bot API token.  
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
`!setlang` [language_code]` | Set bots language. Language ID is in a form of ISO 639-1 language code.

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

Command | Description
--------|-----------------
`!getconfig` | Download bots `config.lua`.