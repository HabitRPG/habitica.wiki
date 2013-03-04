All API requests should be prefaced by `https://habitrpg.com`. Every authenticated request should include two headers. Your api key (`x-api-key`) and your user id (`x-api-user`).
For example:
```
curl --compressed -H "Content-Type:application/json" \
  -H 'x-api-user: uid' \
  -H 'x-api-key: apiToken' \
  https://habitrpg.com/api/v1/user
```

Keep in mind, everything in habitrpg is real-time. Open up a browser at https://habitrpg.com – now execute the following curl command to create a new todo.

```
curl -X POST --compressed -H "Content-Type:application/json" \
  -H 'x-api-user: uid' \
  -H 'x-api-key: apiToken' \
  -d '{"text":"from the api!","type":"todo"}' \
  https://habitrpg.com/api/v1/user/task
```

You'll see it show up immediately in your browser!

## GET
* /api/v1/user - (get user status)
    * `x-api-user: uid`
    * `x-api-key: api token`
* /api/v1/user/tasks
    * `x-api-user: uid`
    * `x-api-key: api token`
    * `type: habit | daily | todo | reward` (optional)
* /api/v1/user/task/:id - (get task)
    * `x-api-user: uid`
    * `x-api-key: api token`

## POST
* /api/v1/user/task - (create new task)
    * `x-api-user: uid`
    * `x-api-key: api token`
    * `type: habit | daily | todo | reward` (required)
    * `title: title` (required)
    * `text: text` (required)
    * `value: value`
    * `note: note`

## PUT
* /api/v1/user/task/:id - (update task)
    * update title or text
    * `x-api-user: uid`
    * `x-api-key: api token`



### Note, this is all subject to change. The API is not perfect, and should be used with caution. Please let us know if you have any issues.

## Deprecated (use the new API above)

HabitRPG has a simple API for up-scoring and down-scoring third party Habits: `POST /v1/users/:userId/tasks/:taskId/:direction` (`apiToken` required). This API is currently used in the [Chrome extension](https://chrome.google.com/webstore/detail/habitrpg/pidkmpibnnnhneohdgjclfdjpijggmjj), and you can use it wherever (eg, see my Pomodoro setup below).

## Example

###Basic
`curl -X POST -H "Content-Type:application/json" -d '{"apiToken":"{TOKEN}"}' localhost:3000/v1/users/{UID}/tasks/productivity/up`

Note, {UID} and {TOKEN} are obtained from the user -> settings dialog.

###Detailed
```shell
curl -X POST POST \
-H "Content-Type:application/json" \
https://habitrpg.com/v1/users/baa7c2f0-1497-11e2-892e-0800200c9a66/tasks/mental/up \
-d '{"apiToken":"{TOKEN}", "title":"Anki", "service":"anki", "icon":"http://ankisrs.net/favicon.ico"}'
```
Warning, the additional parameters aren't yet used, but are planned.
###My Pomodoro Script:
```shell
do shell script "curl -X POST -H 'Content-Type:application/json' https://habitrpg.com/v1/users/.../tasks/productivity/up -d '{\\"apiToken\\":\\"...\\"}"
```

## How it works

 * POST to the URL `/v1/users/:userId/tasks/:taskId/:direction`
   * `:userId` is your user-id
   * `:direction` is 'up' or 'down'
   * `:taskId` is a unique identifier for a task, which you make up, consisting of lowercase letters. Try to make it something common, like 'productivity' or 'fitness' - because other services may piggy-back off *your* task. For example, the Chrome extension down-scores a `productivity` task when you visit vice websites (reddit, 9gag, etc). However, Pomodoro up-scores `productivity` when you complete a task. So the two services share a single task to score your overall productivity. If the task doesn't yet exist, it is created the first time you POST to this URL.
   *  `apiToken` (POST body) *required*

 * Optional POST body parameters: `title`, `service`, `icon`. 
   * `title` will label the task if it hasn't already been labeled. First-come first-server here, and it's not all that important because the user can change it anyway. It defaults to the task id (eg, 'productivity')
   * `service` should be something to identify your service. Eg, 'pomodoro' or 'chrome-extension'. **TODO** Not yet implemented
   * `icon` - a URL to a favicon for your service. **TODO** not yet implemented