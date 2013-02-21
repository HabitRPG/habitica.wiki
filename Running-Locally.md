To run HabitRPG on your own:

1. Install [Node.js](http://nodejs.org/) & [MongoDB](http://www.mongodb.org/)
2. `git clone --recursive https://github.com/lefnire/habitrpg.git`
3. `cd habitrpg && npm install`
4. `BASE_URL="http://localhost:3000" FACEBOOK_KEY=abc FACEBOOK_SECRET=abc  NODE_DB_URI=mongodb://localhost/habitrpg node server.js`
   Note each `x=y` before `node server.js` set environment variables. You can either set those variables on the command line as above, or you can place them in your ~/.profile and simply run `node server.js`. Alternatively, you can place them in their own file (such as `~/.habitrpg_profile`) and run `{source ~/.habitrpg_profile; node server.js;}`.
   
   There are many environment variables that HabitRPG uses, but which are only required depending on what you're trying to test. These include:
   * `BASE_URL` - the domain of your site, e.g. 'https://habitrpg.com'
   * `FACEBOOK_KEY`
   * `FACEBOOK_SECRET`
   * `NODE_DB_URI` - the MongoDB database URL
   * `NODE_ENV` - either 'development', 'production', or 'test'
   * `SESSION_SECRET`
   * `PORT` (needed if something else is running on port 3000)
5. Open `http://localhost:3000` in your browser (not IE!)
   