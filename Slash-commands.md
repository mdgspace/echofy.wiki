Echofy comes with a host of [`slash commands`](https://api.slack.com/interactivity/slash-commands) to help you administer your chat space
All of these can only be run from an `admin` channel in you Slack Workspace, whose channel ID is the environment variable `SLACK_ADMIN_CHANNEL_ID`

- `/addprofane <word>` - Mark a word as profane for profanity filter
- `/removeprofane <word>` - Mark a word as non profane for profanity filter
- `/ban <username>` - Ban a chat user connected via the frontend from the chat
- `/unban <username>` - Unban a chat user connected via the frontend from the chat (the user should have been banned <7 days before running the command)
- `/users` - View all the users. Currently users are categorized as:
   1. **active** - currently online
   2. **inactive** - offline, but active at least once in the previous 7 days
   3. **banned** - banned manually or due to use of profane language <7 days before

More commands are in the works!