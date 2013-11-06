As an open source project, Habit is nothing without its contributors! If you're a designer, pixel artist, writer, coder, legal specialist - anything - please jump in where you feel comfortable contributing. **Be bold!** Here are some starter tips for the various fields.

Also, join us in IRC: #habitrpg freenode.net

##Designers
Habitica tells legend of the Hero [Zakkain](https://github.com/zakkain), who completely rebranded our original 100%-Bootstrap look-and-feel, and gave us a beautiful aesthetic to call our own. Champion as he is, he's now questing in far off realms. If you see any design issues that could use improvement, please do jump in - it's a void that needs filling (we don't have any designers). Most importantly we could really use CSS optimizations help on mobile, if mobile web is something you're comfortable with.

The best bet is to jump into the web, mobile, or shared repos as you see fit. Ping us with questions (the main characters that hang around these days are @paglias, @lefnire, @Shaners, and @meaganoff) or just change something that irks you and submit a pull request. Read below for some of the repository details.

##Pixel Artists
Jump into any of [these threads](https://github.com/lefnire/habitrpg/issues?direction=desc&labels=pixel-art&page=1&sort=updated&state=open). It's a whole vibrant community of artists such as yourself, waiting for you to join the fray!

##Writers
Things we need help with:
 * Write guest posts for other blogs, help get the word out. Heck, even Facebook & Twitter updates. This is Habit's current bread-and-butter. I'll periodically see a surge in traffic, and GA-source it to a fan's blog post - y'all don't know how grateful this makes me :)
 * Get involved with the [Tutorials & Documentation](https://trello.com/c/D7FDXjKd/222-documentation)

##Coders (Web & Mobile)
You are desperately needed! Let's first discuss our technologies so you can decide which repository you want to get involved with.

![HabitRPG Architecture](https://dl.dropboxusercontent.com/u/3869142/HabitRPG%20Architecture.png)

There are three repositories: [website](https://github.com/lefnire/habitrpg/), [mobile](https://github.com/habitrpg/habitrpg-mobile), & [habitrpg-shared](github.com/habitrpg/habitrpg-shared).

###[habitrpg-shared](github.com/habitrpg/habitrpg-shared)
Shared library of character sprites, css, algorithms, helper functions, etc - both mobile & web (and both server & client on web) use this library. If there are any logic errors (custom day start not kicking in, wrong timezone when new-day is calculated, drops not random, etc) it's going to be here. This library needs a lot of help, so if you're a left-brainer (all sorts of algorithms in here), jump in here! Also, we could **really** use some unit tests!

###[Mobile](https://github.com/habitrpg/habitrpg-mobile)
One of the best decisions we made was launching the app on AngularJS + PhoneGap. This has allowed us to literally copy & paste giant portions of code between web & mobile, making maintenance and developer transferring a breeze. That's right, the mobile app uses the exact same front-end stack of the website.

While PhoneGap has saved us a lot of effort, the major issues here are (1) us not using all the css tricks we can to optimize performance, (2) mobile-only javascript bugs (like ghost clicks & the sort). If you're mobile-web savvy, please jump into this project wherever you can:

* Issues: https://github.com/habitrpg/habitrpg-mobile/issues 
* Features: https://trello.com/b/mXK3Eavg/habitrpg-mobile

Also, before jumping in read [this note](https://github.com/HabitRPG/habitrpg-mobile/issues/107#issuecomment-23524406) on some of the orphan files, habitrpg-shared integration, etc.

###[Website](https://github.com/lefnire/habitrpg)

About technology in a bit, but first:
* "I wanna start small" - hit [the issue queue](https://github.com/lefnire/habitrpg/issues), take something that looks simple enough (probably the `priority - minor` & `priority - medium` tickets)
* "I'm ready to dive in, and I want to help where I'm most needed"
  - `priority - critical` and `priority - important` on [the issue queue](https://github.com/lefnire/habitrpg/issues)
  - **Unit tests & Karma tests**! Oh please oh please oh please!
  - We love you and need you.
* "Eff that, I want to *build* things!" - [Trello feature queue](https://trello.com/board/habitrpg/50e5d3684fe3a7266b0036d6)

We originally launched on DerbyJS (which didn't work out, long story short) and we're in mid-transfer to AngularJS - and need your help! If you can cope with a messy codebase, here's the scoop. First, tech stack:

* Server
  * ExpressJS (NodeJS)
  * MongooseJS (MongoDB)
* Client
  * AngularJS
  * Jade
  * Stylus

Check out the [develop](https://github.com/lefnire/habitrpg/tree/develop) branch. Follow the `README.md` instructions in there for getting the server running. What we're doing is converting all the old *code* files in `/archive/derby_controllers` to the new Angular controller code in `/public/js`, side-by-side with converting old `/views/*.html` to the new `/views/*.jade`. As you convert things over, delete the original so we know it's ported. You can tell something hasn't been ported in controller code if it's still using `x-bind=""` instead of `ng-click=""`. 

![html->jade port](https://dl.dropboxusercontent.com/u/3869142/html-file-conversion.png)

![coffee->js](https://dl.dropboxusercontent.com/u/3869142/coffeescript-file-conversion.png)

A side-note on technology: we're moving from CoffeeScript to JavaScript because CS is a bigger barrier-to-entry for Habit as an open-source project. I personally love CoffeeScript, but it's prevented quite a few developers from joining. As far as Jade goes, we need a server templating language without `{{}}` binding syntax (aka, Handlebars & Mustache) since they're incompatible with Angular. We could have gone with EJS - let me know if you think Jade will cause a barrier.

Let's tackle porting features bit-by-bit, [self-assign tickets at here](https://github.com/lefnire/habitrpg/issues?milestone=3&state=open). Right now the most of the major features have been ported, but most of the minor bits (drop / streak-bonus notifications, graphs & charts, etc) haven't been ported. The best bet is to take a peak at the those issues to get a feel, then run the app locally and start playing around - then just tackle whatever issues you see and feel comfy tackling.

30m Video Tutorial on jumping in, if you're a video learner: https://www.youtube.com/watch?v=pI0W39E33bI

Once the rewrite is complete, we'll move on to these:
* [Issues](https://github.com/lefnire/habitrpg/issues/)
* [Features](https://trello.com/b/EpoYEYod/habitrpg)