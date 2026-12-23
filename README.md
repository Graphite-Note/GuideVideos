# GuideVideos

Short, silent videos for the [Graphite](https://github.com/Graphite-Note/Graphite) Guide. Each one shows one small thing, the same in a version for each device, and plays inside the Guide's lessons from this site.

## What is here

| File | What it is |
| --- | --- |
| `<topic>/<device>.mp4` | The clip: H.264, 30 frames a second, no sound track, at most 60 seconds and 2 MB |
| `<topic>/<device>.jpg` | Its first picture, shown before it plays |
| `<topic>/<device>.html` | Its page, which a lesson shows in a frame: the clip with the system's controls, no script, nothing from another site |
| `videos.json` | Every clip with its topic, device, title, length, size and the Graphite commit it was recorded on |

`<device>` is `iphone`, `ipad` or `mac`. A name never changes, so a lesson always shows the newest recording of its clip.

## How the clips are made

Nothing here is edited by hand. The scenes are in Graphite's repository (`Guide/Videos`), and `scripts/record-guide-videos.sh` plays each one in Graphite, in an iOS simulator, on a copy of the Guide's own notes, and records the screen. The blue dot shows where a finger touches. Every note, name and picture in the clips is made up for the Guide.

`scripts/guide-videos.py` makes the clip, its poster and its page from the recording. It keeps the clip that is here when the new recording shows the same, so only clips that changed are published again. `scripts/guide-videos.py stale` lists the clips recorded before the last change to what they show, and `scripts/guide-videos.py check` checks every clip, page and address.

## Licence

The recordings, their posters and their pages are under the [Creative Commons Attribution 4.0 International licence](LICENSE) (CC BY 4.0): use, change and share them, also commercially, with credit to Graphite and a link to <https://github.com/Graphite-Note/Graphite>. The app itself is under its own licence, in its repository.
