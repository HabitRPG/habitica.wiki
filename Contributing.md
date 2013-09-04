As an open source project, Habit is nothing without its contributors! If you're a designer, pixel artist, writer, coder, legal specialist - anything - please jump in where you feel comfortable contributing. **Be bold!** Here are some starter tips for the various fields.

Also, join us in IRC: #habitrpg freenode.net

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

There are three repositories: [website](https://github.com/lefnire/habitrpg/), [mobile](https://github.com/habitrpg/habitrpg-mobile), & [habitrpg-shared](github.com/habitrpg/habitrpg-shared).

###[habitrpg-shared](github.com/habitrpg/habitrpg-shared)
Shared library of character sprites, css, algorithms, helper functions, etc - both mobile & web (and both server & client on web) use this library. If there are any logic errors (custom day start not kicking in, wrong timezone when new-day is calculated, drops not random, etc) it's going to be here. This library needs a lot of help, so if you're a left-brainer (all sorts of algorithms in here), jump in here! Also, we could really use some unit tests...

###[Mobile](https://github.com/habitrpg/habitrpg-mobile)
One of the best decisions we made was launching the app on AngularJS + PhoneGap. This has allowed us to literally copy & paste giant portions of code between web & mobile, making maintenance and developer transferring a breeze. That's right, the mobile app uses the exact same front-end stack of the website.

While PhoneGap has saved us a lot of effort, the major issues here are (1) us not using all the css tricks we can to optimize performance, (2) mobile-only javascript bugs (like ghost clicks & the sort). If you're mobile-web savvy, please jump into this project wherever you can:

* Issues: https://github.com/habitrpg/habitrpg-mobile/issues 
* Features: https://trello.com/b/mXK3Eavg/habitrpg-mobile

Also, before jumping in read [this note](https://github.com/HabitRPG/habitrpg-mobile/issues/107#issuecomment-23524406) on some of the orphan files, habitrpg-shared integration, etc.

###[Website](https://github.com/lefnire/habitrpg)
We originally launched on DerbyJS (which didn't work out, long story short) and we're in mid-transfer to AngularJS - and need your help! If you can cope with a messy codebase, here's the scoop. First, tech stack:

* Server
  * ExpressJS (NodeJS)
  * MongooseJS (MongoDB)
* Client
  * AngularJS
  * Jade
  * Stylus

Now, you'll want to check out the [angular_rewrite](https://github.com/lefnire/habitrpg/tree/angular_rewrite) branch. Follow the `README.md` instructions in there for getting the server running. What we're doing is converting all the old *code* files in `/archive/derby_controllers` to the new Angular controller code in `/assets/js`, side-by-side with converting old `/views/*.html` to the new `/views/*.jade`. As you convert things over, delete the original so we know it's ported.

![html->jade port](https://dl.dropboxusercontent.com/u/3869142/html-file-conversion.png)

![coffee->js](https://dl.dropboxusercontent.com/u/3869142/coffeescript-file-conversion.png)

A side-note on technology: we're moving from CoffeeScript to JavaScript because CS is a bigger barrier-to-entry for Habit as an open-source project. I personally love CoffeeScript, but it's prevented quite a few developers from joining. As far as Jade goes, we need a server templating language without `{{}}` binding syntax (aka, Handlebars & Mustache) since they're incompatible with Angular. We could have gone with EJS - let me know if you think Jade will cause a barrier.

Let's tackle porting features bit-by-bit, self-assign tickets at https://github.com/lefnire/habitrpg/issues?direction=desc&labels=rewrite&page=1&sort=updated&state=open. Right now the most of the major features have been ported (we still need Market), but most of the minor bits (party modals, drop / streak-bonus notifications, Facebook login, etc) haven't been ported. The best bet is to take a peak at the those issues to get a feel, then run the app locally and start playing around - then just tackle whatever issues you see and feel comfy tackling.

As each feature gets ported to Angular, it's likely we'll need to create an API route to handle the data. For example, if you decide to port the Pets feature, you'll probably need `POST /api/v1/user/choose-pet` or something (which doesn't yet exist). I'll add more information here when I can, but see `/src/controllers` & `/src/routes/` for some samples on API routes.

30m Video Tutorial on jumping in, if you're a video learner: https://www.youtube.com/watch?v=pI0W39E33bI

Once the rewrite is complete, we'll move on to these:
* [Issues](https://github.com/lefnire/habitrpg/issues/)
* [Features](https://trello.com/b/EpoYEYod/habitrpg)