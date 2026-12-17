# SinkList

Lists of JavaScript sinks, one per framework, to search in the bundles a website ships to the browser.

A **sink** is a place in the code where a string becomes HTML, executed code or a navigation. A sink is not a vulnerability. It becomes one when a **source** the attacker controls (URL parameter, `postMessage`, data returned by the API) reaches it without cleaning.

## The lists

One folder per framework, one file per folder, one sink per line.

| File | For |
|---|---|
| `browser/sinks.txt` | Every website: the sinks of the browser itself |
| `react/sinks.txt` | React |
| `vue/sinks.txt` | Vue |
| `angular/sinks.txt` | Angular |
| `jquery/sinks.txt` | jQuery |

Each line is written the way the sink appears in a bundle, not in the source code.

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
- An escaped value (`<` replaced by `<`): closed.
- A value sent by the server or read from the URL: a lead. Go up to its source.

## Add a sink

One sink per line, in the form it takes in a bundle.
