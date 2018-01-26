# List of things to do before I'll call it "Decent"

## Low Priority:
**Settings Changes:** I likely need to build a more clever way to handle settings. They don't need to be rebuilt from the ground up, but they probably do need to be adjusted. The current hand-off method between the Settings and the Command Line is ugly. I should figure out if I'm okay with adding new settings on-the-fly, or if it would be far better to standardize the settings template (and perhaps clean up the settings actually required a bit).

**Enhanced File Deduplication:** Now that hash and visual deduplication work, consider checking metadata for larger files to try and cut down on copies of larger video files.

**Path Length Fix:** I have a fix in the works which should generally work, but it may be better to instead incrementally size down the maximum length of all inserted variables until the path fits within bounds. This might come out looking cleaner, and I think it's safe to assume things like subreddits won't be large enough to require reducing.