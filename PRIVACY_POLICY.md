Depending on feature use, TrillBot processes:
Discord user IDs and server IDs.
XP and level totals.
Moderation warnings, reasons, moderator IDs, and timestamps.
AI prompts and AI responses, associated with a Discord user ID.
AI request timestamps used to enforce rate limits.
The bot does not need Discord passwords or login credentials. The current leveling feature observes server message events to award XP, but does not save ordinary message contents.
2. Why data is used
Data is used to provide moderation records, leveling, leaderboards, AI chat continuity, rate limiting, troubleshooting, and abuse prevention.
3. AI provider
When a user runs `/ai`, the prompt and recent saved conversation context are sent to the configured AI provider (OpenAI in the starter configuration) to generate a response. The bot's request uses `store: false`. The provider's own policies and applicable data-handling terms still apply. Users should not submit passwords, precise home addresses, financial details, or other sensitive information.
4. Storage and retention
The bot stores data in a local SQLite database on the machine or host where it runs. AI history is associated with a Discord user ID, can be used across servers sharing the same bot database, and is retained in the active database until the user runs `/clearhistory` or the operator deletes the database records. The current code keeps up to 100 AI messages per user in the active database.
Database backups may retain older copies. The operator must set and disclose backup retention and deletion practices before operating a public bot.
5. User controls
`/memory` displays recent saved AI messages privately.
`/clearhistory` deletes the user's AI messages from the active database.
For other data requests, contact [ADD YOUR SUPPORT EMAIL].
Deleting active records does not automatically delete copies in backups or records held by third-party providers.
6. Security and sharing
The operator should restrict access to the bot host, database, logs, and backups. Data may be processed by hosting and AI providers as needed to run the service. The operator should not sell user data.
7. Contact and updates
Privacy contact: [trillionairethegod@gmail.com].
This policy may be updated when the service changes. Publish the current version at a public URL and add that URL to the Discord Developer Portal.
