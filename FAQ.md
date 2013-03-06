##What is habit tracking?
Habit tracking is keeping tabs on all your habits to help you improve. It is to life what calorie-counting is to diets (and calorie-counting falls under the habit-tracking umbrella). See [Trackers vs Lifehackers](http://blog.beeminder.com/trackhack/) for more information and website examples.

There are many habit-tracking apps, but HabitRPG takes a different spin: treating your goals and habits like a Role Playing Game (RPG). If you've played RPGs growing up, this app will make sense to you; otherwise, it may be overwhelming at first. Be sure to follow the tutorial when you first load the website. If it's still not your cup of tea, checkout [Trackers vs Lifehackers](http://blog.beeminder.com/trackhack/) for alternatives.

##How does it work?
See the [About page](https://habitrpg.com/splash.html)

##Browser Support
Everything except Internet Explorer. Derby doesn't currently support IE (see [this thread](https://github.com/codeparty/derby/issues/126)), though support is [eventually planned](https://github.com/codeparty/saddle). Use Chrome for best results.

##Should this task be a Habit, Daily, or Todo?
See [About](https://habitrpg.com/splash.html) on task type definitions, but think of it like this. 
 * Habits you track many times per day. Taking the stairs, eating candy, biting your nails, etc. They're sort of micro-tasks. They're also the dumping ground for 3rd-party tasks, created via API calls - for example, when you visit vice websites (Reddit, 9gag) while using the [Chrome extension](https://chrome.google.com/webstore/detail/habitrpg/pidkmpibnnnhneohdgjclfdjpijggmjj) - that's updated as a habit.
 * Dailies are things you track once or twice a day. Exercising, 1h Reading, Anki Session, etc. They reset at the end of each day, and must be completed each day. The confusion is usually between Dailies and Habits, and it usually goes like this: "Should I have a Daily called *1h Reading* (I want to read 1 hour each day), or a Habit called *1h Reading* that I up-score for every hour I read in a day?". My answer - Daily. If it's a decently difficult task that you want to become a good habit, make it a Daily - you're more likely to do it when it loses points at the end of each day than if it sits.
 * Todos are things you'll do once and only once. *Call Mom*, *Send eBay Package*, *Pay Doctor Bill*, etc. Pretty straight forward.

##What are tokens?
In the days of yore, arcade machines ran on tokens or quarters, and were known to gobble such nuggets with avaricious glee. HabitRPG has no wish to drain your pocket change, but those who use and appreciate it can support the project by turning real-world quarters into tokens, and using the tokens in turn to reroll your tasks, spruce up their character, and tame fearsome mounts to impress friend and foe alike!

##How do I reset?
Many people have requested the ability to start completely from scratch. This is highly discouraged because you'll lose historical data, which is useful for graphing your progress over time. However, some people find it useful in the beginning after playing with the app for a while - once they've become accustomed to how things work, they want to start playing "for real". To do this, make sure you're logged in and click the profile drop-down in the top-right corner, then click "Reset".

##How do I undo?
Undoing actions is not yet support, but is in the works. See [issue #6](https://github.com/lefnire/habitrpg/issues/6)
  
##How do I heal?
After you play for a while you unlock the Item Store from which you can buy health potions. Also, HP resets upon leveling up (of course!).

##How do I customize a task's value?
Some tasks are more valuable to you than others. Finishing your research paper, for example, should be worth more points than flossing your teeth. Instead of customizing value upon task-creation, HabitRPG calculates a task's value automatically over time. The longer something sits without being completed (Dailies and Todos), the more valuable it becomes; and the more frequently you complete Dailies, the less valuable they become. Trust in the system's machine-learning of task-values.

If you *absolutely* must customize a task's value, there's a "difficulty" setting under the Advanced section of task-editing.
  
##All my tasks are red, I'm dying too fast
Good! Your red tasks provide the most incentive. The worse you are at a task, the more valuable it becomes in Exp & GP, which will push you to focus on the harder tasks. However, if you *really* need a bail-out, you can "Re-Roll" from the item store, which resets all your tasks to a clean slate. You have to use your quarters, which will prevent you from re-rolling frequently.

Again, try as hard as you can to avoid using re-roll. The point of red tasks is to push you to try harder.

##I'm going on vacation, how can I disable my Dailies?
Dailies have a "Repeat" field, which specifies which week days this item is due. When you on go vacation, just set each Daily's repeats such that they aren't due on any week days at all. [See this screenshot](https://www.evernote.com/shard/s17/sh/e362a4ec-97aa-4c35-8a09-74dc5c16a0fe/a9e895c1f93f4398c56eedef0e58c6fe/res/a44859e5-726e-4e1f-817a-d4f37adbc6f9/skitch.png?resizeSmall&width=832). As for Todos, they will still gain value but they won't hurt you.

##What algorithms are used?
See [algorithms page](https://github.com/lefnire/habitrpg/wiki/Algorithms).

##BrowserQuest Art
We're currently using the pixel art from [Mozilla BrowserQuest](https://github.com/mozilla/BrowserQuest). Some have been opposed because they've played BQ themselves, and don't like design recycling, but here's my reasoning:

It is licensed under CC-BY-SA 3.0 (so we can use it). Fortunately for us (but sadly for Mozilla), BQ is mothballed. That has two implications. First, only those in-the-know will recognize it - which is mostly developers & designers who have been keeping abreast HTML5's progress. Second, it's absolutely superb in design and nostalgia - it does an excellent job of bringing back SNES, and it would be a shame to see it go to waste. Also, it's free, and will get pretty far before we need to start customizing.

##How can I get involved?
Contribute to the GitHub repo and get a slice of the pie! See [Business Model](https://github.com/lefnire/habitrpg/wiki/Business-Model), and contact me if you're interested.