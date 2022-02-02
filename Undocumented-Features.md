These are features which aren't properly documented in the Aodix help file.

## Event Syntaxes

- **Note channels:** Contrary to the help file, the second byte in a note event is not unused. It is the MIDI channel number (minus 1). The complete note syntax is `NNN II 0C KK VV`
- **Tempo syntax:** `Tmp TT FF 00 00`
    - TT = Integer part of tempo
    - FF = Fractional part / 256

## Keyboard Shortcuts

- Ctrl + I: Interpolate
- Ctrl + R: Randomize
