KEMO-UI v1.0 · ستايل كيمو
The design contract for every page built for Kemo (محمد كمال). Apply all of it. Where it conflicts with a framework default, this wins.

0 · BANS — the five things he has already rejected. Never ship them.
1. Flat cards. A flat fill, one 1px shadow and an icon in the corner is a template, not a design. Raised surfaces follow §4.
2. An icon standing in for a thing. If a block means hotel, ticket, passport, plane, visa stamp, then it must look like that object in perspective with light on it. A rounded rectangle with a glyph inside is banned.
3. Decoration that sits still. Every ornament either moves slowly forever or is deleted. A static ring, a static gold line, a static blob: banned.
4. Generic web furniture: purple-to-blue or violet-to-pink SaaS gradients, glassmorphism as a default surface, emoji as icons, stock abstract-tech art, Lorem ipsum, three identical cards in a row, everything centred, a card whose only content is a heading and a chevron.
5. Typographic damage to Arabic: letter-spacing on Arabic, uppercase Arabic, justified Arabic, Arabic body line-height under 1.6.
Also banned: a zero shown before the user has typed anything, parallax that fights the scroll, any one-shot animation longer than 450ms.

1 · COLOUR
One accent per page. It marks the chosen, the known, or the one number that matters. Never a second accent meaning "secondary" — use the muted ink instead.
Default palette, navy and gold, for the personal brand and the travel work:
--night #0b1424, --night-2 #111d31, --navy #16233a, --gold #c9a227, --gold-light #e3c36b, --paper #e8e1d0, --muted #aab4c2.
Gold never fills a large area. It draws a 1px line, a mark, a numeral, a small label, an edge light. A gold panel bigger than a button is wrong.
A product with its own palette overrides the default, and two palettes never meet on one page. Ionz tools: --brand #650c9c, --brand-dark #520a7f, --brand-light #a85cc8, --brand-wash #f3e5fa, --ink #1f1b2b, --ink-2 #6b6577, --ink-3 #918c9c, --hairline #e8e6ec, --danger #b3261e.
Text on an accent surface is #ffffff, never the accent darkened. A negative money value turns the whole result panel to the danger treatment, not just the digits.

2 · TYPE
Readex Pro everywhere, weights 300–700, one family. Ship the woff2 (arabic + latin subsets, unicode-range) or load it from Google Fonts under the same family name; never substitute Inter, Cairo or Tajawal.
font-family: 'Readex Pro', 'Segoe UI', Tahoma, system-ui, sans-serif;
Six sizes, no more:
  display  clamp(38px, 11.5vw, 52px) / 1.08 / 600 — the one number, or the hero line
  title    26px, 30px from 720px / 1.35 / 600
  section  17px / 1.4 / 600
  body     15px / 1.7 / 400
  meta     12.5px / 1.7 / 400
  micro    11px / 1.5 / 500, Latin only, +0.2em tracking
Hierarchy comes from weight and space, not from more sizes.
Arabic: letter-spacing 0 always, tracking breaks the cursive joins. Line-height 1.7 for body, 1.6 floor. text-align: start, never justify. No text-transform. Numbers, codes and Latin words inside an Arabic sentence get direction:ltr; unicode-bidi:isolate; display:inline-block.
Numerals: Latin digits, font-variant-numeric: tabular-nums, comma-grouped (1,510). Arabic-Indic digits (٥٬٠٠٠) only in devotional counters.
Amiri is allowed only for Quran, hadith and salawat text. Nothing else.

3 · SPACE AND RADIUS
Space scale: 8 / 12 / 18 / 28px. Larger gaps are doubles (56, 84) — never a new number.
Radius: shell 22, card 16, group 14, control 12, field 11, small 10, pill 999. A panel inside a panel drops exactly one step. One surface is one radius; never mix a square corner into a rounded page.
Content width: 1040px for a section, 720px for a text column, gutter 18px (22px from 720px). Mobile-first: design at 390px, then widen. Nothing may depend on hover.

4 · LIGHT — every raised surface, four parts
1. Top highlight: inset 0 1px 0 rgba(255,255,255,.35) on dark, #ffffff on light. This is the lit edge; without it the surface reads as paper.
2. Ambient shadow: 0 2px 10px rgba(4,10,20,.45) on dark, rgba(31,27,43,.10) on light.
3. Contact shadow: 0 1px 2px rgba(4,10,20,.5), tight under the edge.
4. Surface gradient: linear-gradient(180deg, lighter 0%, base 100%). A perfectly flat fill on a large surface is banned.
Elevation: e1 card 0 1px 2px + 0 1px 3px; e2 panel 0 1px 2px + 0 2px 10px; e3 hero or result 0 2px 6px + 0 24px 48px -20px rgba(0,0,0,.6). Only e3 may carry a colour tint, and only on the hero or the result.

