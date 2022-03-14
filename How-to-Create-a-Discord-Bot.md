Joshua Cadavez will create a Discord bot with JavaScript.

WARNING: These instructions will be for Macbook. You may use the Discord docs to find alternatives for Windows.

# Prerequisites (instructions in links)
1. [latest XCode](https://developer.apple.com/xcode/) (You might not need it for Windows)
2. [latest Homebrew](https://brew.sh/)
3. [latest Node](https://nodejs.org/en/)
4. [Discord.js](https://github.com/discordjs/discord.js) - Follow Chapter 1 for how (requires above 3 prereqs)

# CH 0: Initialize Discord App

Create a new application in [the Discord Developer Portal](https://discord.com/developers/applications). Give it a unique name
<img width="1020" alt="image" src="https://user-images.githubusercontent.com/13317525/158089247-50a712cd-7a95-4d1c-94e6-a1eb75de85d5.png">


It'll initialize an app. Now, click the side menu option 'Bot' and click 'Add Bot'. Note, this requires a unique name on the 'General Information' page so be clever! If it's not, it won't let you create a Bot.

<img width="1257" alt="image" src="https://user-images.githubusercontent.com/13317525/158089396-fc897d89-784f-4a53-814e-fff4b7b1635a.png">

When it creates it, it'll look like below.

<img width="1245" alt="image" src="https://user-images.githubusercontent.com/13317525/158089622-bb958f2f-b9f1-4b24-8898-996f334d3479.png">

# CH 1: Setup your Discord bot dependencies

1. Create a folder to host your project files.
2. Via your CLI (I used Terminal), make that folder your root. Then, initialize your project directory via running `npm init`. It'll ask you a series of questions. But, you can skip it with `npm init -y`. Feel free to specify the details.
<img width="535" alt="image" src="https://user-images.githubusercontent.com/13317525/158095032-dd7cc6ac-a574-406f-974f-50603a7a888d.png">

3. Run `npm install discord.js`. It'll download dependencies to interact with Discord API.
    1. Optional, but run `npm install --save-dev eslint`. Linters check syntax and enforces consistent code that follows specific style rules. But, you can define them yourself. Follow the rest of [these steps](https://discordjs.guide/preparations/setting-up-a-linter.html#setting-up-eslint-rules) to define some rules

# CH 2: Setup your Discord bot app for the server

1. Copy and save your bot's token in your private notes. NOTE: Do NOT share it with anyone or [they'll possess your bot](https://discordjs.guide/preparations/setting-up-a-bot-application.html#token-leak-scenario)! For example, below's token is `OTUyNzM4MjMxMTMxMjA1NjQy.Yi6Ynw.ZqoGQXirDaI_IzcqQ1J6UQFwROs` (if leaked, you can reset it)
<img width="829" alt="image" src="https://user-images.githubusercontent.com/13317525/158096552-55b49e96-51a7-43b1-8e4f-cd4e39f51e5d.png">

2. Create a config.json file like below (should not commit, add this to .gitignore). And add your token to it.
```
{
	"token": "your-token-goes-here"
}
```

3. Select the side menu option 'OAuth2' > 'General'. Create a redirect url to get authentication to work. 
         1. I've created it with `http://localhost:3001/auth/discord/redirect`

4. Select the side menu option 'OAuth2' > 'URL Generator'. You'll need to create an invite link to add your servers there
    1. A Discord invite link will have this format `https://discord.com/api/oauth2/authorize?client_id=${ID}&permissions=${PERMISSIONS_INTEGER}&scope=bot%20applications.commands`
         1. `https://discord.com/api/oauth2/authorize` authorizes an OAuth2 application (such as your bot) for entry to a Discord server.
         2. `client_id=...` specifies which application you want to authorize
         3. `https://discord.com/api/oauth2/authorize` describes what permissions your bot will have on the server you are adding it to.
         4. `scope=bot%20applications.commands` specifies that you want to add this application as a Discord bot, with the ability to create slash commands.
    2. For 'Scope', select 'bot' 
<img width="1254" alt="image" src="https://user-images.githubusercontent.com/13317525/158101702-dfb643ef-3b5d-4679-9f30-565127bab742.png">
    3. For 'Bot Permissions', select the following from the image below. 
<img width="1247" alt="image" src="https://user-images.githubusercontent.com/13317525/158101806-306b9524-c3f9-4afd-9ebb-5dafb10b1e9e.png">

5. Copy and paste the url generated below to your browser. Select which Server you want to test your bot on.
<img width="821" alt="image" src="https://user-images.githubusercontent.com/13317525/158102006-283f92b7-1a03-41ad-8dcf-847db36158f1.png">

6. Approve it for all its requested permissions.
<img width="863" alt="image" src="https://user-images.githubusercontent.com/13317525/158102075-792d0b8b-5720-4f91-b3bb-b050a70f9815.png">

7. To confirm it's added, check your selected Server on Discord. It'll ping it's added
<img width="880" alt="image" src="https://user-images.githubusercontent.com/13317525/158102201-2ea37c71-d13f-42be-a6b7-f09a9e8dd661.png">

