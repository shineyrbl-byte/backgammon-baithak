# Backgammon Baithak

Fifteen stones, two dice, and Grandfather, who “never has luck”.

**Play it: https://shineyrbl-byte.github.io/backgammon-baithak/**

![Backgammon Baithak](screenshot.png)

## How to play

You play red. Move your stones around the board and take them off. Tap a stone, then a place that lights up. Three players, from the nephew to Grandfather.

## How it works

All the difficult rules are there: coming in from the middle, using both dice if possible, and taking stones off with bigger numbers. The other side looks at every possible move and counts how dangerous it is.

Plain HTML, CSS and JavaScript. No build step and no accounts. The rules are in `logic.js` and the screen is in `app.js`.

## Run it

```
npm run dev
npm test
```

Then open http://localhost:4190.
