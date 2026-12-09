# FocusClone Privacy Policy

Last updated: December 9, 2026

FocusClone ("the bot", "we") is a Discord application providing moderation and fun slash commands, with a `/help` command that lists them. This policy explains what data the bot processes, why, and how long it is kept.

## Data the bot processes

The bot only receives data through the Discord API, only when someone runs one of its commands in a server where the bot is a member.

- **Moderation records.** When `/warn` is used, the bot stores a warning record containing the server ID, the warned member's user ID, a sequential warning number, the reason given, the ID of the moderator who issued it, and the time it was issued. Warning records are stored in a local JSON file on the hosting machine. The bot also DMs the warned member the warning reason through Discord.
- **Command inputs.** Options supplied to a command (for example a target member, a channel, a duration, or an announcement message) are processed to carry out that command. Announcement text is posted into the channel the command user chose.
- **Recent messages (purge only).** `/purge` reads recent messages in the current channel in order to select which ones to delete. Message content is used for that operation only and is not stored by the bot.
- **Command messages.** Messages beginning with the `&` prefix are processed as commands. The bot owner, and users the owner has granted no-prefix access to (see below), can also run commands by typing the command name without any prefix; for those users, plain messages beginning with a command name are processed the same way. Other members' plain messages are not acted on or stored.
- **No-prefix grants.** When the bot owner grants no-prefix access with `/noprefix grant`, the bot stores that user's ID, the granting owner's ID, the grant time, and its expiry (or that it is permanent) in a local JSON file on the hosting machine. Grants expire automatically at their stated time and can be removed early with `/noprefix revoke`.
- **General commands data.** `/afk` stores your away reason and time. `/remind` stores your reminder text, its due time, and the channel it was set in, until it fires or you ask for deletion. `/todo` stores your task list items. All three are kept in plain JSON files on the hosting machine, keyed by your user ID, and used only to run those commands. `/snipe` and `/editsnipe` use a short in-memory cache of recently deleted/edited message text in channels where the bot is present; that cache is never written to disk and resets when the bot restarts.
- **Tickets.** Servers that set tickets up with `/ticket setup` store the staff role ID, ticket category ID, log channel ID, a ticket counter, and per-ticket records (channel ID, opener's user ID, who claimed/closed it and when) in a local JSON file. Ticket channel contents themselves live in Discord, in the ticket channels the bot creates.
- **Server systems data.** When enabled by a server admin, the bot stores per-server settings and activity records for: automod (filter toggles, blocked words, log channel), welcome messages (channel and template), moderation logging (log channel ID; log lines posted to that channel may quote a deleted message's text), economy (coin balances and daily/work cooldown timestamps per member), and levels (XP totals per member). Message content is read to run automod checks and award XP, and is not stored except for a deleted message's text inside a log line when logging is on, and the short in-memory snipe cache described above.
- **Messages, custom commands, bookmarks and starboard.** Saved messages, auto-responder trigger/response pairs, sticky assignments, custom command definitions, and bookmark links (links only, never message content) are stored in local JSON files keyed by server or user. Starboard settings and board-post IDs are stored per server. Tic-tac-toe games exist only in memory and reset on restart.
- **Giveaways, roles and cases.** Giveaways store the prize, end time, host and entrant user IDs per giveaway until drawn. Join-role and reaction-role settings store role IDs and message/emoji mappings. Moderation cases store, per punishment, its number and type, the member and moderator IDs, the reason, the time, and any appeal text filed with `/appeal`.
- **Antinuke settings and audit events.** Servers can enable antinuke protection with `/antinuke`. The bot then stores that server's settings (enabled or not, punishment choice, thresholds, log channel ID, and whitelisted user/role IDs) in a local JSON file. While enabled, the bot watches moderation events (bans, kicks, channel/role changes, webhook creation, bot adds), reads the matching audit-log entry to identify who performed the action, and counts repeated actions inside a short window. Event details are kept in memory only for that counting window; only the settings above are stored on disk.
- **Account and server details for info commands.** `/userinfo`, `/serverinfo` and `/avatar` read the Discord profile and server information needed to answer, and display it back in the reply. It is not stored.

The bot does not collect passwords, payment information, precise location, contacts, or personal data unrelated to running its commands. It does not read message content outside of the operations described above.

## How data is used

Data is used only to operate the bot's features: recording and listing moderation warnings, performing moderation actions members with the right permissions request, answering fun commands (such as dice rolls or emote commands) which need no stored data at all, and listing commands in `/help`.

## Sharing

We do not sell personal data, and we do not share stored data with third parties. Data is sent to Discord only as part of performing an action a command user requested (for example posting an announcement, or DMing a warning reason to the warned member), and is otherwise processed by Discord under Discord's own privacy policy.

## Storage and security

Warning records and no-prefix grants are stored as plain JSON files on the operator's hosting machine. The bot token is kept in a local `.env` file and is never published. Access to the hosting machine filesystem is limited to the operator.

## Retention and deletion

- A warning record is kept until it is removed with `/delwarn`, cleared with `/clearwarnings`, or the host removes its data file.
- A no-prefix grant is kept until its expiry time passes or it is removed with `/noprefix revoke`. Owners' built-in access is not a stored grant.
- Antinuke settings are kept until the server disables the feature and asks for deletion, or the host removes its data file. Short-window action counters exist only in memory and reset on restart.
- AFK notes clear when you next speak or run `/afk` again. Reminders are deleted when they fire. Todo items stay until you mark them done, clear the list, or ask for deletion. The snipe cache resets on restart.
- Removing the bot from a server stops all further processing for that server. Stored warning records for that server can be deleted on request using the contact below.
- The bot previously offered server-clone and template commands; those features were removed on December 9, 2026, and the bot no longer reads server structures or saved templates. Template files saved by the old feature may still exist on the operator's host; they are no longer accessed by the bot and can be deleted on request.

## Your choices

Server administrators control stored warning data through the bot's own commands: `/delwarn` removes one warning record and `/clearwarnings` removes all of a member's. No-prefix grants are controlled by the bot owner through `/noprefix grant|revoke|list`. For anything else, contact the bot owner on Discord (**adi.frv**) and we will delete the relevant stored data.

## Children

FocusClone is not directed at children under 13, consistent with Discord's Terms of Service, and we do not knowingly store data relating to anyone under 13.

## Changes

If this policy changes, the updated version will be published at this page's URL with a new "last updated" date, and will apply from that date.

## Contact

Questions about this policy or a deletion request: message the bot owner, **adi.frv**, on Discord.

Discord's own handling of data is described in the Discord Privacy Policy at https://discord.com/privacy.
