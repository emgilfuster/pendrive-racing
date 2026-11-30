# Contributing

Thanks for wanting to help. Bug reports, ideas, new courses and pull requests
are all welcome.

## The one-file rule

The whole game lives in `index.html`, on purpose: anyone can download one file
and play, offline, with nothing to install. Please keep it that way:

- No build step and no frameworks. Plain HTML, CSS and JavaScript that runs
  when you open the file.
- No new dependencies. The only outside code is MQTT.js, loaded from a CDN
  when someone plays online.
- Put new code in the section it belongs to. The overview comment at the top
  of the `<script>` lists the sections and explains the short names.

## Running it

Open `index.html` in a browser. To test online play or a phone on the same
network, serve the folder:

```bash
python3 -m http.server 8765
```

## Style

The file is formatted with [Prettier](https://prettier.io) using the settings
in `.prettierrc.json`. Before opening a pull request, run:

```bash
npx prettier@3 --write index.html
```

Comments explain *why*, not *what*. Keep names short only where they are used
everywhere (see the glossary in the file).

## Before you send a pull request

- Play a race with bots on squared paper and on at least one tiling paper.
- If you touched online play, test with two browser windows (host and guest).
- Check the browser console for errors.
- Describe what you changed and why. Screenshots help for anything visual.

## Licence

The game is MIT licensed (see `LICENSE`). By contributing you agree that your
contribution is released under the same licence. The hat tiling code is
adapted from Craig S. Kaplan's hatviz under its BSD 3-Clause licence; keep its
notice with that code.
