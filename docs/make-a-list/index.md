# Make a list

https://lenzi-e.github.io/map-checklist-website/docs/make-a-list/

Write one pin list file, then open it in Map Checklist.

UTF-8 JSON. A text editor can open it.

Open the file in Map Checklist. Add List keeps it as a new list, or adds its places to a list you already have. Editing the file and opening it again makes another new list.

The app does not upload the file. The list stays on the device that opens it.

## Make a list with an AI chat

An AI chat can write a list for you.

1. In Map Checklist, tap the plus beside Lists, then Copy Prompt.
2. Paste it into ChatGPT, Claude, or Gemini and send. Tell it what list you want.
3. Tap the file it sends. Share it to Map Checklist.
4. Tap Save. Your list is on the map.

### See the prompt

```text
Make me a pin list file for the Map Checklist app.

First, ask me what the list should be: what kind of places, and where. Give me these ideas to pick from, or I can say my own:

- Seattle coffee shops
- Paris bakeries
- Tokyo ramen spots
- Mexico City taco stands
- Iceland waterfalls

Wait for my answer before you make the file. Name the list from my answer, like "Seattle coffee shops".

Follow these rules. They come from https://lenzi-e.github.io/map-checklist-website/docs/make-a-list/

1. Give me one downloadable file named for the list, ending in .pinlist, so I can tap it and open it in Map Checklist. Make it a file, not only text in the chat.
2. The file is one UTF-8 JSON object with "format": "map-checklist-pin-list", "version": 1, "name" (the list name), and "places" (an array).
3. Each place has "name", "latitude", and "longitude". Coordinates are numbers, not strings: latitude from -90 to 90, longitude from -180 to 180.
4. Use real places that exist now, at their own coordinates, not the center of the town. If you are not sure of a spot, leave that place out.
5. No two places share the same latitude and longitude.
6. The list name and each place name are at most 200 characters. At most 2000 places.
7. "notes" is optional: a short reminder for the visit, one or two sentences, such as which lot, the tide, or what to order. Leave it out when there is nothing to remember. A description, history, or address is not a note.
8. Leave out "status". Every place starts as to do. "hidden" is false unless that place should stay off the map.

Example:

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
    }
  ]
}
```

### Stuck?

- **Got text, not a file?** Reply: Please send that as a .pinlist file.
- **No Map Checklist in Share?** Tap More, or save it to Files and open it there.
- **The app refused it?** Tell the chat what the app said.
- **A spot looks wrong?** Tap the place on the pin list, then Change location.
- **On a computer?** AirDrop the file to your iPhone or iPad.

## File

- format: `map-checklist-pin-list`
- version: `1`
- Extension: `.pinlist`
- MIME type: `application/vnd.map-checklist.pin-list+json`
- UTI: `com.erickson.map-checklist.pin-list`

## Example

[Coastal walks.pinlist](https://lenzi-e.github.io/map-checklist-website/pin-list/coastal-walks.pinlist)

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

- `format` (string, required). The string `map-checklist-pin-list`.
- `version` (number, required). The number `1`. A higher number is refused so an older app does not drop fields it does not know.
- `name` (string, required). Text. Trimmed. Empty is refused. At most 200 characters.
- `places` (array, required). It may be empty. At most 2000 places.
- `places[].name` (string, required). Text. Trimmed. Empty is refused. At most 200 characters.
- `places[].latitude` (number, required). From -90 to 90, not a string.
- `places[].longitude` (number, required). From -180 to 180, not a string.
- `places[].notes` (string, optional). Omit it, or use `""`, for no notes.
- `places[].hidden` (boolean, optional). `true` or `false`. Omit it for visible on the map.

## Notes

Notes are a short reminder for the visit. They show on the place and on the pin list.

Write the fact you would want in front of you there: which lot, the tide, what to order. One or two sentences.

Leave notes out when there is nothing to remember. A description of the place, its history, or its address is not a note.

## Coordinates

Use a real place and its real coordinates. If you are not sure of the spot, say so and leave that place out.

## Not in the file

The file does not hold ids, the list color, where the list sits among other lists, or whether a place is to do or done. The device that keeps the copy chooses those. Omit status. Every place starts as to do. A status in the file is ignored.

Unknown keys are ignored. A wrong type, a missing required field, or two places with the same latitude and longitude refuses the whole file. Nothing from that file is saved.

The app shows places by name. Order in the file is not the order on screen.

## When the app refuses the file

- This file isn't a pin list. Not this format, not JSON, places is not an array, or version is not the number 1 and is not a higher number.
- This list needs a newer Map Checklist. `version` is a number above 1.
- This list needs a name. The list name is missing or blank.
- This list's name is too long. The list name is longer than 200 characters.
- This list has too many places. More than 2000 places.
- A place needs a name and a spot on the map. A place is missing a name or a spot, or a field has the wrong type.
- A place name is too long. A place name is longer than 200 characters.
- Two places share the same spot. Two places share one latitude and longitude.
- Couldn't open this list. The file could not be read.

## Write the file

Output one JSON object that follows every rule on this page.

Use real coordinates. Leave a place out when you are not sure of the spot.

Notes follow the notes rule above.

Omit `status`. Every place starts as to do.

Omit `hidden` unless that place should stay off the map.

Hand over one `.pinlist` file.

Open that file in Map Checklist.

Join the beta.
