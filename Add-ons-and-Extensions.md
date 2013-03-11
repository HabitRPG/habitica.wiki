##[Chrome Extension](https://chrome.google.com/webstore/detail/habitrpg/pidkmpibnnnhneohdgjclfdjpijggmjj)
Monitors your browsing habits to divvy points to your HabitRPG character.
Think Stayfocusd for HabitRPG (http://habitrpg.com). 

Lose HP for lingering on bad websites, gain Exp and GP for hanging out on good websites. Set the hours and days of the week you want to be productive and integrate your browsing habits with HabitRPG to improve your overall productivity. 

To use, enter your HabitRPG User ID and API Token in the options page (User -> Settings, see the screenshot). Hit me up with suggestions 

##Pomodoro
I use Ugo Landini's Pomodoro, which allows start / stop custom scripts:
```shell
do shell script "curl -X POST -H 'Content-Type:application/json' https://habitrpg.com/v1/users/.../tasks/productivity/up -d '{\\"apiToken\\":\\"...\\"}"
```

##[Anki](https://github.com/Pherr/HabitRPG-Anki-Addon)
A HabitRPG addon for Anki.

##[HabitRPG Mobile](https://github.com/HabitRPG/habitrpg-mobile)
HabitRPG mobile application under development. Angular + PhoneGap

##[habitrpg-ncurses](https://github.com/arscan/habitrpg-ncurses)
node + ncurses interface for habitRPG.

This is set up to meet my general task workflow and my preferences. Todo lists are simple enought that I feel like investing time into making something that works exactly how I want it to work is worthwhile. Plus I felt like learning ncurses. At this point, attempt to use at your own risk.

Apparently the ncurses binding doesn't seem to work properly when loaded from npm. Grabbing the master branch from https://github.com/mscdex/node-ncurses works for me.

##[pyhabit](https://github.com/elssar/pyhabit)
Python command line app for HabitRPG (http://habitrpg.com)

##[PHP API](http://github.com/ruddfawcett/HabitRPG_PHP)
A PHP class for the HabitRPG API. Will be expanded when more features become available in the API.

##Suggest an Add-on / Extension
[Email me](mailto:tylerrenelle@gmail.com) to have something listed here