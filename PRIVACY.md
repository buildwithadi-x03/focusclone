# FocusClone Privacy Policy

Last updated: December 9, 2026

FocusClone ("the bot", "we") is a Discord application that copies a server's structure — categories, channels, roles and permission overwrites — into another server, saves server structures as reusable templates, and provides moderation and fun slash commands. This policy explains what data the bot processes, why, and how long it is kept.

## Data the bot processes

The bot only receives data through the Discord API, only when someone runs one of its commands in a server where the bot is a member.

- **Server structure.** When `/clone` or `/template save` runs, the bot reads the source server's categories, text/voice/announcement/forum/stage channels, roles (names, colours, permission bitfields, hierarchy order, hoist and mentionable settings), channel permission overwrites, and a few guild settings (verification level, content filter, default notification settings, AFK timeout). Server IDs and channel/role IDs are processed as part of this read.
- **Saved templates.** A template saved with `/template save` is stored as a JSON file on the machine hosting the bot. It contains the same server-structure data described above.
- **Moderation records.** When `/warn` is used, the bot stores a warning record containing the server ID, the warned member's user ID, a sequential warning number, the reason given, the ID of the moderator who issued it, and the time it was issued. Warning records are stored in a local JSON file on the hosting machine. The bot also DMs the warned member the warning reason through Discord.
- **Command inputs.** Options supplied to a command (for example a target member, a channel, a duration, or an announcement message) are processed to carry out that command. Announcement text is posted into the channel the command user chose.
- **Recent messages (purge only).** `/purge` reads recent messages in the current channel in order to select which ones to delete. Message content is used for that operation only and is not stored by the bot.

The bot does not collect passwords, payment information, precise location, contacts, or personal data unrelated to running its commands. It does not read message content outside of the operations described above.

## How data is used

Data is used only to operate the bot's features: building a copy of a server structure, applying or listing saved templates, recording and listing moderation warnings, performing moderation actions members with the right permissions request, and answering fun commands (such as dice rolls or emote commands) which need no stored data at all.

## Sharing

We do not sell personal data, and we do not share stored data with third parties. Data is sent to Discord only as part of performing an action a command user requested (for example creating a channel, or DMing a warning reason to the warned member), and is otherwise processed by Discord under Discord's own privacy policy.

## Storage and security

Templates and warning records are stored as plain files on the operator's hosting machine. The bot token is kept in a local `.env` file and is never published. Access to the hosting machine filesystem is limited to the operator.

## Retention and deletion

- A saved template is kept until it is deleted with `/template delete`, or the host removes it.
- A warning record is kept until it is removed with `/delwarn`, cleared with `/clearwarnings`, or the host removes its data file.
- Server structure read by `/clone` is held in memory for that operation and is not kept afterwards unless saved as a template.
- Removing the bot from a server stops all further processing for that server. Stored templates and warning records for that server can be deleted on request using the contact below.

## Your choices

Server administrators control most of this data through the bot's own commands: `/template delete` removes a saved template, and `/delwarn` / `/clearwarnings` remove warning records. For anything else, contact the bot owner on Discord (**adi.frv**) and we will delete the relevant stored data.

## Children

FocusClone is not directed at children under 13, consistent with Discord's Terms of Service, and we do not knowingly store data relating to anyone under 13.

## Changes

If this policy changes, the updated version will be published at this page's URL with a new "last updated" date, and will apply from that date.

## Contact

Questions about this policy or a deletion request: message the bot owner, **adi.frv**, on Discord.

Discord's own handling of data is described in the Discord Privacy Policy at https://discord.com/privacy.
