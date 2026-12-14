# Mission Board (Where's the Enter Key?)

Live page: https://fosmasterllc-tech.github.io/enter-key/

A phone-first, self-paced game for adults who are learning to use an AI assistant from zero.
It is the practice layer of the 12-week course "Where's the Enter Key?" by FOS Master LLC.

## How it works

- The first visit asks for the learner's first name. It is saved on that phone only.
- Each mission takes about 5 minutes and is done by voice in the Claude app.
  Points, a day streak and review questions keep the learner coming back.
- "Hey Professor" opens a text to the instructor with the mission and the learner's
  progress already filled in. A call link sits under it.
- Progress lives in the phone's browser storage (key `enter-key-board-v1`).
  No accounts, no server, nothing is collected. Clearing the browser's data resets it.

## Edit the content

Everything a teacher changes is in the CONTENT section at the top of the script in `index.html`:

- `PROFESSOR`: the name, phone number and display number for help texts and calls
- `LEVELS`: the 12 level names and goals on the map
- `RECALL`: review questions that loop back to earlier missions
- `MISSIONS`: Level 1's missions (title, points, the words to say, a tip)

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
- Levels 2 to 12: named on the map, no missions yet.
