# AGENTS.md

Read `README.md` first: it covers how to open the page, edit `CONTENT`, and which fields can be empty.

## Check after every edit to `index.html`

One stray `"` in `CONTENT` blanks nearly the whole page. This catches it (no output means OK):

```bash
node -e 'for (const m of require("fs").readFileSync("index.html","utf8").matchAll(/<script>([\s\S]*?)<\/script>/g)) new Function(m[1])'
```

It only checks syntax. A project without `type` or `text` still passes but shows "undefined", so open the page too.

## Gotchas

- Text on the page, the README and code comments are in Swedish.
- The repo is public. Everything in `CONTENT` is readable there, including `secret`.
- The horse opens the secret message about 2 seconds after the third click, or at once with reduced motion. Wait for it in browser tests.
