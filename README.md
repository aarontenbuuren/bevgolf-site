# bevgolf-site
bev golf website

## Shared post links

`post/index.html`, every `post/<course>/index.html` and `404.html` are
generated. Don't edit them by hand: edit `_templates/post.html`, then from a
bga-app checkout run

    node tools/link-previews/build.mjs <path to this repo>

and commit what it writes. Run it again whenever a course is added to the app,
so the course gets its page and its card as the link preview.

## Home page

`index.html` is written by hand (it isn't generated).

**Launch-update sign-ups.** The form posts to Supabase table
`public.launch_signups` with the publishable key (bga-app migration
`supabase/migrations/20261125_launch_signups.sql`). The key can add an email
and nothing else, so read the list in the dashboard:

    select email, source, created_at from public.launch_signups order by created_at;

At launch, export it to a Resend audience and send from there. A repeat
sign-up is a 409, which the page shows as success.

The page's course list (names and states) is written out by hand: update it
when a course is added.

**Where the pictures come from** (all in `assets/site/`):

- `hero/`: the header, from Figma "BGA - Website" › Desktop - 3 (node 2:650).
  `logo-wordmark.svg` and `logo-mark.svg` are the frame's Logo_BGA-Full
  export, unchanged; Figma's texture effect on it isn't exported, so the page
  rebuilds it with an SVG filter (`#logo-texture`). The phones are each a
  device frame plus an app screenshot from the same frame, at twice their
  on-screen size as WebP.
- `hero/logo-small.svg`: the frame's small Logo_BGA-Full (12:18732), its two
  layers put together in one file.
- `hero/floaters/`: the pieces floating round the header. The coins, score
  stickers and score post (12:18777) are in that Desktop - 3 frame; the -1
  sticker (12:1267) sits on the canvas over it. Each was rendered from Figma's
  code at 3x on a clear background, flat (no tilt, blur or fade: the page adds
  those), and cropped to its pixels. The pennant is the app's
  `assets/trophy_double_bogey_disco.png`. Their spots, tilts and depths are on
  each `.fl` in `index.html`.
- `play/`: the app's How to Play art (`assets/Images/LearnToPlay`), each at
  10:7 so the three cards line up. `prep.jpg` has its own background mirrored
  above and below (the bottles sit at its edges, so it can't be cropped);
  `aim-point.jpg` is trimmed top and bottom. `play-shot.webp` is `Step4.gif`
  (8.8 MB) as an animated WebP: rows 230-1650 kept, the left edge mirrored to
  widen it, every second frame with their times added together, 700x490.
  `play-shot.jpg` is one frame of it, shown instead under Reduce Motion.
- `gear/`: the Pro Shop strip, the app's own art from `assets/Gear` (the
  `-static` frames), cropped to the club and at most 400 wide as WebP. The
  names and what each is good for come from the app's `src/data/gear.ts`; if
  the shop changes, update the cards in `index.html` to match.
- `trophies.jpg`: a strip of 14 of the app's trophy pennants
  (`assets/trophy_*.png`), drawn on the section's background colour
  (`#06312c`) so it carries no transparency. Each pennant is 120 tall with
  64 between them (drawn at 2x), and half a gap at each end so the seam between
  the two copies the page slides matches.
- `og.jpg`: the 1200×630 link preview for the home page, drawn by
  `_og/og.html` from the header's own pictures (Jekyll doesn't publish `_og`).
  Its comment says how to render it. When the picture changes, bump the
  `?v=` on `og:image` in `index.html` so Slack, iMessage and the rest fetch
  it again instead of showing their cached copy.

Course logos reuse `assets/courses/`, which the link-preview build owns.
