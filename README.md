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

- `holes/hero-maple-1.jpg`: the hole on the hero's phone, drawn from the app's
  `src/data/holes.ts` by bga-app `tools/site-art/render-holes.mjs` (usage at
  the top of that file, which gives this one's settings). Re-render rather
  than hand-edit if the hole changes.
- `play/`: the app's How to Play art (`assets/Images/LearnToPlay`), each at
  10:7 so the three cards line up. `prep.jpg` has its own background mirrored
  above and below (the bottles sit at its edges, so it can't be cropped);
  `aim-point.jpg` is trimmed top and bottom. `play-shot.webp` is `Step4.gif`
  (8.8 MB) as an animated WebP: rows 230-1650 kept, the left edge mirrored to
  widen it, every second frame with their times added together, 700x490.
  `play-shot.jpg` is one frame of it, shown instead under Reduce Motion.
- `og.jpg`: the 1200×630 link preview for the home page.

Course logos reuse `assets/courses/`, which the link-preview build owns.
