# kolophon

A design check for UI built by coding agents. It opens your running app in a Chromium-based browser (Chrome, Edge, Brave, ...), measures the fonts, text styles and motion it really shows, and reports what drifts from a baseline you committed.

## Install

Needs Node 20+ and a Chromium-based browser: Chrome, Chromium, Edge, Brave or Vivaldi. If kolophon doesn't find yours, set `CHROME_PATH` to its binary. It never downloads a browser.

```bash
npm install --save-dev kolophon
```

## Use

```bash
npx kolophon snapshot http://localhost:3000/   # writes kolophon.json: review and commit it
npx kolophon check                             # after a change
```

`check` exits 0 for no drift, 1 for drift, and 2 if it couldn't check everything. Run `npx kolophon --help` for options.

For coding agents, copy the skill that ships with the package into your project: `cp -r node_modules/kolophon/skills/kolophon .claude/skills/`. See [`skills/kolophon`](skills/kolophon). It also lists what isn't checked.

## License

[MIT](LICENSE) © devv-sam
