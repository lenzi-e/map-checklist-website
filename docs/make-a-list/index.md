# Make a list

https://mapchecklist.app/docs/make-a-list/

Instructions to create your own pin list file to open in the app.

Rather have an AI chat write it? Copy this prompt to get started.

```text
Help me make a list of places for the Map Checklist app.

First, ask me one question: what list do I want, and what should you look for? I might name places, or give a kind of place, where, and what I like or want to skip. Offer ideas like "New Orleans in 3 days", "Coffee shops near my new place", or "Saturday hikes near home". Wait for my answer.

Then use the places I name, or pick them yourself. Ask me something else only if you can't tell where.

Make the file by the rules at https://mapchecklist.app/docs/make-a-list/ and send it to me as a .pinlist file. Follow the rules under For an AI chat on that page too. If you can't open the page, tell me instead of guessing. When I open the file, the app lets me keep it as a new list or add its places to a list I already have, so don't ask me which.
```

## Open the file

Open the file in Map Checklist. Add List keeps it as a new list, or adds its places to a list you already have. Editing the file and opening it again makes another new list.

The app does not upload the file. The list stays on the device that opens it.

## Notes

Notes are a short reminder for the visit, like "Go early. The small lot fills up by 9."

## Example

[Coastal walks.pinlist](https://mapchecklist.app/pin-list/coastal-walks.pinlist)

```json
{
  "format": "map-checklist-pin-list",
  "version": 1,
  "name": "Coastal walks",
  "places": [
    {
      "name": "Rialto Beach",
      "latitude": 47.9212,
      "longitude": -124.638,
      "notes": "Check the tide.",
      "hidden": false
    },
    {
      "name": "Ruby Beach",
      "latitude": 47.7097,
      "longitude": -124.414,
      "notes": "",
      "hidden": true
    }
  ]
}
```

## File

| Key | Value |
| --- | --- |
| format | `map-checklist-pin-list` |
| version | `1` |
| Encoding | UTF-8 JSON. A text editor can open it. |
| Size | At most 2 MiB |
| Extension | `.pinlist` |
| MIME type | `application/vnd.map-checklist.pin-list+json` |
| UTI | `com.erickson.map-checklist.pin-list` |

## Fields

| Field | Type | Required | Rule |
| --- | --- | --- | --- |
| `format` | string | yes | The string `map-checklist-pin-list`. |
| `version` | number | yes | The number `1`. A higher number is refused so an older app does not drop fields it does not know. |
| `name` | string | yes | Text. Trimmed. Empty is refused. At most 200 characters. |
| `credits` | string | no | Where places came from. The app writes this line when it shares a list, and ignores it when it opens one. |
| `places` | array | yes | It may be empty. At most 2000 places. |
| `places[].name` | string | yes | Text. Trimmed. Empty is refused. At most 200 characters. |
| `places[].latitude` | number | yes | From -90 to 90, not a string. |
| `places[].longitude` | number | yes | From -180 to 180, not a string. |
| `places[].notes` | string | no | Omit it, or use `""`, for no notes. |
| `places[].hidden` | boolean | no | `true` or `false`. Omit it for visible on the map. |

## Not in the file

Every place starts as to do. The file can't mark a place done. When a file adds two or more places, the app asks which ones you've already been to.

The app picks the list color, and where the list goes among your other lists.

The app ignores anything else you add, like a `status` or an id.

## For an AI chat

These rules are for the chat that writes the file.

- Name the list for what is on it, like "New Orleans in 3 days". A file of one place takes that place's name.
- Use a real place that exists now, at its own coordinates, not the center of the town.
- Look up each place and its coordinates. Do not write them from memory.
- Leave a place out when you are not sure of the spot, and say which one.
- Send one `.pinlist` file, not only text in the chat.

### Notes from an AI chat

- Say why this one is worth the visit, in one or two sentences, like a friend who has been there. Be specific: what to order, the view, when to go.
- Leave out the list name, the place name, the kind of place, and the address, unless the person asks for them.
- On "Lisbon in 3 days", "A must-see stop on your Lisbon trip." is not a note. "Go for the custard tarts, still warm at the counter. The line out front is for takeout." is.

## When the app refuses the file

One problem refuses the whole file, and nothing from it is saved.

| The app says | Why |
| --- | --- |
| This file isn't a pin list. | Not this format, not JSON, places is not an array, or version is not the number 1 and is not a higher number. |
| This list needs a newer Map Checklist. | `version` is a number above 1. |
| This list needs a name. | The list name is missing or blank. |
| This list's name is too long. | The list name is longer than 200 characters. |
| This list has too many places. | More than 2000 places. |
| A place needs a name and a spot on the map. | A place is missing a name or a spot, or a field has the wrong type. |
| A place name is too long. | A place name is longer than 200 characters. |
| This list has the same place twice. | Two places have the same name at the same latitude and longitude. Capital letters, and spaces before or after a name, make no difference. Places in one building can share a spot when their names differ. |
| This file is too large to be a pin list. | The file is over 2 MiB. |
| Couldn't open this list. | The file could not be read. |

## Stuck?

- **Got text, not a file?** Reply: Please send that as a .pinlist file.
- **No Map Checklist in Share?** Tap More, or save it to Files and open it there.
- **The app refused it?** Tell the chat what the app said.
- **A spot looks wrong?** Tap the place on the pin list, then Change Location.
- **On a computer?** AirDrop the file to your iPhone or iPad.

[Join the beta](https://testflight.apple.com/join/kmA9HKqn)
