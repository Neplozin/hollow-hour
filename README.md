# Hollow Hour

A first-person haunted house game for Android.

Your sister Mira walked into the old Hollow house and never came out.
The door locks behind you. Find the fuses, bring the power back, find
Lily's keepsakes, read what happened, and decide how it ends.

## Features
- Story with 6 readable notes and an in-game journal
- Two endings: SHE RESTS / YOU ESCAPED
- Ghost AI that hunts, searches and follows you across floors and the balcony
- "Fear director" that triggers flickers, footsteps, whispers and apparitions
- All sounds generated in code, no audio files for effects
- Custom OpenGL ES 2.0 renderer, no engine

## Build
Built with Sketchware. Replace `HauntedView.java`, `SoundBank.java`
and `assets/haunt.bin` in your project (package `com.my.floor6`).
Java only, no Kotlin required for these files.

## Files
- `java/HauntedView.java`: renderer, game logic, story
- `java/SoundBank.java`: procedural sound
- `assets/haunt.bin`: house model, textures, navigation data
- `CHANGES.md`: development log

## License
MIT