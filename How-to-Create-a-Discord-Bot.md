Joshua Cadavez will create a Discord bot with JavaScript.

WARNING: These instructions will be for Macbook. You may use the Discord docs to find alternatives for Windows.

# Prerequisites (instructions in links)
1. [latest XCode](https://developer.apple.com/xcode/) (You might not need it for Windows)
2. [latest Homebrew](https://brew.sh/)
3. [latest Node](https://nodejs.org/en/)

# CH 0: Initialize Discord App

Create a new application in [the Discord Developer Portal](https://discord.com/developers/applications). Give it a unique name
<img width="1020" alt="image" src="https://user-images.githubusercontent.com/13317525/158089247-50a712cd-7a95-4d1c-94e6-a1eb75de85d5.png">


It'll initialize an app. Now, click the side menu option 'Bot' and click 'Add Bot'. Note, this requires a unique name on the 'General Information' page so be clever! If it's not, it won't let you create a Bot.

<img width="1257" alt="image" src="https://user-images.githubusercontent.com/13317525/158089396-fc897d89-784f-4a53-814e-fff4b7b1635a.png">

When it creates it, it'll look like below.

<img width="1245" alt="image" src="https://user-images.githubusercontent.com/13317525/158089622-bb958f2f-b9f1-4b24-8898-996f334d3479.png">

# CH 1: Setup your MacBook local environment

1. Create a folder to host your project files.
2. Via your CLI (I used Terminal), make that folder your root. Then, initialize your project directory via running `npm init`
<img width="535" alt="image" src="https://user-images.githubusercontent.com/13317525/158095032-dd7cc6ac-a574-406f-974f-50603a7a888d.png">

3. 