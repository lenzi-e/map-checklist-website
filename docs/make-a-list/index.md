# Make a list

https://mapchecklist.app/docs/make-a-list/

Write one pin list file, then open it in Map Checklist.

This page is the reference for that file. You can write one by hand from it alone.

Rather have an AI chat write it? [See the steps](https://mapchecklist.app/docs/make-a-list/#ai-chat).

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

Open the file in Map Checklist. Add List keeps it as a new list, or adds its places to a list you already have. Editing the file and opening it again makes another new list.

The app does not upload the file. The list stays on the device that opens it.

## Write the file

The checklist for a model or a person writing the file.

1. Output one JSON object that follows every rule on this page.
2. Name the list for what is on it, like "New Orleans in 3 days". A file of one place takes that place's name.
3. Use real coordinates. Leave a place out when you are not sure of the spot, and say which one.
4. List each place once.
5. Write notes by the rules under [Notes](https://mapchecklist.app/docs/make-a-list/#notes). A note never repeats the list name or what the list is for.
6. Omit `status`. Every place starts as to do.
7. Omit `hidden` unless that place should stay off the map.
8. Hand over one `.pinlist` file, not only text in the chat.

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

## Fields

| Field | Type | Required | Rule |
| --- | --- | --- | --- |
| `format` | string | yes | The string `map-checklist-pin-list`. |
| `version` | number | yes | The number `1`. A higher number is refused so an older app does not drop fields it does not know. |
| `name` | string | yes | Text. Trimmed. Empty is refused. At most 200 characters. |
| `places` | array | yes | It may be empty. At most 2000 places. |
| `places[].name` | string | yes | Text. Trimmed. Empty is refused. At most 200 characters. |
| `places[].latitude` | number | yes | From -90 to 90, not a string. |
| `places[].longitude` | number | yes | From -180 to 180, not a string. |
| `places[].notes` | string | no | Omit it, or use `""`, for no notes. |
| `places[].hidden` | boolean | no | `true` or `false`. Omit it for visible on the map. |

## Notes

Notes are a short reminder for the visit. They show on the place and on the pin list.

Write the fact you would want in front of you there: which lot, the tide, what to order. One or two sentences, the way a friend who has been there would say it.

The person already knows the list name and why they made it, so a note does not repeat them. On "Lisbon in 3 days", "A must-see stop on your Lisbon trip." is not a note. "Sit inside. The line out front is for takeout." is. Skip praise like must-see or hidden gem.

Leave notes out when there is nothing to remember. A description of the place, its history, or its address is not a note.

## Coordinates

Use a real place that exists now, at its own coordinates, not the center of the town. If you are not sure of the spot, say so and leave that place out.

## Not in the file

The file does not hold ids, the list color, where the list sits among other lists, or whether a place is to do or done. The device that keeps the copy chooses those. Omit status. Every place starts as to do. A status in the file is ignored.

Unknown keys are ignored. A wrong type, a missing required field, or the same place twice refuses the whole file. The same place is the same name, ignoring case and outer spaces, at the same latitude and longitude. Places in one building can share a spot when their names differ. Nothing from that file is saved.

The app shows places by name. Order in the file is not the order on screen.

## When the app refuses the file

| The app says | Why |
| --- | --- |
| This file isn't a pin list. | Not this format, not JSON, places is not an array, or version is not the number 1 and is not a higher number. |
| This list needs a newer Map Checklist. | `version` is a number above 1. |
| This list needs a name. | The list name is missing or blank. |
| This list's name is too long. | The list name is longer than 200 characters. |
| This list has too many places. | More than 2000 places. |
| A place needs a name and a spot on the map. | A place is missing a name or a spot, or a field has the wrong type. |
| A place name is too long. | A place name is longer than 200 characters. |
| This list has the same place twice. | Two places have the same name at the same latitude and longitude. |
| This file is too large to be a pin list. | The file is over 2 MiB. |
| Couldn't open this list. | The file could not be read. |

## Make a list with an AI chat

An AI chat can write a list for you.

1. In Map Checklist, tap the plus beside Lists, then Copy Prompt.
2. Paste it into ChatGPT, Claude, or Gemini and send. Answer what it asks.
3. Tap the file it sends. Share it to Map Checklist.
4. Tap Save. Your list is on the map.

### See the prompt

```text
Help me make a list of places for the Map Checklist app.

First, ask me one question: what list do I want, and what should you look for? I might name places, or give a kind of place, where, and what I like or want to skip. Offer ideas like "New Orleans in 3 days", "Coffee shops near my new place", or "Saturday hikes near home". Wait for my answer.

Then pick the places yourself. Ask me something else only if you can't tell where.

Make the file by the rules at https://mapchecklist.app/docs/make-a-list/ and send it to me as a .pinlist file. If you can't open that page, tell me instead of guessing. When I open the file, the app lets me keep it as a new list or add its places to a list I already have, so don't ask me which.
```

### Stuck?

- **Got text, not a file?** Reply: Please send that as a .pinlist file.
- **No Map Checklist in Share?** Tap More, or save it to Files and open it there.
- **The app refused it?** Tell the chat what the app said.
- **A spot looks wrong?** Tap the place on the pin list, then Change location.
- **On a computer?** AirDrop the file to your iPhone or iPad.

Open that file in Map Checklist.

Join the beta.
