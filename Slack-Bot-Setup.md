1. Go to https://api.slack.com/apps and click on "Create New App" on the top right corner and choose "From scratch"

![Screenshot from 2023-12-31 14-22-21](https://github.com/mdgspace/Echo/assets/92792271/ad8b635c-0fd7-4810-877f-918e9641744b)

![Screenshot from 2023-12-31 14-22-33](https://github.com/mdgspace/Echo/assets/92792271/cf09e367-a781-437e-bc87-88b160ced973)

2. Fill in the information and click "Create App"

![Screenshot from 2023-12-31 14-23-14](https://github.com/mdgspace/Echo/assets/92792271/def6a542-3eb6-4517-853b-6ceec0758617)


3. Go to "Socket Mode" under Settings pane on the left and enable Socket Mode.
Allow only the "connections:write" scope and click on "Generate".

![Screenshot from 2023-12-31 14-25-19](https://github.com/mdgspace/Echo/assets/92792271/fe0caacd-4f40-48a9-baa5-f4181af10283)

4. Copy the generated token. This will be the environment variable "SLACK_APP_TOKEN"
5. Go to "App Manifest" under Features pane on the left and paste this manifest (change the name accordingly)
- Manifest (YAML)
    
    ```yaml
    display_information:
      name: GoTest
    features:
      bot_user:
        display_name: GoTest
        always_online: false
      shortcuts:
        - name: Delete
          type: message
          callback_id: delete_message
          description: Delete this message
      slash_commands:
        - command: /addchanneltoken
          description: add a new channel id
          usage_hint: channelName token
          should_escape: false
        - command: /removeprofane
          description: remove a false profane word
          usage_hint: falseProfaneWord
          should_escape: false
        - command: /addprofane
          description: add a word to list of profanities
          usage_hint: falseNegativeWord
          should_escape: false
        - command: /users
          description: view all chat users
          should_escape: false
        - command: /ban
          description: ban user from chat
          usage_hint: Username
          should_escape: false
        - command: /info
          description: get user information
          usage_hint: username
          should_escape: false
        - command: /unban
          description: allow a user back in the chat
          usage_hint: username
          should_escape: false
    oauth_config:
      scopes:
        bot:
          - channels:history
          - chat:write
          - chat:write.customize
          - commands
          - incoming-webhook
          - users:read
    settings:
      event_subscriptions:
        bot_events:
          - message.channels
      interactivity:
        is_enabled: true
      org_deploy_enabled: false
      socket_mode_enabled: true
      token_rotation_enabled: false
    ```
    
6. Go to "OAuth & Permissions" under the Features pane on the left and click on "Install to Workspace" under "OAuth Tokens for Your Workspace". (On the next screen, click on "Allow")
![Screenshot from 2023-12-31 19-14-30](https://github.com/mdgspace/Echo/assets/92792271/3d6fb35f-a5de-4115-9da4-d425359dc932)

7. Copy the “Bot User OAuth Token” generated. This will be the environment variable "SLACK_AUTH_TOKEN"
8. Put the respective channel IDs in the `.env` file. For how to find the Channel IDs, you can see [here](https://stackoverflow.com/questions/40940327/what-is-the-simplest-way-to-find-a-slack-team-id-and-a-channel-id).
9. All set! You can now start integrating the chat frontend with your web app and get people talking!