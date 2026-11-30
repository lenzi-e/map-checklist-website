# Make a list

https://lenzi-e.github.io/map-checklist-website/docs/make-a-list/

Write one pin list file, then open it in Map Checklist.

UTF-8 JSON. A text editor can open it.

Open the file in Map Checklist. Add List keeps it as a new list, or adds its places to a list you already have. Editing the file and opening it again makes another new list.

The app does not upload the file. The list stays on the device that opens it.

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
