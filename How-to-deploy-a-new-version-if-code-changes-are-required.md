We have set up a pipeline to deploy the application from the terminal, using one single command.

```
cd app-deploy
mup deploy
```

# FAQ

* if you need to change the domain, server uri, etc

Go to [/app-deploy/mup.js](https://github.com/WigoHunter/Digital-Nudge/blob/master/app-deploy/mup.js), all the server settings are there in JSON format. You can just change the values, save the file and re-deploy using the command above.

* if terminal tells you "command not found"

Then you probably don't have mup in our local environment yet. Simply run `npm install mup -g` to install mup