# Portfolio Demo 07 — Y2K Retro OS Desktop

Serial **07** of 10 portfolio demos. This is a **complete redesign**: it replaces the previous same-template “Infinite Tunnel” version of serial 07 with a concept built only for this serial. Concept names do not matter — what matters is that every serial is unique, with genuine animated 3D and a phone-perfect layout.

## NEW concept
- **Demo person:** Mim Chowdhury — content creator & short-form video editor, Dhaka, Bangladesh *(fictional demo details, labelled DEMO on the page)*
- **Platform / vibe:** Y2K retro operating-system desktop — gradient sky-and-cloud wallpaper (pure CSS), desktop icon column, bubble windows with gradient title bars and `_ □ ×` controls, sticker badges, chrome/bubble gradient headline text, and a bottom taskbar with a Start button and a **live clock**.
- **Genuine 3D animation:** a custom canvas 3D projection (no library, no external images) renders a morphing **chrome torus/blob** — a real torus mesh rotated in 3D, perspective-projected, painter-sorted, and shaded from surface normals with metallic sky-reflection colours (blue → white → pink → purple), fresnel-style edge brightening, orbiting chrome bubbles, sparkle stars and a reflection pool. DPR is capped at 2, small screens use fewer mesh segments/sparkles, and `prefers-reduced-motion` renders one static frame.

## Modules / sections
- Desktop icons (About.exe, Videos, Services, Guestbook) that open/focus windows
- `Welcome_to_MimOS.exe` hero window: chrome headline, sticker badges, demo stats, WhatsApp CTA, 3D chrome stage
- `My_Videos` projects window: 4 demo video projects + 4-step “how a video gets made”
- `Services_&_Prices.txt`: 3 demo packages in taka with WhatsApp booking buttons
- `Help_&_FAQ.hlp`: accordion FAQ + now-playing note
- `Guestbook_&_Contact`: demo guestbook form (adds entries locally only, sends nothing) + WhatsApp CTA
- Taskbar: Start menu, window buttons, WhatsApp button, live clock (updates every second)

## Interaction
- Windows are **draggable by their title bar on desktop** (Pointer Events, clamped so they cannot be lost); drag is disabled on small screens where windows stack full-width.
- `_` minimises, `□` maximises (full row), `×` closes; icons / taskbar / Start menu reopen a closed window and scroll to it.
- Start menu opens above the taskbar; clicking elsewhere closes it.
- Guestbook validates name + message and prepends the entry with safe text insertion (no HTML injection).

## Phone rules built in
- Viewport meta, 16px+ body text, no horizontal overflow/clipping at 360–390px (single-column stacked windows, 4-column icon grid).
- 48px+ tap targets everywhere, including the `_ □ ×` window controls (48×48).
- Sticky bottom taskbar on phone: Start + WhatsApp + live clock always reachable; safe-area padding included.
- `prefers-reduced-motion`: static 3D frame, no smooth scrolling, stickers un-rotated.
- No external assets, fonts or images — CSS/SVG/canvas only, so it loads fast on mobile data.
- Hero 3D stage fills its window on desktop and phone (no tiny visual, no empty gap).

## Signature wow moment (masterpiece pass)
**Elastic windows + living chrome.** Every window drags by its title bar with mouse *and* touch at any width: on desktop it stays where dropped; on phone (stacked) it stretches elastically (±16px, velocity tilt, deepened shadow) then springs back with an overshoot ease, so the 360–390px stack can never break. Stroking the chrome stage (cursor or finger) makes the torus **follow the pointer and morph harder** — tube bulge, spin and size scale with stroke speed, then relax. Canvas pauses off-screen/tab-hidden; reduced-motion disables drag tilt/morph follow and renders the static frame.

## Replace-demo checklist (make it real)
1. Replace Mim Chowdhury, role, city, stats, projects, prices and guestbook entries with real, permitted details; remove every DEMO label only then.
2. Replace the WhatsApp placeholder `8801000000000` with the client's real `wa.me` link and prefilled message.
3. Link project cards to real videos; use real view counts/testimonials only with permission.
4. Wire the guestbook form to a real backend or remove it; never collect data silently.
5. Set domain, SEO title/description, OG share image, analytics and Search Console.
6. QA: 360/390px phone + desktop, drag windows, close/reopen every window, clock, form validation, slow 4G, keyboard focus, share preview in WhatsApp/Facebook.

## Run / check
Open `index.html` in any browser. Check phone width first (stacked windows, taskbar), then desktop (drag a window by its title bar, watch the chrome torus).
