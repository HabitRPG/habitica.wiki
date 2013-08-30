As an open source project, Habit is nothing without its contributors! If you're a designer, pixel artist, writer, coder, legal specialist - anything - please jump in where you feel comfortable contributing. **Be bold!** Here are some starter tips for the various fields.

##Designers
**Hold off for now, we'll re-vamp this writeup after the [rewrite](http://habitrpg.tumblr.com/post/59104876969/website-issues-what-were-doing) release**

##Pixel Artists
Jump into any of [these threads](https://github.com/lefnire/habitrpg/issues?direction=desc&labels=pixel-art&page=1&sort=updated&state=open)

##Writers
 * Write guest posts for other blogs, help get the word out!
 * Get involved with the [Tutorials & Documentation](https://trello.com/c/D7FDXjKd/222-documentation)

##Coders (Web & Mobile)
You are desperately needed! Let's first discuss our technologies so you can decide which repository you want to get involved with.

![HabitRPG Architecture](https://dl.dropboxusercontent.com/u/3869142/HabitRPG%20Architecture.png)

There are three repositories: [website](https://github.com/lefnire/habitrpg/), [mobile](https://github.com/habitrpg/habitrpg-mobile), & [habitrpg-shared](github.com/habitrpg/habitrpg-shared). Our technology stack is:

###habitrpg-shared
Shared library of character sprites, css, algorithms, helper functions, etc - both mobile & web (and both server & client on web) use this library.

###Mobile
We've made a lot of technology mistakes, but one *very* good decision we made was Angular + PhoneGap. This has allowed us to literally copy & paste giant portions of code between web & mobile, making maintenance and developer transferring a breeze.

* AngularJS
* PhoneGap

###Website
* Server
  * ExpressJS (NodeJS)
  * MongooseJS (MongoDB)
* Client
  * AngularJS
  * Jade
  * Stylus

A bit of background (it's complicated). We originally released on DerbyJS. Long story short it didn't work out, and now we're migrating to AngularJS. `angular_rewrite` branch is the one you're interested in.

![html->jade port](https://www.evernote.com/shard/s17/sh/a919d36d-f7c4-40b7-9ab7-e467f7e7071f/60cdb432b5a8ce8c6c7c5b9cca9b8525)

![coffee->js](https://www.evernote.com/shard/s17/sh/85ba9156-7e51-4a11-9cd8-77297cf4111f/777e60e690f9dc3867a5a42c1e8da29d)

* Orphan files: we originally had a dozen hands in the cookie jar creating views, controllers, and styles - a bunch which aren't currently used / are experimental. Also a lot of controllers duplicate the habitrpg-shared/helpers code, the latter should be preferred, the former deleted. The orphan files can also be deleted once they're definitely determined as "not in use" - (it's Git after all, so we're safe). Sorry for the state of things. 
* I was tasked recently to gut as much images, styles, spritesheets, etc as possible from the website and move it into habitrpg-shared so it can be used in mobile. Looks like I definitely missed zzz, feel free to remove that from web (`angular_rewrite` branch) and move into habitrpg-shared (`rewrite` branch, as you've found). Though it looks like you came up with a preferred class for zzz on mobile? that's fine too - we can definitely duplicate functionality / design if they're different on the platforms. I'm sure I missed others too - port as necessary.
* Along those lines, we'll eventually want to port shared Angular Directives & Services also (eg, the userServices.js file is the same in both locations)
* `angular_rewrite` branch is finally starting to clean up. Basically, I have the /archive directory with all the old Derby code, and the /views directory containing both old Derby views (*.html) and converted new Angular views (*.jade). As  I port things, I delete the original *.coffee / *.html. Once all those files are deleted, we'll be officially "ported". This is my excuse of a code roadmap at present, *.coffee & *.html files that aren't yet deleted :) Now that things are a bit cleaner, if you'd prefer to jump into web hit me up - though it sounds like you've gotten your feet wet now with mobile :)
* API - I'm adding API routes only to `angular_rewrite` branch at present. One route is `PUT /api/v1/user {'path1.to.set':value, 'path.two.etc':value}`. So to set resting, we'll use `PUT /api/v1/user {'flags.rest':true}`. This PUT route is kinda catch-all for routes that don't have a proper path. So the real solution here is to develop a `POST /api/v1/user/rest?resting=true` or something like that, I'll implement that soon and ping you. Also side note, I'll eventually migrate the `rest` bool from `flags.rest` to `preferences.resting` since preferences is a public attr, and flags is private (but we want to see when our party members are resting). Another day.
* If you want to use the live API for testing, point it to habitrpg.herokuapp.com for this week. API is developing fast there, and I hope to push a release this sunday

Once that's all done, we'll move on to adding new features, listed on the [Trello board](https://trello.com/board/habitrpg/50e5d3684fe3a7266b0036d6), and any [Critical bugs](https://github.com/lefnire/habitrpg/issues?labels=critical&page=1&state=open)

TODO
* Github boards
* Trello boards
* Main developers