# MIDI Gateway
This module receives MIDI messages from serial MIDI port (or possible USB) and translate it to Analog3 voice control messages. Follows are the schema.
```
{
  "Module.midi": {
    "moduleType": "MIDI Gateway",
    "Selector.channel": {
      "value": 0,
      "choices": [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16]
    },
    "Selector.voices": {
      "value": 0,
      "choices": ["mono", "duo", "poly 4", "poly 5", "poly 6", "poly 8", "poly 10", "poly 16"]
    }
}
```
