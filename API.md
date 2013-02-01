HabitRPG has a simple API for up-scoring and down-scoring third party Habits: `POST /users/:userId/tasks/:taskId/:direction`. This API is currently used in the [Chrome extension](https://chrome.google.com/webstore/detail/habitrpg/pidkmpibnnnhneohdgjclfdjpijggmjj), and you can use it wherever (eg, I'm using it in my [Pomodoro scripts](https://www.evernote.com/shard/s17/sh/9cd765e9-9b5e-44ff-a3e1-b46691c3f593/4ab39c1fca3fe6d54c831dfe6550bf5d)).

## Example

###Basic
`curl -X POST -H "Content-Type:application/json" https://habitrpg.com/users/baa7c2f0-1497-11e2-892e-0800200c9a66/tasks/health/down`

###Detailed
```shell
curl -X POST POST \
-H "Content-Type:application/json" \
https://habitrpg.com/users/baa7c2f0-1497-11e2-892e-0800200c9a66/tasks/mental/up \
--data "title=Anki&service=anki&icon=http://ankisrs.net/favicon.ico"
```

###My Pomodoro Script:
```shell
do shell script "curl -X POST -H 'Content-Type:application/json' https://habitrpg.com/users/baa7c2f0-1497-11e2-892e-0800200c9a66/tasks/productivity/up"
```

## How it works

 * POST to the URL `/users/:userId/tasks/:taskId/:direction`
   * `:userId` is your user-id
   * `:direction` is 'up' or 'down'
   * `:taskId` is a unique identifier for a task, which you make up, consisting of lowercase letters. Try to make it something common, like 'productivity' or 'fitness' - because other services may piggy-back off *your* task. For example, the Chrome extension down-scores a `productivity` task when you visit vice websites (reddit, 9gag, etc). However, Pomodoro up-scores `productivity` when you complete a task. So the two services share a single task to score your overall productivity. If the task doesn't yet exist, it is created the first time you POST to this URL.

 * Optional POST body parameters: `title`, `service`, `icon`. 
   * `title` will label the task if it hasn't already been labeled. First-come first-server here, and it's not all that important because the user can change it anyway. It defaults to the task id (eg, 'productivity')
   * `service` should be something to identify your service. Eg, 'pomodoro' or 'chrome-extension'. **TODO** Not yet implemented
   * `icon` - a URL to a favicon for your service. **TODO** not yet implemented

##TODO
 * Use authentication tokens to authorize user.
 * I'm still debating implementing the typical REST resources: ```user/:uid``` ```user/:uid/tasks``` ```user/:uid/tasks/:tid```. Will eventually need them for mobile; however, because death and task-scores are handled by in-game tokens, I don't want third-party services to offer "cheats" for the user.