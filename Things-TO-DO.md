# List of things to do before I'll call it "Decent"

## High Priority:

**Large-scale Refactor:** The refactor is underway, and mostly completed. Stay tuned.

**Make Updater More "All-in-One":** The updater now keeps things mostly up-to-date, but it can still be made much better.

**Settings Changes:** I need to build a more clever way to handle settings. They don't need to be rebuilt from the ground up, but they do need to be adjusted. The current hand-off method between the Settings and the Command Line is ugly, and the "Settings.get()" being able to trigger a save for non-default values may be downright *terrible*. I should figure out if I'm okay with adding new settings on-the-fly, or if it would be far better to standardize the settings template (and perhaps clean up the settings actually required a bit).

## Low Priority:

**Deduplicate Downloaded Files:** The program should generate a hash for every file it downloads, and compare that hash against anything else it pulls in. It can't preemptively catch duplicates, but it could be used in conjunction with the Manifest to prevent them in the future, and it'll save potentially a lot of disk space for some users. [Maybe something a bit](https://blog.iconfinder.com/detecting-duplicate-images-using-python-cb240b05a3b6) [more fun?](http://www.hackerfactor.com/blog/index.php?/archives/529-Kind-of-Like-That.html)

**Respect the manifest:** The program needs to actually consult with the Manifest, unless specifically told not to. Opt-out is the expected behavior, where it'll skip every single RedditElement it's historically completed. Opt-out also allows for continuous updating of galleries and non-static content if the user so desires.