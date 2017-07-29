Welcome to the OverwatchBot wiki!
# 1. Setting up
## 1.1 Before running
### 1.1.1 Java
**Make sure you have the latest version of the _Java Runtime Environment_ (JRE).**
To update, click [here](https://java.com/en/download/).

### 1.1.2 Discord Key
Visit the [Discord Developer's Portal](https://discordapp.com/developers/applications/me) and create an application. You may set whatever name, description, and picture you want.
Once the application has been created, make sure to bundle a bot user by clicking on the "Create a Bot User" button.
_Warning: The action is irreversible. Once you have created a bot, it stays with your application permanently._
Make sure to invite your bot to your guild/server by visiting the following link (replace <ID> with client ID):
`https://discordapp.com/oauth2/authorize?client_id=<ID>&scope=bot&permissions=536210496`
After you have done that, create a file in the same directory as the .jar file provided titled 'bot.json' and paste the following text in (replace <token> with your bot token).
`
{
  "name": "OverwatchBot",
  "version": "1.2",
  "token": "<token>"
}
`

## 1.2A Launching the application (DEBUG MODE)
Open up a text editor and type the following in (you may also copy and paste):
`java -jar OverwatchBot.jar`

**Make sure to save it as a file with the extension correspondent to your Operating System.**

**Linux**: .sh
**Windows**: .bat
**OS X**: .command

## 1.2B Launching the application (PRODUCTION MODE)

_It is highly recommended to only use production mode in Linux machines._

Open up a text editor and type the following in (you may also copy and paste):
**Linux**: `java -jar OverwatchBot.jar && disown`
**Windows**: `java -jar OverwatchBot.jar & exit`
**OS X**: `java -jar OverwatchBot.jar &`

**Make sure to save it as a file with the extension correspondent to your Operating System.**

**Linux**: .sh
**Windows**: .bat
**OS X**: .command

## 1.3 Launch!
You are now set! Make sure to run the file you just created and the bot should handle the rest.