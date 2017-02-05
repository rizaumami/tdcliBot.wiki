**tdcliBot**'s administration uses rank system that differentiate privileges for each of rank.  
Higher rank inherits the privileges of the lower.

## sudo
**Rank**: `5 `  
**Title**: Sudo  

`sudo` user or sudoers is the highest rank and have all privileges.  
It's inherits the privileges of `admin`, `owner` and `mod`.  
Initiallly, `sudo` is the bot account. But we can add `sudo` users later using `visudo` command.

`sudo` privileges:
* set the bot to autoleave
* promote or demote another sudoers
* promote or demote administartors

## admin 
**Rank**: `4`  
**Title**: Administrator  
 
`admin` is the second highest rank after `sudo` and inherits the privileges of `owner` and `mod`.  

`admin` privileges:
* create group
* globally ban user
* add or remove groups from administration
* enable or disable bot in a group
* whitelisting or remove whitelist groups
* whitelisting or remove whitelist users
* promote or demote groups owners

## owner  
**Rank**: `3`  
**Title**: Owner  

`owner` is a group owners. It's inherits the privileges of `mod`.  

`owner` privileges:
* set group settings
* set group restrictions
* promote or demote moderators

## mod
**Rank**: `2`  
**Title**: Moderator  
  
`mod` is the least privileged in the rank system.

`mod` privileges:
* kick users
* ban users
* invite users

## user  
**Rank**: `1`  
**Title**: User  

`user` is regular user.  
It's have no priveleges but can still issuing bot's commands; i.e print groups invite link, rules and descriptions.

## ban 
**Rank**: `0`  
**Title**: Banned  
 
`ban` is banned or globally banned user.  
Will be kicked out of the group and re-kicked if try to re-join.