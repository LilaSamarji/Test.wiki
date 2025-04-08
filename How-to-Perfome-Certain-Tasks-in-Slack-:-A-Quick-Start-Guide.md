# Table of Contents 
1.  [What is Slack?](#concept--what-is-slack-)
2.  [What is A bot in Slack?](#what-is-a-bot-in-slack-)
3.  [What is A channel in Slack?](#what-is-a-channel-in-slack-)
4.  [How to add a bot to a channel ?](#task--how-to-add-a-bot-to-a-channel) 
5.  [How to  set Channel-Specific Notification Preferences ?](#task--set-channel-specific-notification-preferences)


## Concept : What is Slack ?  

Slack is the operating system for work. By bringing together people, processes, data, agents, and AI into one conversational interface, Slack transforms how organizations accomplish their goals.

![Slack overview](https://github.com/LilaSamarji/Test/blob/main/slack1.jpeg)

## What is a Bot in Slack ? 

A Slack bot is an automated program that runs within the Slack messaging platform, designed to perform various tasks and interact with users. These bots can be programmed to respond to specific commands, provide information, and integrate with other tools and services to streamline workflows and enhance productivity.
<div>
<img src="https://github.com/LilaSamarji/Test/blob/main/bot.png" alt="Slack-Bot1" width="400" height="300" />
<img src="https://github.com/LilaSamarji/Test/blob/main/bot2.png" alt="Slack-Bot2" width="400" height="300" />
</div>

## What is a Channel in Slack ? 
  Work is organized into dedicated spaces called channels. Channels bring order and clarity, and you can create them for any project or team.

## Task : How to Add a Bot to a Channel 

###  Purpose  
Use bots to automate tasks, send alerts, or integrate external services into your channel (e.g., GitHub, Jira, reminders).

### Prerequisites  
- You must have permission to add apps/bots to the workspace.  
- The bot must already be installed in the workspace or be available in the app directory.

### Steps  
1. Open the **channel** where you want to add the bot.  
2. Click the **channel name** at the top to open channel settings.  
3. Select **"Integrations"** or **"Add an App"**.  
4. In the search bar, type the bot’s name (e.g., `@Standuply`, `@GitHub`).  
5. Click the bot and then click **"Add to Channel"** or **"Connect"**.  
6. Configure any required settings (e.g., permissions, notification types).  
7. The bot will now appear in the member list and may send a welcome message.

### Expected Outcome  
The bot is now active in the channel and can respond to commands or send automated messages.

###  Tips  
- Use `/invite @botname` in the message box as a shortcut.  
- Most bots have configurable settings through their dashboard or slash commands.

---


## Task : Set Channel-Specific Notification Preferences

### Purpose  
Customize notifications so you’re only alerted to the activity that matters in each channel.

###  Prerequisites  
- You must be a member of the channel.  
- The chat platform must support per-channel notification settings.

###  Steps  
1. Go to the **channel** where you want to change notification preferences.  
2. Click the **channel name** to open settings.  
3. Select **"Notification Preferences"**.  
4. Choose your desired level:
   - `All messages` – Notify for every message.
   - `Mentions only` – Notify only when mentioned.
   - `Nothing` – Mute the channel.
5. (Optional) Customize keyword alerts or mobile preferences if supported.  
6. Save your settings (if required).

### Expected Outcome  
You’ll now only receive notifications from the channel based on your selected preference.

###  Tips  
- Use `/mute #channel-name` or `/unmute` as a quick command.  
- Muted channels still show up in your list—you just won’t be pinged.

