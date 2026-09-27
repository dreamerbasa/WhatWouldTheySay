# /brag plan — Poet's Eye

**What it is:** Drop a photo into a web app and it writes you a haiku about what it notices in the picture.
**For:** Anyone with a camera roll who wants a photo to say more than "a bus in traffic."
**What sets it apart:** It doesn't caption, it observes. GPT-4o writes five haiku and a separate evaluator keeps one.
**Hook:** A flat caption ("A bus stuck in traffic.") gets struck through, and the real haiku from that photo appears in its place.
**Tone:** `polished` + a little `deadpan`: quiet, paper-and-ink, long holds, soft fades. Nothing loud.
**Visual identity:** The app's own look: warm paper gradient `#f5f0e6 → #e2d8c6` with the same SVG noise and lighting textures, ink `#1a0f08`, sepia label `#8b7355`, rule `#c4b69c`, button `#3d2b1f`, pulse `#9c6644`. Georgia serif (Gelasio, which has Georgia's metrics, so it renders the same in headless Chrome) with the system sans.
**Real material used:** the three sample photos and the haiku the app shows for them (`src/App.jsx` SAMPLES), the header copy, the "Try it out" button, the "observing... / writing..." loading states, the README line "The poem isn't the product. The observation is."
**Share caption:** A camera sees a bus. Poet's Eye sees "fingers tap against the rail."

## Storyboard (22s, 1920×1080, 30fps)

| # | Time | Scene |
|---|---|---|
| 1 Hook | 0.0–6.6 | Bus photo on the left. Right: small label "a caption would say", and "A bus stuck in traffic." types out. An ink line strikes through it and it fades. Label "a poet sees" and the real haiku, one line at a time. |
| 2 Reveal | 6.6–9.6 | The app's real header centered: **Poet's Eye**, DROP A PHOTO, RECEIVE A POEM, the rule, then the "Try it out" button. |
| 3 In use | 9.6–15.8 | The app layout. A cursor drags boats.jpg into the left panel. "observing..." pulses, then "writing...", and the haiku fades in line by line with "from a beach in Karnataka". |
| 4 How | 15.8–18.6 | Wine photo, dimmed on the side. "Five drafts." / "One critic." / "One poem." appear one by one. |
| 5 Outro | 18.6–22.0 | "The poem isn't the product. / The observation is." Then the URL and button. |

**Sound:** Generated in Node. Slow D-major pad (Dmaj9 → Bmin7 → Gmaj7 → Aadd9) with soft felt-piano-style plucks, one soft key tick per typed letter (low in the mix), a pencil scratch on the strike-through, a low bell as each haiku lands. Everything goes through the same small reverb.
