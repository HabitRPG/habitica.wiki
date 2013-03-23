## Warning: Please don't translate anything yet. This guide is just for future reference. We need to lock down some things first.

Hello.

You're here because you want to translate something on HabitRPG.

Here's how to help:

1. Fork the repository to your github and clone it `git clone git@github.com:yourusername/habitrpg.git`
2. `cd habitrpg` and `git remote add upstream git@github.com:lefnire/habitrpg.git`
3. Create a new `develop` branch: `git checkout -b develop`
4. `git pull upstream develop`
5. Checkout a new branch: `get checkout -b translations`
6. Create a new folder under `locales/` with the two letter language code that you plan to translate. For the purposes of this demo, I'll use `he` (hebrew).
7. Copy the `locales/en/app.json` to your new `locales/he` folder. `cp locales/en/app.json locales/he/app.json`
8. Now, go ahead and translate everything in `locales/he/app.json` – left of the colon (`:`) staying english, the right side being your language (hebrew).
9. Edit `src/app/i18n.coffee` and add a pluralization for your language

```coffeescript
i18n.plurals.add 'he', (n) -> n
```

10. Edit `src/app/index.coffee` and look for the line `i18n.localize app`. Add your language (`he`) to the array at `availableLocales: ['en', 'he']`.
11. `git add .`
12. `git commit -m "Hebrew Translations"`
13. `git push origin translations`
14. Send a pull request on github to `lefire:develop`

That should be it for now. Please try to keep your translations up to date.