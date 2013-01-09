This is a discussion place for algorithms used behind the scenes. Ideally this application would have been built on [Roar Engine](http://www.roarengine.com/), but too late.

#TNL

Firstly, a discussion for what algorithm should be used to determine "Till Next Level" (TNL). The current algo is [Tibia's Formula](http://tibia.wikia.com/wiki/Formula). This gets really steep over time, so I think the best bet would be a simple linear algo ```lvl*100```.

Also, users currently gain 1 point (modified by task difficulty) at a time, so TNL is divided by 5 to accomodate. Rather than having ```TNL=20, expGain=1``` for example, I need to remove the /5 and multiply expGain by 10 -- so it looks like a typical RPG setup: ```TNL=100, expGain=10```.

So my tasks are: replace the current algorithm (Tibia) with standard linear growth, then remove the ```TNL/5``` and instead set ```expGain*10```. Then I'll close this ticket.

If anyone has objections or wants to suggest a different algorithm setup, here's a [JSFiddle for algo comparisons](http://jsfiddle.net/lefnire/CAEYf/16/), and a great discussion on [leveling algorithms](http://gamedev.stackexchange.com/questions/13638/algorithm-for-dynamically-calculating-a-level-based-on-experience-points)

#Habit Adjustments

See scoring.coffee, and specifically [taskDeltFormula](https://github.com/lefnire/habitrpg/blob/b85c22748861b1ba0c6a445749c3223abb78f6d4/src/app/scoring.coffee#L81) for the math used to see task value adjustments over time. If you have any objections to that formula, hit me up.