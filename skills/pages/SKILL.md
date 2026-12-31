---
name: pages
description: Build or change a page with Abgin, the open-source UI framework (HTML with classes such as btn and card, six styles, twenty themes). Use it when a project has an @abgin package or loads Abgin's stylesheet, or when someone asks for Abgin by name. Not for other UI libraries.
---

# Pages with Abgin

Abgin is newer than what you remember, so look things up and never guess a class. The abgin tools of this plugin know every
component, class, style and theme.

1. `abgin_start`, once in a project: how Abgin gets in, and the rules for its pages.
2. `abgin_look`, when the style or the theme is still open. Skip it when the project has a look already.
3. `abgin_find` for each part of the page, in plain words such as "pick a date". Then `abgin_read` for the ones you use, and copy
   their markup.
4. `abgin_check` on the files you wrote. Repair the mistakes and check again. What it lists under "Look at these" may be wanted.
5. Look at the page if you can: light and dark, wide and on a phone.

Keep one filled button for the main action of a page, a card or a dialog. Take colors from the theme and space from the five
gaps, so that every style and dark mode work.

## When the tools aren't there

The server needs Node.js on the computer, so it doesn't run in a chat on the web. Read https://abgin.dev/llms.txt then, which
lists every page of the documentation, and open the pages you need. Say that the page wasn't checked.
