# Mission Board (Where's the Enter Key?)

Live page: https://fosmasterllc-tech.github.io/enter-key/

A phone-first, self-paced game for adults who are learning to use a phone and an AI assistant from zero.
It is the practice layer of the 12-week course "Where's the Enter Key?" by FOS Master LLC.

## How it works

- The first visit asks for the learner's first name. It is saved on that phone only.
- Each mission takes about 5 minutes. There are three kinds:
  - words to say to Claude, by voice
  - steps to do on the phone, with words for Claude if the learner gets stuck
  - button pictures: study 8 pictures, then a game where the learner taps the right picture for a name
- Points, a day streak and review questions keep the learner coming back.
- Levels open in order: a level opens when the one before it is done.
- The Button picture guide (24 pictures, with names, what they do and ways to make any button say its name)
  is open any time from the home screen.
- "Hey Professor" opens a text to the instructor with the level, the mission and the learner's
  progress already filled in. A call link sits under it.
- Progress lives in the phone's browser storage (key `enter-key-board-v1`).
  No accounts, no server, nothing is collected. Clearing the browser's data resets it.

## Edit the content

Everything a teacher changes is in the CONTENT section at the top of the script in `index.html`:

- `PROFESSOR`: the name, phone number and display number for help texts and calls
- `LEVELS`: the 12 level names, map goals and level-screen intros
- `RECALL`: review questions that loop back to earlier missions
- `MISSIONS`: missions by level (`1:` and `2:` so far). A level is playable once it has missions.
- `PICS`: the button pictures for the picture missions and the guide
- `ICONS`: the picture shapes

## Button pictures

The pictures are Material Symbols (Outlined, weight 400) by Google, used under the
Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). Source: the
`@material-symbols/svg-400` package, version 0.51.0. The guide page credits them.

## Checks before every push

```
grep -n -P '[^\x00-\x7F]' index.html            # must print nothing (ASCII only)
S=$(grep -n "<script>" index.html | cut -d: -f1)
E=$(grep -n "</script>" index.html | cut -d: -f1)
sed -n "$((S+1)),$((E-1))p" index.html > /tmp/board.js
node --check /tmp/board.js && echo CLEAN
```

## Status

- Level 1, Mic Check: 9 missions, built.
- Level 2, Phone Boss: 9 missions, built. Button pictures, screenshot and ask, copy and paste,
  Settings search, email with a photo, and a boss level: find 10 buttons.
- Levels 3 to 12: named on the map, no missions yet.
