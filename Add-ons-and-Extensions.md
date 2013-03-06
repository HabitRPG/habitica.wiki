##[Chrome Extension](https://chrome.google.com/webstore/detail/habitrpg/pidkmpibnnnhneohdgjclfdjpijggmjj)
Monitors your browsing habits to divvy points to your HabitRPG character.
Think Stayfocusd for HabitRPG (http://habitrpg.com). 

Lose HP for lingering on bad websites, gain Exp and GP for hanging out on good websites. Set the hours and days of the week you want to be productive and integrate your browsing habits with HabitRPG to improve your overall productivity. 

To use, enter your HabitRPG User ID and API Token in the options page (User -> Settings, see the screenshot). Hit me up with suggestions 

##Script Tips
###Pomodoro
I use Ugo Landini's Pomodoro, which allows start / stop custom scripts:
```shell
do shell script "curl -X POST -H 'Content-Type:application/json' https://habitrpg.com/v1/users/.../tasks/productivity/up -d '{\\"apiToken\\":\\"...\\"}"
```

###[Anki](https://github.com/Pherr/HabitRPG-Anki-Addon)

###Python Script

###[PHP API](http://github.com/ruddfawcett/HabitRPG_PHP)


##Suggest an Add-on / Extension
[Email me](mailto:tylerrenelle@gmail.com) to have something listed here