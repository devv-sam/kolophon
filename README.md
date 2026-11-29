# kolophon

Checks the typography and motion of your app as the browser renders it, and reports drift from a baseline you commit. Made for coding agents, which change CSS without seeing the page.

It opens your running app in a Chromium-based browser at a desktop and a mobile viewport, and catches what code review tends to miss:

- a web font that failed to load and fell back to another font
- a weight with no matching `@font-face`, drawn faked or as another weight
- a font size, line height, weight, letter spacing or variable-font axis that isn't in the baseline, at either viewport
- text that switches to another of your styles, like a footer link taking the caption style
- a changed transition or animation
- motion that still runs when the user asks for reduced motion

Everything runs locally. Nothing is sent anywhere.

## Install

```bash
npm install --save-dev kolophon
```

Needs Node 20+ and Chrome, Chromium, Edge, Brave or Vivaldi. kolophon never downloads a browser. If it doesn't find yours, set `CHROME_PATH` to the browser's binary.

## Use

With the app running:

```bash
npx kolophon snapshot http://localhost:3000/   # writes kolophon.json: review it, then commit it
npx kolophon check                             # after a change
```

`check` exits 0 for no drift, 1 for drift, and 2 if it couldn't check everything. `--base-url` checks the same pages on another port. Each finding says what was found, where, and what to change:

```
DRIFT  Text style not in the baseline: Inter, sans-serif, 15px/22.5px, weight 500
  at   / (desktop, mobile): main > section:nth-of-type(2) > h2
  hint nearest is Inter, sans-serif, 14px/21px, weight 500: font-size: 15px should be 14px; line-height: 22.5px should be 21px
  fix  Use a baseline style. Hints are the nearest by value, so check them against the design.
```

## For coding agents

A skill ships with the package. It tells agents to run `check` after UI changes, to fix the app rather than the baseline, and to leave `snapshot --update` to you.

```bash
cp -r node_modules/kolophon/skills/kolophon .claude/skills/
```

## What it doesn't check

Colors, layout and spacing, dark mode, text hidden at load, shadow roots and iframes, or motion started by JavaScript, scroll or hover. It sees text switch styles only by kind of element (its tag inside `header`, `nav`, `main`, `footer` or `aside`), so it misses a switch to a style that the same kind of element already uses elsewhere on the page. A pass says nothing about these.

## License

[MIT](LICENSE) © devv-sam
