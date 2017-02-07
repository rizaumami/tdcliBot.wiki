## Kick

Removes a user from the group.

Command | Description
--------|------------
`!kick` | Removes a user from the group by reply.
`!kick [username]` | Removes a user from the group by its username.
`!kick [user_id]` | Removes a user from the group by its user_id.
`!kickme` | Removes user from the group.

***

## Ban

Removes a user from the group then re-kicks if try to re-join.

Command | Description
--------|------------
`!ban` | Bans a user from the group by reply.
`!ban [username]` | Bans a user from the group by its username.
`!ban [user_id]` | Bans a user from the group by its user_id.
`!banlist` | Returns list of banned users.
`!banlist clear` | Clear group's bans record.
`!unban` | Unbans a user from the group by reply.
`!unban [username]` | Unbans a user from the group by its username.
`!unban [user_id]` | Unbans a user from the group by its user_id.
`!gban` | Globally bans a user from the group by reply.
`!gban [username]` | Globally bans a user from the group by its username.
`!gban [user_id]` | Globally bans a user from the group by its user_id.
`!gbanlist` | Returns list of globally banned users.
`!gbanlist clear` | Clear bots global bans record.
`!gunban` | Globally unbans a user from the group by reply.
`!gunban [username]` | Globally unbans a user from the group by its username.
`!gunban [user_id]` | Globally unbans a user from the group by its user_id.

***

## Privileges

Command | sudo | admin | owner | mod | user
--------|------|-------|-------|-----|------
`!kick` | ✅ | ✅ | ✅ | ✅ | ❌
`!kickme` | ✅ | ✅ | ✅ | ✅ | ✅
`!ban` | ✅ | ✅ | ✅ | ✅ | ❌
`!banlist` | ✅ | ✅ | ✅ | ✅ | ❌ 
`!banlist clear` | ✅ | ✅ | ✅ | ❌ | ❌ 
`!unban` | ✅ | ✅ | ✅ | ✅ | ❌
`!gban` | ✅ | ✅ | ❌ | ❌ | ❌
`!gbanlist` | ✅ | ✅ | ❌ | ❌ | ❌ 
`!gbanlist clear` | ✅ | ✅ | ❌ | ❌ | ❌
`!gunban` | ✅ | ✅ | ❌ | ❌ | ❌
