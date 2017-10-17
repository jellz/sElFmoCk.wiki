# sElFmoCk - Installation.


Installing **sElFmoCk** is pretty straightforward. Unfortunately, I've only ever worked with Windows and Ubuntu; I don't have any Mac tutorials here. If anyone would like to send me a tutorial for the Mac, I will be more than happy to publish it here.  

## Windows

### Requirements
- [Node.js v8 or newer.](https://nodejs.org)  
- [Git/Git Bash](https://git-scm.com/)
- Administrator privileges (optional).

First of all, make sure you have Node.js 8 or newer, and Git. Then just follow these steps:
1. Make a new folder called anything you want, for example: **Mockbot**.
2. Open a command line in that folder (either CD to the directory or Shift+click in the file explorer).
3. Run the command `git clone https://github.com/jellz/sElFmoCk/`.
4. Run `cd ./sElFmoCk` to navigate to the correct directory.
5. Run `npm install` and wait for all of the dependencies to be installed.
**_Do not worry about any uninstalled dependency warnings, etc, they are not required - do not install them._**
6. Rename `config.json.example` to `config.json` and enter your Discord user token in the token field.
> What's a Discord user token? How do I find it? Please refer to this tutorial [here.](https://github.com/TheRacingLion/Discord-SelfBot/wiki/Discord-Token-Tutorial) Make sure not to tell anyone your token and remember that changing your password will update your token. Your config file should look like this afterwards:
```json
{
    "token":"mfa123-your-token-here"
}
```
7. Run `node mock.js`, the console should print:  
**sElFmoCk has been loaded, logged in to user YourName#1234! Use "mock! <text>" to start mocking.**
8. Start mocking your friends with your awesome new selfbot!

## Ubuntu

### Requirements
- [Node.js v8 or newer.](https://nodejs.org)  
- [Git/Git Bash](https://git-scm.com/)
- Sudo privileges (optional).
- SSH & FTP access (FTP is optional).

First of all, make sure you have Node.js 8 or newer, and Git. Then just follow these steps:
1. Through SSH or FTP, make a new folder called anything you want, for example: **Mockbot**.
2. Navigate to that folder through the command line (SSH).
3. Run the command `git clone https://github.com/jellz/sElFmoCk/`.
4. Run `cd ./sElFmoCk` to navigate to the correct directory.
5. Run `npm install` and wait for all of the dependencies to be installed.
6. Rename `config.json.example` to `config.json` and enter your Discord user token in the token field.
> What's a Discord user token? How do I find it? Please refer to this tutorial [here.](https://github.com/TheRacingLion/Discord-SelfBot/wiki/Discord-Token-Tutorial) Make sure not to tell anyone your token and remember that changing your password will update your token. Your config file should look like this afterwards:
```json
{
    "token":"mfa123-your-token-here"
}
```
7. Run `node mock.js`, the console should print:  
**sElFmoCk has been loaded, logged in to user YourName#1234! Use "mock! <text>" to start mocking.**
8. Start mocking your friends with your awesome new selfbot!









