# Feast Tracker

Holiday meal planner: recipe keeper + backward-timed cooking schedule from a serve time, oven-conflict checks, batch scaling, and a combined store list.

Single-file PWA (`index.html` + `sw.js`), data in localStorage. Bump `FEAST_BUILD` in index.html on each deploy.

From 1000px wide the page gets a desktop layout (`body.wide`, `isWide()`): side menu, columns, and its own timeline (`viewTimelineWide`). "One column" in the header turns it off on that device. Phones keep `viewTimeline`.
