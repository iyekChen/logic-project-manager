# Logic Project Manager Changelog

## [Error Handling and Loading Fixes] - {PR_MERGE_DATE}

### 🐞 Fixes

- **Tracklist**: Fixed the list changing when saving a track number or role failed. It now stays as it was, Edit Info stays open, and the error is shown
- **Remove from Collection**: Fixed the project leaving the collection when removing it from the Tracklist failed
- **Put Back from Trash**: Fixed notes and lyrics showing as restored when the Notes / Lyrics folder couldn't be found. They're restored once the folder is available
- **Alternatives**: Fixed an unreadable project folder showing as an empty list. It now shows what went wrong, with Retry
- **Manage Tags**: Fixed a failed save closing the form and reporting success. The form now stays open with your input, and the error is shown
- **Collections**: Fixed a failed save closing the form and reporting success. The form now stays open with your input, and the error is shown
- **Manage External Bounce**: Fixed a failed save closing the form and reporting success. The form now stays open with your input, and the error is shown
- **Pin**: Fixed a failed save reporting success
- **Clean Up Removed Projects**: Fixed a failed clean up reporting success. It now shows the error and lists what was already cleaned up
- **Not This Project**: Fixed a failed save still moving the bounce to Unmatched Bounces
- **Bounces**: Fixed an unreadable project folder showing as No Bounces Found. It now shows what went wrong, with Retry
- **Edit Info**: Fixed the form staying open after a rename whose tags couldn't be moved, where saving again could overwrite the tags you just set
- **Collections**: Fixed tracks jumping from Unsorted into the Tracklist, and pinned collections jumping into Pinned, right after opening

## [Initial Version] - 2026-11-30

- Search, sort, group, and pin your Logic Pro projects, with Detail and Overview views and Stage, Genre, and Year filters
- Start with `#` in Search Projects to combine filters: name, stage, genre, collection, created date, key, BPM or BPM range, and time signature
- View each project's Alternatives with their window thumbnail, key, BPM, and time signature; open one in Logic Pro, set it as active, rename, duplicate, or move it to the Trash
- For a project saved in a folder, View Project Files lists its `.logicx` files (e.g. versions saved with Save As); the most recently saved one is used for key, BPM, and ⌘O
- Choose which Logic Pro opens your projects: Logic Pro or Logic Pro (Creator Studio)
- Play the latest bounce from Raycast, with pause, seek, and restart; playback keeps going after the Raycast window closes
- Gather bounces from each project, a Shared Bounces Folder matched by name, and external folders or files; Search Bounces finds any bounce across all your projects
- Edit Info: rename a project, set its stage, genres, and collections; duplicate a project
- Manage Tags: create, reorder, recolor, and delete stages, genres, and track roles, give them aliases to search by, and assign a stage or genre to many projects at once
- Markdown notes and lyrics in each project folder or a folder of your choice (e.g. an Obsidian vault), with templates supporting `{{title}}`, `{{date}}`, and `{{time}}` and custom date formats; edit them in Raycast, and changes from other editors show up right away
- Collections: arrange a tracklist, assign track roles, see a relative energy score from each track's latest bounce, and queue the Tracklist in your player as an `.m3u` playlist
- Export Data and Import Data back up your tags, collections, and other extension data to a `.json` file and restore them
- Picks up projects renamed or deleted in Finder, guards against mass deletion when a drive is unplugged, and restores tags and track data when a project is put back from the Trash within 30 days, or when a new project with the same name replaces it
