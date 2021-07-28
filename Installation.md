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

3. Configurate __.env__ by copying __.env.EXAMPLE__ and add all information necessary

To run tests:
`npm run test`

To start the bot:

`npm run start`

If it works successfully, you should get no error messages and it should say "ready to rumble" in your terminal


**Important** Bot needs to get access to edit messages, to remove spam, or will cause errors

Suggestion for this. Add role called `bot` that have this access right and enable it on the bot