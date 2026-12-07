# Experiment: a hermetic sandbox from today's browser primitives

**Question:** can a normal browser run untrusted document code (MD² capability level L3) in a sandbox with **no network, no storage, no navigation and hard limits**, without any new browser feature?

**Answer so far:** yes, in Chromium (Edge 158), by layering four existing mechanisms. Firefox and Safari are **not tested yet**.

## Setup: the "hermetic cell"

```text
host page (trusted, MD² viewer)
└─ <iframe sandbox="allow-scripts">          ← opaque origin "null": no cookies, storage, top navigation
   └─ CSP: default-src 'none'; connect-src 'none';
           script-src 'unsafe-inline' 'wasm-unsafe-eval'; worker-src blob:
      └─ Worker (blob: URL, inherits the CSP)  ← untrusted code runs ONLY here: no DOM, no navigation
         └─ WebAssembly (e.g. Pyodide)         ← memory maximum enforced; terminate() kills runaway code
```

- [`index.html`](index.html): host page; embeds the sandbox, runs a **control** `fetch()` to prove the network is reachable, prints results.
- [`sandbox.html`](sandbox.html): the sandboxed document and the untrusted-code worker, with probes that try to escape.

## Results (Edge 158, Chromium, headless, Windows, 2026-12-07)

![probe results](result-edge-158.png)

| Probe | Result | Meaning |
| --- | --- | --- |
| control: host `fetch()` | OK | The network works, so the blocks below come from the policy, not from being offline |
| iframe origin | `null` | Opaque origin |
| iframe `localStorage` / cookies | SecurityError | No persistence, nothing to read |
| iframe top navigation | SecurityError | Cannot take over the viewer |
| worker `fetch()` | blocked | CSP inherited by the blob worker |
| worker `WebSocket` / `EventSource` | blocked | |
| worker `importScripts()` | NetworkError | No loading remote code |
| worker `RTCPeerConnection` / `sendBeacon` | not exposed | WebRTC (which CSP does not cover) does not exist in workers |
| worker DOM / navigation | no `document` | No `<img>`/`<link>` exfiltration, no self-navigation |
| worker `indexedDB` | SecurityError | |
| worker `eval()` | EvalError | JS eval stays off… |
| worker WebAssembly | available | …while WASM works via `'wasm-unsafe-eval'` |
| WASM memory maximum | RangeError on overgrow | Memory cap enforced |
| infinite loop | terminated after ~300 ms | Host stays responsive |

## Caveats

- **Only Chromium is tested.** Firefox and Safari still need checking.
- **Pyodide itself is not tested yet.** Its default package loading fetches from a CDN; in the cell, packages must be passed in by the host as hashed assets.
- A sandboxed **document** can still navigate *itself*. That is why untrusted code must run only in the **worker**, never in the iframe's own scripts.
- Not covered: timing side channels, JS heap limits inside the worker (only WASM memory is capped; the host watchdog terminates), browser 0-days. That is why tainted code stays at L3 and L4 never runs in a viewer.

## Reproduce

Serve the folder over HTTP (browsers treat `file://` specially) and open `index.html`:

```sh
python -m http.server 8765 --bind 127.0.0.1 --directory md2/experiments/browser-sandbox
# open http://127.0.0.1:8765/index.html
```

Headless screenshots are taken on the `load` event, which can fire before the async probes finish. To capture the full table, delay `load` (for example, embed the page next to a slow-loading resource).
