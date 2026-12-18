# #1822 Class Style V2 evidence

- Base: `4c6ec90e7bbf0f73f985323320a41945fc56e429`
- Candidate: `1d1887b12d1405a37a5786de1b3c785a7c9abb62`
- Input: `archify/examples/payments.class.json`
- Both HTML artifacts use `--quality showcase`.
- Screenshots were captured with `archify visual-check` at 1440×900 in light and dark themes.
- The Viewer toolbar shows the shared comparison conditions: Classic preset, Still, 100% zoom.

Before and after use the same input and page state. The candidate changes Class connector corners to 12px, uses the shared pill label plate, and adds the hierarchy-bus junction dot.

## Sketch junction fix

- Before: `f9463cde` (the shared Sketch surface before the junction fix)
- After: `8ef3fcf0` (includes the dev sync through `9311d4c3` and hierarchy-bus fallback fix; the `payments.class.json` output is byte-identical to `a2bb4e78`)
- Input: `archify/examples/payments.class.json`, rendered with the repository CLI and switched to Sketch in Microsoft Edge at 1440×900.
- Class hierarchy-bus paths keep their authored geometry in Sketch mode, so their junction dots must stay at the rendered position. The comparison shows the dot before the fix at y=184 and after the fix at y=192; the tree control still moves its dots with redrawn routes.
- Regression coverage: `test/hand-drawn-presets-browser.test.mjs` checks that the Class bus dots stay fixed while Tree junction dots still move.
