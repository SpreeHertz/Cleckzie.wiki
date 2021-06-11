# Errors in console

Having errors while trying to run your bot? This wiki page might help.
***


* `[INALID_TOKEN]` <br>
 Re-check the token you provided in `bot.js`. <br>

***

* `Cannot find module` <br>
This can be because of two things. One is because you specified a folder in the wrong way. <br>
 > Remember, by doing `./` the code searches for file(s) inside a folder.
 > <br> Doing `../` the code searches for file(s) outside the folder. <br>

The second reason must be because you haven't installed an npm package yet. You must do it by doing `npm i <modulename>`. <br>

> By `<modulename>`, I mean the argument that was after the `Cannot find module`. <br>
Example: `Cannot find module discord.js` <br>
Then, you must do `npm i discord.js`.

***



* `node_modules` error <br>
Either update the module by doing `npm update <modulename>@latest`. If that didn't work, do `npm i <modulename>`. 





***


(These simple errors are the reason why we tell you to learn basic JavaScript.)