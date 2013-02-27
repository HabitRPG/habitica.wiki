##Restoring Your Avatar (stats, items, etc.)
HabitRPG is quite Beta-quality at present, and many find they need to restore character attributes as a result. To do this, click `User -> Settings -> Restore`, enter your numbers, click "Save & Continue". This will be removed once Habit is more stable.

##Lost Progress

##User not found
I still get a (rare) email from time to time about lost accounts. Here's the back-story:

 1. Firstly, make sure you're using your **username** and that you're using proper capitalization. That's the most common issue I'm finding. I have [email login](https://github.com/lefnire/derby-auth/issues/22) in the feature queue, as well as [sending username](https://github.com/lefnire/derby-auth/issues/23) in "forgot password" email.
 2. Now for the rest: a long while back there were some data-loss issues, which effected various parts of the user document (don't worry, this isn't happening any more). One of those bits was the `auth` variable, which includes Facebook or Local (uname/password) meta. People who lost their habits or stats knew right away because they saw it in the app, but people who lost their `auth` property haven't known until recently. The reason is the browser maintained their login session, and only recently have sessions begun expiring or users logging out, and upon attempted re-login the app can't find their `auth` variable.

So what to do? If you have your `user id` (long string that looks like 77b14c20-7b7e-11e2-b92a-0800200c9a66) then that's the best case scenario, I can restore you - [email me](mailto:tylerrenelle@gmail.com). If not, I'll have a look through my older backups to see what I can find. If I can't find anything, I'll need something unique about your account that you remember - like the exact text of a unique habit, not "Exercise" - something unique like "Call Mary Smith on Friday"