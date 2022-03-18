Joshua Cadavez will create a Discord bot with JavaScript.

See the side menu / TABLE OF CONTENTS for what it will cover.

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
    1. Optional, but run `npm install --save-dev eslint`. Linters check syntax and enforces consistent code that follows specific style rules. But, you can define them yourself. Follow the rest of [these steps](https://discordjs.guide/preparations/setting-up-a-linter.html#setting-up-eslint-rules) to define some rules. So, when you run `npx eslint *.js`, it'll enforce the linting rules.

# CH 2: Setup your Discord bot app for the server

1. Copy and save your bot's token in your private notes. NOTE: Do NOT share it with anyone or [they'll possess your bot](https://discordjs.guide/preparations/setting-up-a-bot-application.html#token-leak-scenario)! For example, below's token is `OTUyNzM4MjMxMTMxMjA1NjQy.Yi6Ynw.ZqoGQXirDaI_IzcqQ1J6UQFwROs` (if leaked, you can reset it)
<img width="829" alt="image" src="https://user-images.githubusercontent.com/13317525/158096552-55b49e96-51a7-43b1-8e4f-cd4e39f51e5d.png">

2. Create a config.json file like below (should not commit, add this to .gitignore). And add your token to it.
```
{
	"token": "your-token-goes-here" // in this case 'OTUyNzM4MjMxMTMxMjA1NjQy.Yi6Ynw.ZqoGQXirDaI_IzcqQ1J6UQFwROs'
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
<img width="1350" alt="image" src="https://user-images.githubusercontent.com/13317525/158107090-48405353-9520-4be7-9d6c-85c53d21f985.png">
    3. For 'Bot Permissions', select the following from the image below. 
<img width="1247" alt="image" src="https://user-images.githubusercontent.com/13317525/158101806-306b9524-c3f9-4afd-9ebb-5dafb10b1e9e.png">

5. Copy and paste the url generated below to your browser. Select which Server you want to test your bot on.
<img width="821" alt="image" src="https://user-images.githubusercontent.com/13317525/158102006-283f92b7-1a03-41ad-8dcf-847db36158f1.png">

6. Approve it for all its requested permissions.
<img width="863" alt="image" src="https://user-images.githubusercontent.com/13317525/158102075-792d0b8b-5720-4f91-b3bb-b050a70f9815.png">

7. To confirm it's added, check your selected Server on Discord. It'll ping it's added
<img width="880" alt="image" src="https://user-images.githubusercontent.com/13317525/158102201-2ea37c71-d13f-42be-a6b7-f09a9e8dd661.png">

8. Create the main file index.js with the below code. Won't work if you don't have your config.json set up (see `CH 2: Step 2`)
```
// Require the necessary discord.js classes
const { Client, Intents } = require('discord.js');
const { token } = require('./config.json');

// Create a new client instance
const client = new Client({ intents: [Intents.FLAGS.GUILDS] });

// When the client is ready, run this code (only once)
client.once('ready', () => {
	console.log('Ready!');
});

// Login to Discord with your client's token
client.login(token);
``` 

9. Add to your package.json in the 'scripts' section below. 
```
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "main": "index.js"
  },
```

10. Run the app via `node index.js` or `node .`. You should see it log in your CLI "Ready!"


# CH 3: Add Command Handling
You'll need command handling to handle the bot's conditional scenarios better than chaining `if / else if`.

1. Install the REST Discord API types via `npm install @discordjs/builders @discordjs/rest discord-api-types`
2. Create the deploy-commands.js script with below. 
     1. You'll need to pay attention to the following variables
           - `clientId` - Your client's id
           - `guildId` - Your development server's id
           - `commands` - An array of commands to register. The slash command builder from `@discordjs/builders` is used to build the data for your commands

```
const { SlashCommandBuilder } = require('@discordjs/builders');
const { REST } = require('@discordjs/rest');
const { Routes } = require('discord-api-types/v9');
const { clientId, guildId, token } = require('./config.json');

const commands = [
	new SlashCommandBuilder().setName('ping').setDescription('Replies with pong!'),
	new SlashCommandBuilder().setName('server').setDescription('Replies with server info!'),
	new SlashCommandBuilder().setName('user').setDescription('Replies with user info!'),
]
	.map(command => command.toJSON());

