# Support

https://mapchecklist.app/support/

Need help with Map Checklist, or have feedback? Send us a note.

## Send a note

There's a human on the other end, so please be kind.

For a problem, say what you tried and what happened. Add your iPhone or iPad model and iOS version.

Include a place's name or address only if it helps explain the problem.

Have an idea? Give us all the details, and tell us how you'd use it.

[Email mapchecklistapp@gmail.com](mailto:mapchecklistapp@gmail.com?subject=Map%20Checklist%20note)

Thanks for helping us make Map Checklist better.

## Keep a copy of everything

In the app's Settings, Save a Copy puts all of your lists and places in one file, with your notes and what's done. Keep it anywhere you like.

To use it on any device with the app, choose Open File in Settings, or on the first screen of a new install. You see what's in the file before anything is saved. If a list is already there and differs, you choose: Keep mine, Use file, or Merge.

### What's in the file

You can read the file without the app. It's JSON text in UTF-8, and its name ends in `.pinlist`. It isn't the same as a [pin list file](https://mapchecklist.app/docs/make-a-list/), which holds one list and leaves out what's done.

- `format`: the string `map-checklist-full-copy`.
- `version`: the number `1`.
- `credits`: where places came from. The app writes this line and ignores it when it opens a file.
- `lists`: your lists, in the order of the side menu.
- `lists[].name`: the list's name.
- `lists[].color`: a number from 0 to 7, for the list's color.
- `lists[].places`: the places on the list. Each has `name`, `latitude`, `longitude`, `notes`, and `hidden`, as in a pin list file, and `done`.
- `done`: `true` or `false`.

The file doesn't hold your settings or your location. It can be up to 20 MiB.

Updated December 30, 2026.
