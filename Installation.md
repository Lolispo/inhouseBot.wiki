## Requirements for all functionalities
1. A discord bot (Register a discord bot)
- Add the discord bot token after generation to your .env file in your code
- Add the discord bot to the server
2. A MySQL database
- Configure connection information in your .env file


## Configure code

1. Clone / Download repository

Install npm if not already installed

2. `npm init` inside directory

Should install everything necessary from package.json

3. Configurate __conf.json__ to have wanted prefix, bot token and database password set up. 

Rename the file __conf.json.EXAMPLE__ into __conf.json__ and add this information. 

To run:

Run the following command: 

`node bot.js`


**Important** Bot needs to get access to edit messages, to remove spam, or will cause errors

Suggestion for this. Add role called `bot` that have this access right and enable it on the bot