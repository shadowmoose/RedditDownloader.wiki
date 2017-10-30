# List of things to do before I'll call it "Decent"

## High Priority:

**Settings Changes:** I need to build a more clever way to handle settings. They don't need to be rebuilt from the ground up, but they do need to be adjusted. The current hand-off method between the Settings and the Command Line is ugly, and the "Settings.get()" being able to trigger a save for non-default values may be downright *terrible*. I should figure out if I'm okay with adding new settings on-the-fly, or if it would be far better to standardize the settings template (and perhaps clean up the settings actually required a bit).

## Low Priority:

**Enhanced File Deduplication:** Now that hash and visual deduplication work, consider checking metadata for larger files to try and cut down on copies of larger video files.

**Respect the manifest:** The program needs to actually consult with the Manifest, unless specifically told not to. Opt-out is the expected behavior, where it'll skip every single RedditElement it's historically completed. Opt-out also allows for continuous updating of galleries and non-static content if the user so desires.