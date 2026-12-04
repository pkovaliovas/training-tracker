# Start here — Training Tracker 1.0.0

Created by **pkovaliovas**. Freeware for personal and internal business use;
see [LICENSE.txt](LICENSE.txt). Third-party notices remain applicable.

## Open the tracker

Extract the complete release ZIP into a new local folder. Double-click **Training Tracker.exe** in the extracted top folder. Keep **App** and **Docs** beside this launcher; App contains the supplied runtime and application. The app runs locally on Windows x64 with the supplied Electron runtime. No installation, account or network connection is needed for tracking or pictures.

Choose **Create new folder** for fresh data, or **Open folder** for a compatible existing working folder. Keep the data folder separate from the app and outside an actively synchronized folder while in use. The app remembers the last successfully chosen folder and reopens it on later launches. Choose a folder when none is available. Missing, locked or unsupported locations produce a prompt rather than an empty replacement. Folder controls are in **Settings → Data folder** while data is open.

If the app identifies an older data format, use its **Copy & upgrade** option with the complete closed source folder and a new empty separate destination. Keep the original and a backup. Do not use two app copies against one working folder.

Compatible folder upgrades preserve custom exercises, workout definitions, results and saved pictures. Fresh folders begin with 147 exercises.

## Your focused screens

- **Calendar:** click a day to add a workout or event. Open an entry to edit, remove, move or duplicate it. Arrow keys, Home/End and Page Up/Page Down navigate days. Counters use recorded completed activity; future plans are separate.
- **Workouts → New workout / Saved workouts:** create or edit reusable plans. Use the temporary picker to combine equipment, type, position and hold/moving filters. Dumbbells includes Dumbbells + Bench entries; selecting both requires both.
- **Exercises → Library / My exercises:** browse the 147 bundled variants or create your own. Open a name or picture for details and enlargement. Save an exercise before attaching your local pictures. You supply pictures for manually created exercises.
- **Training:** start a calendar workout or resume saved training. Record actual sets, use hold/rest timers, inspect previous performance, then finish or end early. Recorded results belong to this dated training. Pause a running hold before leaving it.
- **Progress & history:** choose Training history, Exercise progress or Goals. Compare the same recorded measurement variant and review saved targets. Open an earlier session or choose **Edit this training** to correct that occurrence's content/results.
- **Events:** choose New event, Saved events or Event types. Plans do not count as completed events. Marking an overdue plan done defaults to today with an editable performed date and retains its original planned day.
- **Settings:** open/create a folder, save presentation/rest preferences, or read backup/recovery help.

Editing a reusable workout or library exercise affects later use. Earlier scheduled and recorded training keeps its saved exercise definitions, targets and picture version. Explicit **Edit this training** affects only the selected occurrence. Removing saved results explains its progress effect before saving.

**Duplicate** keeps the original and creates an unfinished copy of its current plan with no results, notes, completion, timer or live draft. **Move** retains one entry and its data. Completed entries and started training with recorded sets can move only to today or the past; use Duplicate for a clean future repeat. Resolve live input/timer state before a move that would clear it.

Save or explicitly cancel an editor before changing folders or exiting. Navigation can keep an unfinished workout for **Resume unfinished workout**. If a saved result needs confirmation, use the visible **Refresh** control before retrying or making further edits. The separate unfinished-input export is a rescue file, not a complete backup.

## Back up the complete data folder

1. Save your changes and fully **Exit** Training Tracker. Close any other copy using the same data folder.
2. Copy or ZIP the **entire data folder**, including `tracker.sqlite3`, its picture assets and every supporting file/subfolder. Do not copy only the database, and do not delete companion files to force a backup/open.
3. Keep a compatible app ZIP with the backup and store another copy away from the working PC. Leave your working original and only backup intact.

## Restore into a separate location

1. With the app fully closed, extract/copy the complete backup into a **new separate local folder**. Keep the backup untouched.
2. Launch the compatible app and explicitly use **Settings → Data folder → Open folder** to select that restored copy. Automatic reopening may still choose the previously used location until you select the restore.
3. Review the expected dates, training results, events, goals, preferences and attached pictures. Close and reopen it once before relying on the restored copy.
4. If the app reports a recovery issue, preserve the source and use **Prepare recovery copy**. For a folder in an older data format, recover a separate clean copy with a compatible app first, then use Copy & upgrade here. Do not overwrite your original or only backup.

Follow the backup and restore steps for your own data. No demonstration records are included in the application download.

## Pictures, compatibility and support files

The catalog has 147 exercise variants with local reference pictures. Some pictures are simplified illustrations and may not show every technique detail. The Bench-supported split squat references have limited rear-foot and far-dumbbell visibility. Pictures are references, not individual coaching.

Picture sources and licences are retained in `App/resources/app/illustrations/CATALOG-REFERENCES.json` and adjacent notices. See [Credits and notices](CREDITS.md). Custom pictures remain your responsibility.

This portable Windows x64 release includes its runtime. It is unsigned, so Windows may display a publisher warning. No personal records or remembered-folder preference are included in the release.
