## LIST OF TOOLS REQUIRED  
- Python 3.7 or higher - see [here](https://github.com/TEAM-SPIRIT-Productions/Lapis/wiki/Python-Installation) for installation guide
- GitHub Desktop (& alternatives & install guide)

## GENERAL FLOW  
1. Clone the repository
    - See [here](https://github.com/TEAM-SPIRIT-Productions/Lapis/wiki/How-To-Clone) for instructions
2. Set up `venv`
    - Option 1: Run `setup.bat`
      - *Note: This script assumes the `Python` command is associated with Python 3.7+, and not Python 2*
    - Option 2: Refer to [this section of the Python installation guide](https://github.com/TEAM-SPIRIT-Productions/Lapis/wiki/Python-Installation#option-2-virtual-environment)
3. Install dependencies
    - See above if you're using `venv`
    - Else, see [this section](https://github.com/TEAM-SPIRIT-Productions/Lapis/wiki/Python-Installation#option-1-global-environment-not-recommended)
4. Obtain bot token
    - See [here](https://github.com/TEAM-SPIRIT-Productions/Lapis/wiki/Discord-Bot-Setup)
5. Configure `config.json`  
![config](https://media.discordapp.net/attachments/746519006961336370/795472281840517120/d2df4b78e7ef657d8c0e07076c1781ab.png?width=1003&height=348)  
    - Prior to launching the bot, please navigate to config.json found in the `src` folder.
    - Here you will find various settings to fill out
    - First you MUST fill out the BOT_TOKEN section by obtaining a bot token from the [Discord Developer Portal](https://discord.com/developers/docs/intro).
    - The rest of the settings do not need to be filled out for it to work, however feel free to make the changes related to your server
    - If you do not know what you are doing keep `"USE_DEFAULT_DB"` to true.
      - If it is false, the settings below it would be used for ALL database calls
    - If you configure `ADD_ROLE` to true, you HAVE to fill out `ROLE_TO_ADD` which is the role id.
      - *You need to have intents enabled for this function to work! See the [bot setup guide for how to enable intents](https://github.com/TEAM-SPIRIT-Productions/Lapis/wiki/Discord-Bot-Setup)*
6. Test run
    - Launch the `start.bat` and select the Global or VENV depending on how you set up Python!
      - *Note: It defaults to VENV automatically if you don't input anything*
