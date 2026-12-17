# SinkList

Lists of JavaScript sinks, one per framework, to search in the bundles a website ships to the browser.

A **sink** is a place in the code where a string becomes HTML, executed code or a navigation. A sink is not a vulnerability. It becomes one when a **source** the attacker controls (URL parameter, `postMessage`, data returned by the API) reaches it without cleaning.

## The lists

One folder per framework, one file per folder, one sink per line.

| File | For |
|---|---|
| `browser/sinks.txt` | Every website: the sinks of the browser itself |
| `react/sinks.txt` | React |
| `vue/sinks.txt` | Vue 2 and Vue 3 |
| `angular/sinks.txt` | Angular |
| `angularjs/sinks.txt` | AngularJS (1.x) |
| `jquery/sinks.txt` | jQuery |

Each line is written the way the sink appears in a bundle once Prettier has formatted it, not the way the developer wrote it. Vue's `v-html="x"` is compiled to `{ innerHTML: x }`, so the list holds `innerHTML:`.

A line such as `.innerHTML =` keeps the writes and drops the reads.

No list for Svelte: the compiler turns `{@html x}` into a call to an internal function, and the bundler shortens its name. There is no fixed word to search for.

## Use

Beautify the bundles first: a minified file is one single line, and `grep` would print the whole file.

```
npx prettier --write "bundles/*.js"
```

Then search with the list of the framework, and with `browser/sinks.txt`:

```
grep -rnF --exclude='vendor-*' -f react/sinks.txt bundles/
```

- `-F` reads each line of the list as plain text.
- `-f` gives the list.
- `-n` prints the line number.
- `--exclude` removes third party libraries. Add one per library of the target.

## Read the results

For each hit, one question: where does the value come from?

- A fixed string: nothing to control.
- An escaped value (`<` replaced by `\u003c`): closed.
- A value sent by the server or read from the URL: a lead. Go up to its source.

## Add a sink

One sink per line, in the form it takes in a bundle.

## Sources

- PortSwigger Web Security Academy, DOM-based vulnerabilities: https://portswigger.net/web-security/dom-based
- MDN, Trusted Types API, injection sinks: https://developer.mozilla.org/en-US/docs/Web/API/Trusted_Types_API
- Vue security guide: https://vuejs.org/guide/best-practices/security
- Angular security guide: https://angular.dev/best-practices/security
- React `dangerouslySetInnerHTML`: https://react.dev/reference/react-dom/components/common
