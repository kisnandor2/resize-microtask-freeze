# resize-microtask-freeze

Minimal repro for a browser freeze caused by an infinite Promise microtask chain inside a `resize` event handler during device rotation.

## The Bug

When a `resize` handler calls `Promise.resolve().then(spin)` where `spin` re-chains itself, V8's microtask checkpoint after the handler never completes. The main thread is stuck draining microtasks forever — the compositor never gets a frame, and the tab freezes.

```js
function spin() {
  Promise.resolve().then(spin);
}

window.addEventListener('resize', spin);
```

This is the root cause behind the **Google Images viewer rotation freeze**: Google's measure/mutate scheduler (`_.us()` / `gsb()`) uses Promise chains that become infinite when a resize handler's `.then()` callback schedules another `.then()` on an already-resolved promise during the V8 microtask checkpoint.

## Reproduction Steps (this repro page)

1. Open `index.html` on a mobile device (or use DevTools device emulation)
2. Tap **"Open"** to activate the dialog overlay
3. Rotate the device from portrait to landscape
4. **The tab freezes** — you'll need to close the tab or kill the renderer process

## Reproduction Steps (Google Images, real-world)

1. Go to [google.com](https://www.google.com) on a mobile device
2. Search for **"Tower Bridge"**
3. In the Knowledge Panel, tap **Images**
4. Tap on any image to open the viewer
5. Rotate the device to landscape
6. **The page freezes** — stale portrait frame remains on screen

## Browser Behavior

| Browser | Engine | Result |
|---------|--------|--------|
| Chrome / Chromium-based | Blink + V8 | **Freezes** — V8 drains microtasks to completion, no budget limit |
| Firefox | Gecko + SpiderMonkey | **Freezes** — same behavior, no microtask drain limit |
| Safari | WebKit + JavaScriptCore | **No freeze** — WebKit enforces a microtask budget/limit during event dispatch |

Safari handles this gracefully for unknown reasons. Since this reproduces on both Chrome and Firefox, it is not specific to any particular Chromium embedder.

## Root Cause Analysis

During device rotation with the Google Images viewer open:

1. Browser fires a `resize` event on the window
2. Google's resize handler runs, triggering the `_.us()` measure/mutate scheduler
3. The scheduler calls `gsb()` which returns a Promise (resolved or pending)
4. Multiple components chain `.then()` on this Promise to do follow-up layout work
5. Each `.then()` callback does work and chains another `.then()` on the same or a new resolved Promise
6. V8 performs a microtask checkpoint after the handler returns
7. The `.then()` callbacks run as microtasks, each enqueuing another microtask
8. **The microtask queue never drains** — the main thread is stuck forever
9. The compositor never receives a new frame — the screen shows a stale portrait image

## Potential Fix

**Add a microtask drain limit during resize event dispatch** — prevent microtask chains from running indefinitely within a single event handler invocation, similar to what WebKit already does. This would prevent this class of bugs but requires careful changes to core Blink/Gecko behavior.

## License

Public domain. Use this repro however you need.
