# API
Native form-associated custom elements with a name attribute. Anvil Switch submits string true/false; Bellows Range submits exact integer 0–100; Tongs Check submits string true/false. Reset restores canonical defaults.
- Hammer Hold: count integer, 800ms uninterrupted press then release increments. Quench Toggle: boolean checked, string value. Punch Rating: native integer 1–5.
- Cog Stepper: 0–12 integer. Forge Radio: round/square/hex. Split Jaw Range: JSON lower/upper bounds 0–100, bounds getter. Iron Disclosure: boolean open, string true/false form value, native slot content.
- Rivet Bookmark and Strike Confirm: boolean checked/confirmed and string value, local state only. Ember Cancel: pending/canceled. Hammer Undo: blank/rough/finished history with exact undo/redo bounds.
- Ingot Progress: supplied integer percent 0–100. Coal Counter: 0–10 integer. Die Segments: fine/medium/coarse. Crucible Volume: percentage 0–100, selected local value only.
- Draft Air Dial: 0–100 integer percentage. Alloy Choice: steel/copper/bronze/brass, illustrative color getter. Heat Tint: actual hex string. Iron Opacity: integer 0–100.
- Hammer Height: integer clearance 0–100 mm. Metal Thickness: integer 1–20 mm. Tongs Angle: 0–60 degrees. Metal Contrast: JSON foreground/background hex, ratio getter accurately evaluates sRGB relative luminance.
- Focus Gauge: near/middle/far native focus plane. Forge Quantity: integer 0–12. Rivet Spacing: actual CSS pixels 0–36. Stamp Alignment: left/center/right, optional slotted text.
- Forge Tabs: tools/metal/finish, named slots and keyboard arrow/Home/End. Chain Breadcrumb: slash-separated local tool path, depth getter. Folding Tool Menu: Inspect/Mark/Archive local action. Tool Search: value query string, records setter and filtered getter.
- Ingot Page: one-based page, pages setter. Anvil Return: actual local scroll offset and slotted content. Steel Filter: all/steel/brass/copper, records and filtered getters. Quench Timer: integer 1–120 seconds, running/remaining getters, forge-complete event.
- Strike Stopwatch: real elapsed milliseconds, running getter, local only. Work Date: ISO date or empty string, weekday getter. Metal Compare: integer reveal 0–100. Stamp Text: text up to 64 UTF-16 code units, plain-text safe rendering.
