# SinkList

Lists of JavaScript sinks, written to be searched in the bundles a website ships to the browser.

A **sink** is a place in the code where a string becomes HTML, executed code or a navigation. A sink is not a vulnerability. It becomes one when a **source** the attacker controls (URL parameter, `postMessage`, data returned by the API) reaches it without cleaning.

## Why this list

Public rules are written for source code. A bundle is compiled code, and the same sink does not look the same in it:

| Written by the developer | Found in the bundle |
|---|---|
| `<span dangerouslySetInnerHTML={{ __html: text }} />` | `n.jsx("span", { dangerouslySetInnerHTML: { __html: D.text } })` |

On a real React application (226 application files), the public Semgrep rulesets `p/javascript`, `p/react` and `p/xss` returned 0 result. The rule in this repository returned 4.

## The sinks

Status: ✅ pattern checked on a real bundle. ⬜ not checked yet.

### Writes HTML: `patterns/html.txt`

| Sink | Where | In a bundle | Status |
|---|---|---|---|
| `dangerouslySetInnerHTML` | React | `{ dangerouslySetInnerHTML: { __html: x } }` | ✅ |
| `v-html` | Vue | `{ innerHTML: x }` | ⬜ |
| `bypassSecurityTrustHtml` and the other `bypassSecurityTrust*` | Angular | same name | ⬜ |
| `{@html x}` | Svelte | to document | ⬜ |
| `.html(x)` | jQuery | same name | ⬜ |
| `el.innerHTML = x`, `el.outerHTML = x` | browser | same name | ✅ |
| `el.insertAdjacentHTML(pos, x)` | browser | same name | ✅ |
| `el.setHTMLUnsafe(x)` | browser | same name | ⬜ |
| `document.write(x)`, `document.writeln(x)` | browser | same name | ⬜ |
| `iframe.srcdoc = x` | browser | same name | ⬜ |
| `range.createContextualFragment(x)` | browser | same name | ⬜ |

### Executes code: `patterns/exec.txt`

| Sink | Status |
|---|---|
| `eval(x)` | ⬜ |
| `new Function(x)` | ✅ |
| `setTimeout("code")`, `setInterval("code")` with a string | ⬜ |

### Navigates: `patterns/navigation.txt`

| Sink | Status |
|---|---|
| `location = x`, `location.href = x` | ✅ |
| `location.assign(x)`, `location.replace(x)` | ✅ |
| `window.open(x)` | ✅ |

### Receives a message: `patterns/message.txt`

| Sink | Status |
|---|---|
| `window.addEventListener("message", handler)` | ✅ |
| `window.onmessage = handler` | ⬜ |

A bare `.onmessage =` is left out on purpose: it also matches every WebSocket and Worker handler.

### Loads a resource: `patterns/load.txt`

| Sink | Status |
|---|---|
| `script.src = x`, `iframe.src = x` | ✅ |
| `import(x)` with a value that is not a fixed string | ⬜ |
| `importScripts(x)` | ⬜ |

`.src =` also matches images. Expect noise.

## Use

Beautify the bundles first (`npx prettier --write "bundles/*.js"`): a minified file is one single line, and `grep` would print the whole file.

### With grep

Each file in `patterns/` holds one regular expression per line.

```
find bundles -maxdepth 1 -type f -name '*.js' \
  ! -name 'vendor-*' \
  -print0 |
xargs -0 grep -nEf patterns/html.txt
```

The `! -name` lines remove third party libraries. Add one per library of the target. Without them, React alone fills the result.

### With Semgrep

```
semgrep scan --metrics=off --config semgrep/compiled-bundles.yml --exclude 'vendor-*' bundles/
```

Semgrep reads the structure of the code. Two things `grep` does not do:

- It prints the whole expression, even on ten lines.
- It drops fixed strings: `new Function("return this")` is matched by `grep`, not by the Semgrep rule.

## Read the results

For each hit, one question: where does the value come from?

- A fixed string: nothing to control.
- An escaped value (`<` replaced by `<`): closed.
- A value sent by the server or read from the URL: a lead. Go up to its source.

## Add a sink

One sink per line, with the form it takes in a bundle. Mark it ✅ only after the pattern matched in a real bundle.