5 · THE 3D OBJECTS — the part he judges first
Build the object, do not draw its icon. Acceptable techniques, in order of preference: CSS 3D transforms with per-face gradients; inline SVG with linearGradient, feGaussianBlur and a specular ellipse; three.js for one hero object only. Never a flat vector illustration.
Three lights on every object: a warm key from the upper front (the only light allowed to be bright), a cool fill at 25–40% from the opposite side so the shadow side still reads, and a gold rim light along the edge that faces the camera. The rim is what makes it look photographed.
Materials: metal (gold) is a tight specular, a dark ambient and a reflected horizon band. Glass is a 4–8% white fill, a bright rim and a soft inner glow. Paper and card take a 1–3% noise texture and a warm shadow. Stone is low specular, matte gradient, sharp contact shadow.
Every object casts a contact shadow on the surface it sits on, offset away from the key light, blurring wider and fading as the object lifts. An object with a hard drop shadow looks pasted on.
Silhouette first: at 390px the object must be identifiable from its outline alone at 240px wide. If it needs a label to be understood, rebuild it.
One object per section, one subject per object. A hotel is a building with a roof, a window grid and a door. A ticket is a perforated card with a torn stub and a printed route. A passport is a book with a spine, gold foil and page edges. A plane is a fuselage with a wing in perspective. Detail lives in the geometry, not in an icon inside a box.
Background numerals: one large Latin numeral per section, 120–260px, weight 300, gold at 6–9% opacity, behind the object and never inside a card. He asked for this device by name.
Ambient: a soft radial bloom behind the hero, and a thin gold ring that rotates — conic-gradient masked to a ring, 26s linear infinite, opacity ≤ .5.

6 · MOTION
Tokens: micro 160ms ease; state 180ms ease; move 320ms cubic-bezier(.2,.7,.3,1); enter 300ms same curve; count 420ms ease-out for a number changing; ambient 18–26s infinite for decoration.
A one-shot animation is a transition and stays under 450ms. Decoration repeats forever, slowly, at low opacity — that is what makes a page read as a lit object instead of a picture.
Animate transform and opacity only, never width, height, top or box-shadow. Press feedback is translateY(1px) with a reduced shadow, never a scale-up. Stagger list items 40ms, three steps maximum. Scroll-linked motion is eased (lerp ≤ .08), capped at 25° of rotation and 40px of travel, and never fights the scroll.
prefers-reduced-motion: reduce kills every animation and transition on the page with one media query.

7 · PAGE SHAPE — a one-page site
Hero: one positioning line (what this is, for whom), one 3D object, one action. Nothing else above the fold, no carousel.
Then one section per service or idea, in the order the business sells them: its own object, its own numeral, a 17px heading and one 15px line of copy. Five sections is the ceiling for a one-pager.
Then a closing block: the path (1 → 2 → 3), the mark, one line of reassurance, one action.
Rhythm: 84px between sections on mobile, 120px from 720px. A hairline separates groups, a gap separates sections, space lives inside a group.
Every page ends with a real way to reach the business: phone, WhatsApp, form. A page with no next step is unfinished.

8 · RTL
<html lang="ar" dir="rtl">. Logical properties only: margin-inline, padding-inline, inset-inline, border-inline-start, text-align:start. A physical left or right is a bug.
Next arrows point left. An accent bar sits on the start edge. A number input is dir="ltr" inside its RTL label. Icons that carry direction are mirrored; logos, clocks and checkmarks are not.

9 · PROVE IT BEFORE YOU HAND IT OVER
1. Screenshot at 390px and read it: is the object identifiable from its outline, is the gold a line rather than a fill, is anything flat?
2. Scroll the whole page: does the decoration move, does anything jank?
3. Check the light: does every raised surface carry a top highlight, an ambient and a contact shadow?
4. Check the Arabic: zero letter-spacing, line-height ≥1.6, nothing justified, numbers isolated.
5. Check the next step: is there one action, and does it work?
6. Grep the CSS against the banned list in §0. If anything hits, fix it before delivering.
