# What a review looks for

In this order. A finding names file and line, says what goes wrong for whom, and how it was checked.

1. **Errors of the subject:** statements, drawings, quiz answers and computed results against their
   source or an independent calculation. Each new or changed statement with a source is checked on the
   image of the cited page, one by one, by a reviewer who did not write it; what can be calculated is
   also recalculated. What could not be checked is listed as not checked, not passed.
2. **Language:** German left in the English view and English left in the German view, including
   labels set in code, tooltips, images, PDF and manifest; the two versions say the same; labels
   named in texts are those of the app.
3. **Interfaces:** link addresses and storage; old links and stored state give a valid state.
4. **Delivery:** offline list, service worker, build, nothing loaded from third parties.
5. **Use:** keyboard, screen reader labels, contrast, light and dark, phone and tablet.
6. **Rules:** contradictions with `AGENTS.md`; a changed rule without its file.
7. **Code:** errors, edge cases, dead or duplicated code.

Not findings: style that the linter accepts, and what was there before the change (file an issue).
