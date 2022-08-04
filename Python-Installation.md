# How to install python
## 1. Download the installer
- Get the [Python 3.10.6 Installer](https://www.python.org/ftp/python/3.10.6/python-3.10.6-amd64.exe) from the official site, and install it.  
  - *see [here](https://www.python.org/downloads/release/python-3106/) if you're not on 64-bit Windows*  
  - You may use any version 3.7 or higher

- Alternatively if you're using [**Chocolatey**](https://chocolatey.org/install), just do `choco install python`  

## 2. Run the installer
- Make sure you select `Add to Path` on installation process.  
  - *see [here](https://github.com/TEAM-SPIRIT-Productions/Lapis/wiki/How-To-Add-Python-To-Path) on how to fix, if you missed that step*

To check that you've installed it properly, you can open a shell (either CMD or PowerShell on Windows) and type in: `python --version`  
It should return you the Python version, like so:  
![PythonVer](https://media.discordapp.net/attachments/631249406775132182/796952987179679754/e20f510ed0655a2b64e6f5f227364ada.png)  

## 3. Set up the enviroment
### Option 1: Global Environment (NOT RECOMMENDED)
- After cloning the repository, open up a shell (either CMD or PowerShell on Windows)
- Navigate to the repository folder
- Use the command: `pip install -r requirements.txt`  

Here's an example:  
![global](https://i.imgur.com/IfBRDQW.png)  
*I used `cd` to navigate to the location where my Lapis folder is*

### Option 2: Virtual Environment  
- After cloning the repository, open up a shell (either CMD or PowerShell on Windows)
- Navigate to the repository folder.  
- In the root of the repository, create a virtual environment using `python -m venv venv`  
*Example:*  
![makevirtualenv](https://i.imgur.com/k3grIp5.png)

- Activate the virtual environment using `call venv\scripts\activate.bat` in Command Prompt 
  - The command is `venv/scripts/activate` in PowerShell
  - Note: You can deactivate the venv by using the command deactivate
- Use the command `pip install -r requirements.txt` to install the required modules  
*Example:*  
![virtualdependencies](https://i.imgur.com/abmF0e7.png)
  - Use `pip install wheel`, if the above commands throw errors  