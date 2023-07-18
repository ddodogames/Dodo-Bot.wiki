# Getting started
Ensure you have the following requirements:
* Latest version of node.js such as v18 LTS for example
* A host ready to handle bot's features or at least a local host with good device (not tested on weak devices)
* Have a discord bot created and invited in your server to use Dodo-Bot v2

# Setup (Local Hosting)

This is not recommended if your device is old or if you want the bot to be always 24 hours online. This setup is only if you want to test Dodo-Bot using your own device.

1. Download the bot's code using Github's download button and extract the bot's source code to a folder you want
2. Open visual studio code (or any ide you use to code) and go to the bot's folder you have chosen
3. Go to the index.js file of the bot and replace `process.env.TOKEN` with your bot token in quotes, for example `"BOT TOKEN HERE"`
4. Open terminal then run the following:
```js
npm install
```
This will install all the packages needed for the bot to start.


5. Start the bot with `node index.js` and Dodo-Bot will now start
6. (Optional): by default, the bot's prefix is `n!` but can be changed however by going into the variables.js file.

Go to the handlers folder and then go to variables.js file then go to the line 10 of the code and change `n!` to whatever prefix you want.

Feel free to browse the commands of the bot using the help conmmand!
