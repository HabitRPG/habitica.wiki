To run HabitRPG on your own:

1. Install [Node.js](http://nodejs.org/) & [MongoDB](http://www.mongodb.org/)
2. `git clone https://github.com/lefnire/habitrpg.git`
3. `cd habitrpg && npm install`
4. `node NODE_DB_URI=mongodb://localhost/habitrpg server.js`
   Note the `NODE_DB_URI=mongodb://localhost/habitrpg` part - that sets an environment variable. There are many of environment variables that HabitRPG uses, but which are only required depending on what you're trying to test (NODE_DB_URI is the only globally required variable). These include:
   * `BASE_URL` - the domain of your site, e.g. 'https://habitrpg.com'
   * `FACEBOOK_KEY`
   * `FACEBOOK_SECRET`
   * `NODE_DB_URI` - the MongoDB database URL
   * `NODE_ENV` - either 'development', 'production', or 'test'
   * `SESSION_SECRET`
   You can either set those variables on the command line as above, or you can place them in your ~/.profile and simply run `node server.js`.