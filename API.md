# DEPRECATED:
This document is out-dated, please see https://beta.habitrpg.com/static/api instead. We need to gut most of it, and move what's still useful into https://github.com/HabitRPG/habitrpg/blob/develop/views/static/api.jade

##Two API Types
HabitRPG's API is meant for two different audiences: (1) extensions & scripts, and (2) full-fledged applications. Extensions & scripts can utilize Habit's up/down scoring for individual tasks. An example of this in action is the [Chrome Extension](https://chrome.google.com/webstore/detail/habitrpg/pidkmpibnnnhneohdgjclfdjpijggmjj?hl=en-US), which up-scores you for visiting productive websites, and down-scores you for visiting procrastination websites. Other examples currently in use are Pomodoro, Anki, and Github scripts - which up-score you for good behavior and downscore you for bad behavior - [see the list](https://github.com/lefnire/habitrpg/wiki/Add-ons-and-Extensions). The second API consumer is for full-fledge applications, which need read / write access to the entire user document. An example of this would be an iPhone App or Desktop application.

##Extensions / Scripts
HabitRPG has a simple API for up-scoring and down-scoring third party Habits: `POST /api/v2/user/tasks/{id}/{direction}` (headers `x-api-user` & `x-api-key` required). 

####Example

`curl -X POST -H "x-api-key: YOUR_API_TOKEN" -H "x-api-user: YOUR_USER_ID" https://beta.habitrpg.com/api/v2/user/tasks/productivity/up`
 
Note: You may need to add `--compressed -H "Content-Type:application/json"` to your curl if you get errors.

 * POST to the URL `/api/v2/user/tasks/{id}/{direction}`
   * `{direction}` is 'up' or 'down'
   * `{id}` is a unique identifier for a task, which you make up, consisting of lowercase letters. Try to make it something common, like 'productivity' or 'fitness' - because other services may piggy-back off *your* task. For example, the Chrome extension down-scores a `productivity` task when you visit vice websites (reddit, 9gag, etc). However, Pomodoro up-scores `productivity` when you complete a task. So the two services share a single task to score your overall productivity. If the task doesn't yet exist, it is created the first time you POST to this URL.
   *  `apiToken` (POST body) *required*

##Full API
All API requests should be prefaced by `https://habitrpg.com`. Every authenticated request should include two headers. Your api key (`x-api-key`) and your user id (`x-api-user`). Do not include `{}` braces in your header (`-H 'x-api-user: a94b6d9d-6b64-43ae-856c-2c3f211bd426'`)
