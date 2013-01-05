To run HabitRPG on your own:

1. Install Node.js & MongoDB
2. `git clone https://github.com/lefnire/habitrpg.git`
3. `cd habitrpg && npm install`
4. `node NODE_DB_URI=mongodb://localhost/habitrpg server.js`
   Note the `NODE_DB_URI=mongodb://localhost/habitrpg` part - that sets an environment variable. There are a bunch of environment variables that HabitRPG uses, but which are required only depending on what you're trying to test (NODE_DB_URI is the only globally required variable). These include:
   * BASE_URL
   * FACEBOOK_KEY
   * FACEBOOK_SECRET
   * NODE_DB_URI
   * NODE_ENV
   * SESSION_SECRET