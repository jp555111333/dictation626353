# Dictation

Hands-free harmonic dictation. Tap once to begin: each chord progression plays on piano twice, the Roman-numeral answer appears (with the bass and soprano lines in solfège if you want them), and it plays one last time. Then the next one starts by itself.

There is also rhythm dictation (choose it under Dictation type in Settings): a bar of clicks counts in, then a rhythm is played on one note, and the answer is spoken and drawn. Rhythm has separate settings for the note values in play and for difficulty (rests, dots, syncopation, ties). A third type, chord quality, plays a single chord, names its quality and inversion and shows it on a keyboard.

Six levels, from I–IV–V up to Neapolitan and augmented sixths. Two-, three- or four-note chords. Major or minor keys. A session can be a number of progressions or a length of time, and every answer can be reviewed and replayed at the end.

## Put it on GitHub Pages
1. Create a new repository.
2. Upload every file in this folder to the repository's top level, including `.nojekyll`.
3. In the repository: Settings, Pages, Source "Deploy from a branch", branch `main`, folder `/ (root)`, Save.
4. After a minute or two the app is at `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.

## On a phone
Open the address, then use Share, "Add to Home Screen". After the first visit it works with no connection.

## Privacy
No sign-in, no tracking, nothing sent anywhere. Only your settings are saved, in your own browser.

## Background playing
Each problem is made into one sound track and played through an ordinary audio player, so it keeps going with the phone locked or the browser in the background. The lock-screen controls work: play, pause, and next (which skips ahead).

## Credits
Clefs, sharps, flats and noteheads are outlines from the Bravura font (SIL Open Font License, see `Bravura-OFL.txt`).
Spoken answers (`voice.js`) were made with the Piper speech system and its LibriTTS voice (Creative Commons Attribution 4.0).
Piano notes (`piano.js`) are recordings from the Fluid R3 GM soundfont, Creative Commons Attribution 3.0, pre-rendered by the midi-js-soundfonts project (github.com/gleitz/midi-js-soundfonts).
