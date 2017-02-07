Plugin to manage a chat group.

Command | Description
--------|------------
`!setabout [about]` | Sets group's description.
`!resetabout` | Delete group's description.
`!setmotd [motd]` | Sets the group's message of the day. HTML is supported, except link.
`!resetmotd` | Delete the group's message of the day.
`!setname [name]` | Sets group's title.
`!setphoto` | Sets group's photo.
`!setrules [rules]` | Sets the group's rules. Rules will be automatically numbered. Separate rules with a new line. HTML is supported.
`!addrule [num] [rule]` | Inserts a single rule as `num`. If `num` is a number for which there is no rule, adds a rule indexed higher than the highest-indexed rule.
`!changerule [num] [rule]` | Changes a single rule. If `num` is a number for which there is no rule, adds a rule indexed higher than the highest-indexed rule.
`!resetrules [num]` | Delete a single rule.
`!resetrules [num]` | Delete a whole rules.
`!setlink` | Sets the group's invite link.
`!filter` | Lists all word filters. Users are automatically kicked after using a filtered term.
`!filter [word]` | Adds or removes a word filters. Users are automatically kicked after using a filtered term.
`!mod` | Promotes a user to a moderator by reply.
`!mod [username]` | Promotes a user to a moderator by username.
`!mod [user_id]` | Promotes a user to a moderator by user_id.
`!demod` | Demotes a moderator to a user by reply.
`!demod [username]` | Demotes a moderator to a user by username.
`!demod [user_id]` | Demotes a moderator to a user by user_id.
`!modlist clear` | Demotes all moderators to users.
`!lock bot` | Prevents the addition of bots by non-moderators.
`!lock flood` | Prevents flooding by rate-limiting messages per user.
`!lock hammer` | Denied globally banned users to enter this group.
`!lock link` | Automatically removes users who post Telegram links to outside groups.
`!lock modrights` | Denied moderators to set the group photo, title, motd, and link.
`!lock rtl` | Automatically removes users who post Arabic script or RTL characters.
`!unlock bot` | Allow the addition of bots by non-moderators.
`!unlock flood` | Will not rate-limiting messages per user.
`!unlock hammer` | Allow globally banned users to enter this group.
`!unlock link` | Allow users to post Telegram links to outside groups.
`!unlock modrights` | Allows moderators to set the group photo, title, motd, and link.
`!unlock rtl` | Allow users to posting Arabic script and/or RTL characters.
`!group settings` | Returns group's settings.
`!getconfig` | Get groups configuration file.
`!autoban [num]` | Sets autokicks number before a user be banned.
`!antiflood` | Returns a list of antiflood values.
`!antiflood [key] [num]` | Sets antiflood values.
`!private [enable]` | Removes this group from the group listing.
`!private [disable]` | List this group to the group listing.
`!about` | Returns a description of the group.
`!motd` | Returns the group's message of the day.
`!rules` | Returns the group's list of rules, or a specific rule.
`!modlist` | Returns a list of moderators for the group.
`!link` | Returns the group's link.

***

## Privileges

Command | sudo | admin | owner | mod | user
--------|------|-------|-------|-----|------
`!about` | ✅ | ✅ | ✅ | ✅ | ✅
`!setabout` | ✅ | ✅ | ✅ | ❌ | ❌
`!resetabout` | ✅ | ✅ | ✅ | ❌ | ❌
`!motd` | ✅ | ✅ | ✅ | ✅ | ✅
`!setmotd` | ✅ | ✅ | ✅ | ✅ | ❌
`!resetmotd` | ✅ | ✅ | ✅ | ✅ | ❌
`!setname` | ✅ | ✅ | ✅ | ✅ | ❌
`!setphoto` | ✅ | ✅ | ✅ | ✅ | ❌
`!rules` | ✅ | ✅ | ✅ | ✅ | ✅
`!setrules` | ✅ | ✅ | ✅ | ✅ | ❌
`!addrule` | ✅ | ✅ | ✅ | ❌ | ❌
`!changerule` | ✅ | ✅ | ❌ | ❌ | ❌
`!resetrules` | ✅ | ✅ | ❌ | ❌ | ❌
`!link` | ✅ | ✅ | ✅ | ✅ | ✅
`!setlink` | ✅ | ✅ | ✅ | ✅ | ❌
`!filter` | ✅ | ✅ | ✅ | ❌ | ❌
`!mod` | ✅ | ✅ | ✅ | ❌ | ❌
`!demod` | ✅ | ✅ | ✅ | ❌ | ❌
`!modlist` | ✅ | ✅ | ✅ | ✅ | ✅
`!modlist clear` | ✅ | ✅ | ✅ | ❌ | ❌
`!lock` | ✅ | ✅ | ✅ | ✅ | ❌
`!unlock` | ✅ | ✅ | ✅ | ✅ | ❌
`!settings` | ✅ | ✅ | ✅ | ❌ | ❌
`!getconfig` | ✅ | ✅ | ✅ | ❌ | ❌
`!autoban` | ✅ | ✅ | ✅ | ✅ | ❌
`!antiflood` | ✅ | ✅ | ✅ | ❌ | ❌
`!private` | ✅ | ✅ | ✅ | ❌ | ❌
`!public` | ✅ | ✅ | ✅ | ❌ | ❌
`!setwelcome` | ✅ | ✅ | ✅ | ❌ | ❌
`!resetwelcome` | ✅ | ✅ | ✅ | ❌ | ❌
`!setgoodbye` | ✅ | ✅ | ✅ | ❌ | ❌
