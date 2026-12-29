# Sketch rounds

A timed drawing practice page. Pick a reference picture, crop it if you like, look at it for a minute, then draw it in timed rounds.

- **Boil down:** 2 min, 1 min, 30 sec, 15 sec, 5 sec, with an optional final 2 min round
- **Build up:** the same rounds in reverse

Each round starts when you press the button, after a 3-2-1 countdown, and ends with three dings.

The background is the timer. It drains as time passes, turns yellow at half time and red just before the end.

## Running it

Everything is in `index.html`, with no build step or dependencies. Open it in a browser, or serve the folder with any static web server.

Pictures stay in your browser and are not uploaded anywhere.

## Changing the times

Edit `LOOK`, `READY`, `ROUNDS` and `FINAL` at the top of the script in `index.html`. All times are in seconds.

## Font

Shantell Sans is embedded in the page under the SIL Open Font License. See `FONT-LICENSE.txt`.
