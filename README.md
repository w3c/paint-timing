# Paint Timing

* [Editor's Draft](https://w3c.github.io/paint-timing/)
* [W3C Technical Report](https://www.w3.org/TR/paint-timing/)
* [Web Platform Tests](https://github.com/web-platform-tests/wpt/tree/master/paint-timing)

## Overview

Web developers need visibility into key rendering moments during page load. No single moment fully captures the loading experience, so Paint Timing defines foundational paint and presentation timestamp primitives along with two initial load milestones:

* **`first-paint` (FP):** The first time the browser renders anything for a given document, excluding the default background paint. (Optional for user agents.)
* **`first-contentful-paint` (FCP):** The first time the browser renders paintable content from the DOM (such as non-empty text not blocked on webfonts, available images, non-empty canvas, SVG with rendered descendants, or video poster/first frames).

Paint Timing also defines `PaintTimingMixin` (`paintTime`, `presentationTime`, and `renderTime`) and the shared `mark paint timing` processing model used by downstream specifications including [Element Timing](https://w3c.github.io/element-timing/), [Largest Contentful Paint](https://w3c.github.io/largest-contentful-paint/), [Container Timing](https://w3c.github.io/container-timing/), [Long Animation Frames](https://w3c.github.io/long-animation-frames/), and [Event Timing](https://w3c.github.io/event-timing/).

See [`presentation-timestamps.md`](presentation-timestamps.md) for background on `PaintTimingMixin` (`paintTime` vs. `presentationTime` vs. `renderTime`).

## Interfaces

```webidl
[Exposed=Window]
interface mixin PaintTimingMixin {
    readonly attribute DOMHighResTimeStamp paintTime;
    readonly attribute DOMHighResTimeStamp? presentationTime;
    readonly attribute DOMHighResTimeStamp renderTime;
};

[Exposed=Window]
interface PerformancePaintTiming : PerformanceEntry {
    [Default] object toJSON();
};
PerformancePaintTiming includes PaintTimingMixin;
```

Entries have `entryType` `"paint"`, `name` `"first-paint"` or `"first-contentful-paint"`, `startTime` equal to `renderTime`, and `duration` `0`.

## Usage

```js
const observer = new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    console.log(entry.name, entry.startTime, {
      paintTime: entry.paintTime,
      presentationTime: entry.presentationTime,
      renderTime: entry.renderTime,
    });
  }
});

observer.observe({ type: "paint", buffered: true });
```

Paint entries are also accessible synchronously via `performance.getEntriesByType("paint")`.

## Examples

![Web page filmstrips with annotated first paint times.](filmstrip.png)
