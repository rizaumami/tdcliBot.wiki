## Create Group

Creates new group chat.  

Command | Description
--------|------------
`!mkgroup [title]` | Create new group chat, and added bot and requester as members of the group.

`title` is the title of new group chat, it's limited to 255 characters. 

**Example**:  
`!mkgroup tdcliBotDev`  
Create new group chat titled "tdcliBotDev" and added bot and requester as members of the group.

***

## Create Supergroup

Creates new supergroup chat.  

Command | Description
--------|------------
`!mksupergroup [title]` | Create new supergroup chat, and added bot and requester as members of the supergroup.

`title` is the title of new group chat, it's limited to 255 characters. 

**Example**:  
`!mksupergroup tdcliBotDev`  
Create new supergroup chat titled "tdcliBotDev" and added bot as members of the supergroup.

***

## Add Group 
 
Adds a group to the administration system. 

Command | Description
--------|------------
`!gadd` | Execute this inside the group to adds group to the administration system.

***

## Remove Group

Removes a group from the administration system.

Command | Description
--------|------------
`!grem` | Execute this inside the group to remove group from the administration system.

***

## Group List

Returns a list of all administrated groups.

Command | Description
--------|------------
`!groups` | Returns a list of all administrated groups.

***

## Administrator

Manage bots administrators.

Command | Description
--------|------------
`!admin` | Promotes a user to an administrator by reply.
`!admin [username]` | Promotes a user to an administrator by its username.
`!admin [user_id]` | Promotes a user to an administrator by its user id.
`!adminlist` | Returns administrators list.
`!deadmin` | Demotes an administrator to a user by reply.
`!deadmin [username]` | Demotes an administrator to a user by its username.
`!deadmin [user_id]` | Demotes an administrator to a user by its user id.

***

## Group Owner

Manage group owner.

Command | Description
--------|------------
`!setowner` | Promotes a user to the owner by reply.
`!setowner [username]` | Promotes a user to the owner by its username.
`!setowner [user_id]` | Promotes a user to the owner by its user id.
`!owner` | Returns the owner of current group.
`!deowner` | Demotes the group's owner to a user and temporarily replaced by the bot.

***

## Broadcast Message

Sends message to all of the managed groups.

Command | Description
--------|------------
`broadcast [text]` | Sends `text` to all of the managed groups.

***

## Privileges

Command | sudo | admin | owner | mod | user
--------|------|-------|-------|-----|------
`!mkgroup` | ✅ | ✅ | ❌ | ❌ | ❌
`!mksupergroup` | ✅ | ✅ | ❌ | ❌ | ❌
`!gadd` | ✅ | ✅ | ❌ | ❌ | ❌
`!grem` | ✅ | ✅ | ❌ | ❌ | ❌ 
`!groups` | ✅ | ✅ | ❌ | ❌ | ❌ 
`!admin` | ✅ | ❌ | ❌ | ❌ | ❌
`!adminlist` | ✅ | ✅ | ❌ | ❌ | ❌
`!deadmin` | ✅ | ❌ | ❌ | ❌ | ❌ 
`!owner` | ✅ | ✅ | ✅ | ✅ | ✅
`!setowner` | ✅ | ✅ | ❌ | ❌ | ❌
`!deowner` | ✅ | ✅ | ❌ | ❌ | ❌
`!broadcast` | ✅ | ✅ | ❌ | ❌ | ❌