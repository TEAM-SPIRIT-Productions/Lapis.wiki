PLACEHOLDER PAGE

LIST OF TOOLS REQUIRED  
Python 3.6 - link for install guide
Pip - link for install guide
GitHub Desktop (& alternatives & install guide)


GENERAL FLOW  
1. clone
2. set up `venv`
3. install dependencies
4. obtain bot token
5. configure `config.json`
6. test run
---
## First Step (Python)
  - Follow the Python Installation Tutorial [Here](https://github.com/TEAM-SPIRIT-Productions/Lapis/wiki/Python-Installation)

## Second Step (Configuration)
  ![config](https://media.discordapp.net/attachments/746519006961336370/795472281840517120/d2df4b78e7ef657d8c0e07076c1781ab.png?width=1003&height=348)
  - Prior to launching the bot, please navigate to config.json found in the `src` folder.
  - Here you will find various settings you have to fill out
  - First you MUST fill out the BOT_TOKEN section by obtaining a bot token from the [Discord Developer Portal](https://discord.com/developers/docs/intro).
  - The rest of the settings do not need to be filled out for it to work, however feel free to make the changes related to your server
  - If you do not know what you are doing keep `"USE_DEFAULT_DB"` to true.
    - If it is false, the settings below it would be used for ALL database calls
  - If you configure `ADD_ROLE` to true, you HAVE to fill out `ROLE_TO_ADD` which is the role id.

## Third Step (Run)
  - Launch the `start.bat` and select the Global or Venv depending on how you set up python!