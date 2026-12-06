# Catch-a-Thought demo

**Try it:** https://kevinung.github.io/DriftCatcher-demo/

Catch-a-Thought catches thoughts before they drift away: type a note, a `#tag`, a `- ` list or "remind me tomorrow at 9" and it lands in a private, tagged, searchable feed. This page is a try-it-out version of the app in a single file.

**Nothing is saved or sent.** Everything lives in the page's memory and is gone when you refresh or close the tab. The page makes no requests and uses no cookies or browser storage; its Content-Security-Policy (`default-src 'none'`) blocks requests outright. You can also download `index.html` and open it offline.

Things to try: `remind me every Monday at 8am water the plants`, `#createlist #groceries`, `add coffee to groceries`, then switch between the Feed, Board, Calendar and Swipe views and the Dark, Light and Ink themes.

This repository is published automatically from the Catch-a-Thought source and holds only the demo page. Changes made here are overwritten on the next publish.

Licensed under the [Apache License 2.0](LICENSE).
