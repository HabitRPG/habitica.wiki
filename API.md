##Two API Types
HabitRPG's API is meant for two different audiences: (1) extensions & scripts, and (2) full-fledged applications. Extensions / scripts can utilize Habit's up/down scoring for individual tasks. An example of this in action is the [Chrome Extension](https://chrome.google.com/webstore/detail/habitrpg/pidkmpibnnnhneohdgjclfdjpijggmjj?hl=en-US), which up-scores you for visiting productive websites, and down-scores you for visiting procrastination websites. Other examples currently in use are Pomodoro, Anki, and Github scripts - which up-score you for good behavior and downscore you for bad behavior. The second API consumer is for full-fledge applications, which need read / write access to the entire user document. An example of this would be an iPhone App or Desktop application.

##Extensions / Scripts
HabitRPG has a simple API for up-scoring and down-scoring third party Habits: `POST /v1/users/:userId/tasks/:taskId/:direction` (`apiToken` required). This API is currently used in the [Chrome extension](https://chrome.google.com/webstore/detail/habitrpg/pidkmpibnnnhneohdgjclfdjpijggmjj), and you can use it wherever (eg, see my Pomodoro setup below).

### Example

####Basic
`curl -X POST -H "Content-Type:application/json" -d '{"apiToken":"{TOKEN}"}' localhost:3000/v1/users/{UID}/tasks/productivity/up`

Note, {UID} and {TOKEN} are obtained from the user -> settings dialog.

####Detailed
```shell
curl -X POST POST \
-H "Content-Type:application/json" \
https://habitrpg.com/v1/users/baa7c2f0-1497-11e2-892e-0800200c9a66/tasks/mental/up \
-d '{"apiToken":"{TOKEN}", "title":"Anki", "service":"anki", "icon":"http://ankisrs.net/favicon.ico"}'
```
Warning, the additional parameters aren't yet used, but are planned.
####Eg, my pomodoro script:
```shell
do shell script "curl -X POST -H 'Content-Type:application/json' https://habitrpg.com/v1/users/.../tasks/productivity/up -d '{\\"apiToken\\":\\"...\\"}"
```

#### How it works

 * POST to the URL `/v1/users/:userId/tasks/:taskId/:direction`
   * `:userId` is your user-id
   * `:direction` is 'up' or 'down'
   * `:taskId` is a unique identifier for a task, which you make up, consisting of lowercase letters. Try to make it something common, like 'productivity' or 'fitness' - because other services may piggy-back off *your* task. For example, the Chrome extension down-scores a `productivity` task when you visit vice websites (reddit, 9gag, etc). However, Pomodoro up-scores `productivity` when you complete a task. So the two services share a single task to score your overall productivity. If the task doesn't yet exist, it is created the first time you POST to this URL.
   *  `apiToken` (POST body) *required*

 * Optional POST body parameters: `title`, `service`, `icon`. 
   * `title` will label the task if it hasn't already been labeled. First-come first-server here, and it's not all that important because the user can change it anyway. It defaults to the task id (eg, 'productivity')
   * `service` should be something to identify your service. Eg, 'pomodoro' or 'chrome-extension'. **TODO** Not yet implemented
   * `icon` - a URL to a favicon for your service. **TODO** not yet implemented

##Full API
All API requests should be prefaced by `https://habitrpg.com`. Every authenticated request should include two headers. Your api key (`x-api-key`) and your user id (`x-api-user`).
For example:
```
curl --compressed -H "Content-Type:application/json" \
  -H 'x-api-user: {user id}' \
  -H 'x-api-key: {api token}' \
  https://habitrpg.com/api/v1/user
```

Keep in mind, everything at habitrpg is in real-time. The API is no exception. Open up a browser at https://habitrpg.com – now execute the following curl command to create a new todo.

```
curl -X POST --compressed -H "Content-Type:application/json" \
  -H 'x-api-user: {user id}' \
  -H 'x-api-key: {api token}' \
  -d '{"text":"from the api!","type":"todo"}' \
  https://habitrpg.com/api/v1/user/task
```

You'll see it show up in your browser immediately!

Example response from above:
```
{
    "text": "from the api!",
    "type": "todo",
    "completed": false,
    "id": "7f4814d8-7a46-4eaa-a024-5f0b70178d05"
}
```
### GET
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

### POST
* /api/v1/user/task - (create new task)
    * `x-api-user: uid`
    * `x-api-key: api token`
    * `type: habit | daily | todo | reward` (required)
    * `text: This is an example title` (required)
    * `completed: false`
    * `value: 0`
    * `note: This is just a simple note`

### PUT
* /api/v1/user/task/:id - (update task)
    * update text
    * `x-api-user: uid`
    * `x-api-key: api token`



#### Note, this is all subject to change. The API is not perfect, and should be used with caution. Please let us know if you have any issues.