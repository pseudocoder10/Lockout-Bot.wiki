Although the bot is [public](https://discord.com/oauth2/authorize?client_id=669978762120790045&permissions=0&scope=bot), you can set it up for your own server by following these instructions:

1. Create a discord bot. Detailed instructions are [here](https://github.com/reactiflux/discord-irc/wiki/Creating-a-discord-bot-&-getting-a-token), After this step you must have the bot token with you.
2. Go to applications page of the bot on [Discord Developer Portal](https://discord.com/developers/applications) and **disable** both `presence intent` and `server members intent`.
3. The bot uses PostgreSQL to manage its database. Instructions to setup psql can be found [here](https://www.postgresqltutorial.com/install-postgresql-linux/).
4. Fill the necessary variables in [.env.example](https://github.com/pseudocoder10/Lockout-Bot/blob/master/.env.example) file and rename it to **.env**.
5. Edit the `OWNERS` field in the file [constants.py](https://github.com/pseudocoder10/Lockout-Bot/blob/master/constants.py) to the discord id of users whom you want to grant owner access. 
6. Install all the required libraries by running `pip3 install -r requirements.txt`
7. Finally run the bot by executing `python3 main.py`