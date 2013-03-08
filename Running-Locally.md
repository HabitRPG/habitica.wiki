To run HabitRPG on your own:

1. Install [Node.js](http://nodejs.org/) & [MongoDB](http://www.mongodb.org/)
2. `git clone --recursive -b develop https://github.com/lefnire/habitrpg.git`
3. `cd habitrpg && npm install`
4. `cp config.json.example config.json` (you may chose to edit config.json with your own values, but you should get by with the defaults)
5. `node server.js`   
6. Open `http://localhost:3000` in your browser (not IE!)
   
If you get the `EMFILE` error, see [this workaround](https://github.com/lefnire/habitrpg/issues/429#issuecomment-14631283)