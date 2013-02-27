##Restoring Your Avatar (stats, items, accidental death, etc)
HabitRPG is quite Beta-quality at present, and many find they need to restore character attributes as a result. To do this, click `User -> Settings -> Restore`, enter your numbers, click "Save & Continue". This will be removed once Habit is more stable.

![User Dropdown](https://www.evernote.com/shard/s17/sh/b21975ff-0881-4181-a2d6-5e912738732f/391f6eeb828341285d02f410d3fb3362/res/116e9e08-98ab-4119-ae5b-f1f667fffc03/skitch.png?resizeSmall&width=832)
![User Settings](https://www.evernote.com/shard/s17/sh/b42d5cfc-2ea7-48e6-8814-f703de0ca5be/27bc11023d23721061f86d3e871abb5a/res/b9f8e0ac-27fd-4fa6-96f7-892dd31cf94b/skitch.png?resizeSmall&width=832)
![Restore Modal](http://gyazo.com/94254169aa3734df0110403ade29c63a.png?1361975077)

##Lost Progress

##User not found
I still get a (rare) email from time to time about lost accounts. Here's the back-story:

 1. Firstly, make sure you're using your **username** and that you're using proper capitalization. That's the most common issue I'm finding. I have [email login](https://github.com/lefnire/derby-auth/issues/22) in the feature queue, as well as [sending username](https://github.com/lefnire/derby-auth/issues/23) in "forgot password" email.
 2. Now for the rest: a long while back there were some data-loss issues, which effected various parts of the user document (don't worry, this isn't happening any more). One of those bits was the `auth` variable, which includes Facebook or Local (uname/password) meta. People who lost their habits or stats knew right away because they saw it in the app, but people who lost their `auth` property haven't known until recently. The reason is the browser maintained their login session, and only recently have sessions begun expiring or users logging out, and upon attempted re-login the app can't find their `auth` variable.

So what to do? If you have your `user id` (long string that looks like 77b14c20-7b7e-11e2-b92a-0800200c9a66) then that's the best case scenario, I can restore you - [email me](mailto:tylerrenelle@gmail.com). If not, I'll have a look through my older backups to see what I can find. If I can't find anything, I'll need something unique about your account that you remember - like the exact text of a unique habit, not "Exercise" - something unique like "Call Mary Smith on Friday"