const rest = new REST({ version: '9' }).setToken(token);

rest.put(Routes.applicationGuildCommands(clientId, guildId), { body: commands })
	.then(() => console.log('Successfully registered application commands.'))
	.catch(console.error);
```

3. Add the config.json the `clientId` and `guildId` like below
    1. You can find the `clientId` via your url
    2. You can find the `guildId` in Discord.
         1. Go to your settings. 
         2. On the "Advanced" page, turn on "Developer Mode". This will enable a "Copy ID" button in the context menu when you right-click on a server icon, a user's profile, etc.
<img width="953" alt="image" src="https://user-images.githubusercontent.com/13317525/158106061-d24b336a-ca2b-4e1d-95ba-dc74b2977957.png">
<img width="224" alt="image" src="https://user-images.githubusercontent.com/13317525/158106244-e1ccdb68-0d78-48d4-94ce-4f649e349f01.png">

Your config.json should look similarly like below
```
{
    "clientId": "123456789012345678",
    "guildId": "876543210987654321",
    "token": "OTUyNzM4MjMxMTMxMjA1NjQy.Yi6Ynw.ZqoGQXirDaI_IzcqQ1J6UQFwROs"
}
```

4. Run `node deploy-commands.js` to register your commands to the server. You need to run it each time you add/edit existing commands.

5. Add below the code to the index.js file. 
    1. `.isCommand()` checks if interaction is a command
    2. `.commandName()` checks what command it is
    3. `.reply()` responds to interactions

```
client.on('interactionCreate', async interaction => {
	if (!interaction.isCommand()) return;

	const { commandName } = interaction;

	if (commandName === 'ping') {
		await interaction.reply('Pong!');
	} else if (commandName === 'server') {
		await interaction.reply('Server info.');
	} else if (commandName === 'user') {
		await interaction.reply('User info.');
	}
});
```

6. Cancel the app process if it's still running by key combo `CTRL` + `C`. Then, rerun the app with `node index.js`
    1. In your test Discord server, if you type and enter one of the commands in the input box prefixed with a "/", the bot will respond!
<img width="576" alt="image" src="https://user-images.githubusercontent.com/13317525/158108286-d1a0dc46-043b-4c53-9cc8-850ea48c83cd.png">

7. Replace the index.js `user` and `server` commmands with below. Then, rerun the app. You'll notice that the bot can ping the user and server info 
```
...
	} else if (commandName === 'server') {
		await interaction.reply(`Server name: ${interaction.guild.name}\nTotal members: ${interaction.guild.memberCount}`);
	} else if (commandName === 'user') {
		await interaction.reply(`Your tag: ${interaction.user.tag}\nYour id: ${interaction.user.id}`);
...
```

# CH 4: Organizing Commands
If we create more commands for the bot, the 'index.js' will get more messy. It's better to give each command a separate file.

1. Create a 'commands' folder at the project root level
<img width="263" alt="image" src="https://user-images.githubusercontent.com/13317525/158674388-b37dad3d-a7f4-43bc-961c-007da04b876f.png">

2. Inside the folder, create a 'ping.js' file for your ping command. it should have below.

```
const { SlashCommandBuilder } = require('@discordjs/builders');

module.exports = {
    data: new SlashCommandBuilder()
        .setName('ping')
        .setDescription('Replies with Pong!'),
        async execute(interaction) {
            await interaction.reply('Pong!');
        }
}
```

3. Create another file for each command. Note, for commands that rely on `interaction`, you can code them like below

```
async execute(interaction) {
    await interaction.reply(`Server name: ${interaction.guild.name}\nTotal members: ${interaction.guild.memberCount}`);
}
```

4. We'll refactor the 'index.js' into below. The `fs` library will filestream the commands into this file.

```

const fs = require('node:fs');
/*
Other imports
*/

const client = /* don't update */

// allows you to access commands in other files
client.commands = new Collection();
const commandFiles = fs.readdirSync('./commands')
	.filter(file => file.endsWith('.js'));

for (const file of commandFiles) {
	const command = require(`./commands/${file}`);
	// Set a new item in the Collection
	// With the key as the command name and the value as the exported module
	client.commands.set(command.data.name, command);
}

// Create a new client instance
const client = new Client({ intents: [Intents.FLAGS.GUILDS] });

// allows you to access commands in other files
client.commands = new Collection();
const commandFiles = fs.readdirSync('./commands')
	.filter(file => file.endsWith('.js'));

for (const file of commandFiles) {
	const command = require(`./commands/${file}`);
	// Set a new item in the Collection
	// With the key as the command name and the value as the exported module
	client.commands.set(command.data.name, command);
}

// When the client is ready, run this code (only once)
client.once('ready', () => { /* don't touch */});

client.on('interactionCreate', async interaction => {
	if (!interaction.isCommand()) return;

	const command = client.commands.get(interaction.commandName);

	if (!command) return;

	try {
		await command.execute(interaction)
	} catch (error) {
		console.error(error);
		// 'ephemeral: true' allows the bot output to be visible only to you
		await interaction.reply({ content: 'There was an error while executing this command!', ephemeral: true })
	}
});

/* leave rest of code alone */ 
```

5. Update your 'deploy-command.js' to below

```
const fs = require('node:fs');
/* Leave imports alone */

const commands = [];
const commandFiles = fs.readdirSync('./commands').filter(file => file.endsWith('.js'));

for (const file of commandFiles) {
	const command = require(`./commands/${file}`);
	commands.push(command.data.toJSON());
}

/* Leave rest of code alone */
```

6. Redeploy your changes by running `node deploy-commands.js`. Then, rerun the bot by stopping its process (`CTRL` + `C`) and run `node .`

# CH 5: Event Handling 
NodeJS is an event-driven architecture to execute code when a specific event occurs.

1. Modify the 'index.js' file with below 
```
/* Leave rest of code alone */

client.once('ready', c => {
	console.log(`Ready! Logged in as ${c.user.tag}`);
});

client.on('interactionCreate', interaction => {
	console.log(`${interaction.user.tag} in #${interaction.channel.name} triggered an interaction.`)
/*
Leave rest of code alone
*/
```
2. Create an 'events' folder and add a 'ready.js' and 'interactionCreate.js' file. It should have the code below
<img width="232" alt="image" src="https://user-images.githubusercontent.com/13317525/158739260-5fe4ceb9-62a7-4de7-8521-ffc5eeccb312.png">

For ready.js
```
// When the client is ready, run this code (only once)
module.exports = {
	name: 'ready',
	once: true,
	execute(client) {
		console.log(`Ready! Logged in as ${client.user.tag}`);
	},
};
```

For interactionCreate.js
```
module.exports = {
	name: 'interactionCreate',
	// we pass the client from the index.js file so it can execute commands
	execute(client, interaction) {
		console.log(`${interaction.user.tag} in #${interaction.channel.name} triggered an interaction.`);
		if (!interaction.isCommand()) return;

		const command = client.commands.get(interaction.commandName);

		if (!command) return;

		try {
			command.execute(interaction)
		} catch (error) {
			console.error(error);
			interaction.reply({ content: 'There was an error while executing this command!', ephemeral: true })
		}
	},
};
```

3. We'll read in these events by updating the index.js to below

How the full index.js file should look like
```
const fs = require('node:fs');
// Require the necessary discord.js classes
const { Client, Collection, Intents } = require('discord.js');
const { token } = require('./config.json');

// Create a new client instance
const client = new Client({ intents: [Intents.FLAGS.GUILDS] });

const eventFiles = fs.readdirSync('./events')
	.filter(file => file.endsWith('.js'));

for (const file of eventFiles) {
	const event = require(`./events/${file}`);
	if (event.once) {
		client.once(event.name, (...args) => event.execute(...args));
	} else {
		client.on(event.name, async (...args) => await event.execute(client, ...args));
	}
}

// allows you to access commands in other files
client.commands = new Collection();
const commandFiles = fs.readdirSync('./commands')
	.filter(file => file.endsWith('.js'));

for (const file of commandFiles) {
	const command = require(`./commands/${file}`);
	// Set a new item in the Collection
	// With the key as the command name and the value as the exported module
	client.commands.set(command.data.name, command);
}

// Login to Discord with your client's token
client.login(token);
```