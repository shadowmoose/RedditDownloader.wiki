# List of things to do before I'll say it's in a decent state

## High Priority:

**Large-scale Refactor:** The current implementation of everything works pretty well, and has yet to critically fail. However, the main code loop needs to be split into a few more sane classes. It was great for a quick project, but now it's time to transform into a *real* project. After that's done, I need to reevaluate how Handlers are loaded - and how they return errors/success/etc. Additionally, the extra classes can probably be enhanced.

**Make Updater More "All-in-One":** The updater currently only updates the Handlers, which is great until the Handler format breaks compatibility with whatever main code you're running. Either standardize the main code (after refactoring) so that it'll "never" change, or more likely implement updating for the main code as well. Additionally, make the updater keep the relevant libs updated (since especially youtube-dl needs a lot of compatibility updates), & consider making the Updater at least auto-run the requirements bit by default.

**Settings Changes:** I need to build a more clever way to handle settings. They don't need to be rebuilt from the ground up, but they do need to be adjusted. The current hand-off method between the Settings and the Command Line is ugly, and the "Settings.get()" being able to trigger a save for non-default values may be downright *terrible*. I should figure out if I'm okay with adding new settings on-the-fly, or if it would be far better to standardize the settings template (and perhaps clean up the settings actually required a bit).

## Low Priority:

**Deduplicate Downloaded Files:** The program should generate a hash for every file it downloads, and compare that hash against anything else it pulls in. It can't preemptively catch duplicates, but it could be used in conjunction with the Manifest to prevent them in the future, and it'll save potentially a lot of disk space for some users.

**Respect the manifest:** The program needs to actually consult with the Manifest, unless specifically told not to. Opt-out is the expected behavior, where it'll skip every single RedditElement it's historically completed. Opt-out also allows for continuous updating of galleries and non-static content if the user so desires.