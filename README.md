# Little Sushi Harbor

Play it on the playtest site at `/play/supermarket-tycoon`. This repo is published by GitHub Pages at https://sinbad-studios.github.io/ss-supermarket-tycoon/ and runs inside the playtest site's frame; opened directly, it redirects there.

Pushing to `main` publishes the game (GitHub Pages, a minute or two).

The playtest shim (`<script src=".../playtest/shim.js" data-game="supermarket-tycoon">`) must stay in `<head>`: it reports level progress with `window.Playtest?.progress(level, label)` and tells the playtest site when the player is active.
