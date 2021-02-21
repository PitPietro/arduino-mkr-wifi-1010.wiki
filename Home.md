Welcome to the <code>[arduino-mkr-wifi-1010](https://github.com/PitPietro/arduino-mkr-wifi-1010)</code> wiki!

## Folders
- [bot](https://github.com/PitPietro/arduino-mkr-wifi-1010/wiki/Bot-folder)
- [input](https://github.com/PitPietro/arduino-mkr-wifi-1010/wiki/input-folder)
- [MKR_SD_PROTO_SHIELD](https://github.com/PitPietro/arduino-mkr-wifi-1010/wiki/MKR_SD_PROTO_SHIELD-folder)
- [output](https://github.com/PitPietro/arduino-mkr-wifi-1010/wiki/output-folder)

## TODO tasks
Create `unsigned const float` for each note types:
```c
unsigned const int WHOLE = 1;
unsigned const float HALF = 1/2;
unsigned const float QUARTER = 1/4;
// ...
unsigned const float DOT_WHOLE = 3/2;
unsigned const float DOT_HALF = 3/4;
unsigned const float DOT_QUARTER = 3/8;

// ...
int speed = 1000; // 60 BPM
int duration = speed * HALF;
int duration = speed * DOT_QUARTER;
```

Translate `1000 ms` (1 sec) to **BPM** so that you can reuse the above constants and speed up a melody by incrementing the BPMs.

## TODO projects
List of the projects I would like to implement:
- alarm with melody
- portable weather station


