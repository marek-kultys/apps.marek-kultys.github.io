# apps.marekkultys.com

A catalogue of the apps I build, and the pages each one needs in public.

Jekyll, the same as [marekkultys.com](https://marekkultys.com). GitHub Pages builds it natively:
push to the publishing branch and the site rebuilds. Nothing to run, no Action to maintain.

## The design is linked, not copied

Every page loads the compiled stylesheet from `marekkultys.com/css/styles.css` — typeface,
colours, column widths, type scale. Restyle the main site and this one follows.

**Use its classes rather than writing a rule here**, or the two will drift:
`container-two-thirds shift` with `container-one-third shift-back` for the column pair,
`block-margin` and `caption-margin` around an image and its caption, `caption`, `shadow`,
`image-link` for a linked image, and `entry` for a page of running text.

There is one local stylesheet, `css/app-store.css`, for the two things on the SwimCharts page
that no main-site class can do. A page opts in with `stylesheet:` in its front matter, so every
other page still loads exactly one stylesheet.

**Analytics are shared with marekkultys.com.** `_includes/mixpanel.html` is the main site's
file, copied so both sites report to the same Mixpanel project (EU servers), with one
difference: **session recording is off on this site** (`record_sessions_percent: 0`; Author,
24-12-2026). What it collects, and how to opt out, is on the main site's privacy page, which the
footer links to. If the main site's file changes, copy it again and keep that one line at 0.
Nothing else here loads a third-party script.

## Adding an app

1. Add an entry to `_data/apps.yml` — the home page lists them in order.
2. Add `<name>/index.html` with `layout: main` and a `headline` in its front matter.

A page one level below an app also sets `parent_name` and `parent_link`, which adds that step to
the breadcrumb.

An entry may also carry a **`poster`** and a **`poster_alt`**: one picture of the app, shown on the
home page under the summary and linked to its page. It is optional — an app without one lists as
text. The file lives in that app's own `img/` folder with the rest of its pictures, and is sized by
its transparent canvas like everything else here, so it needs no rule of its own.

An entry without a **`link`** lists without one: its name and poster aren't clickable. That's how
**SwimCharts** shows today (Author, 28-12-2026): on the home page's list, with its pages (the app
page, user guide and privacy notice) left out of the site by `exclude` in `_config.yml`. Their
files stay here, so bringing them back is two edits: take them out of `exclude`, and give the
entry its `link: /swimcharts/` again.

## Images

They live beside the page that shows them, in `swimcharts/img/` and `calmdandelion/img/`.

**Never give an `img` a `width` or `height` attribute.** They are presentational hints, and the
main stylesheet sets `width` but not `height` — so only the height hint survives and the picture
is drawn at its full pixel height in a narrow column, stretched. Give each one `loading="lazy"`
and an `alt` saying what it shows.

Size a picture by the transparent canvas it sits on, not by a style: the file fills the column,
and the artwork inside takes the share of the column the canvas gives it. The screenshots use
this — half the column for the Watch, three fifths for the phone.

The device bodies around the screenshots are drawn by `tools/device-chrome.py` in the SwimCharts
repository, which says where each measurement comes from. Screenshots are captured on Apple Watch
Series 6 and iPhone 16 simulators, so the body fits the screen; recapture on the same two.

The **Calm Dandelion** pictures come from the quick-dandelion repository in one of two ways, with
the same simple device bodies and the same file names:
- **Captured** (needs a Mac with Xcode): `tools/capture-screens.sh <this repo>/calmdandelion/img`
  builds the app, takes the home screens and records one 1× breath on an iPhone 16 and an Apple Watch
  Series 6 (44 mm) simulator (the same screens as the drawn pictures), then frames them. Real Liquid Glass and real type; each run grows new
  dandelions, so the pictures differ a little every time (that's intended). The Watch shows the
  Mac's real time; the iPhone shows 9:41.
- **Drawn** (no Mac): `tools/site-screens.py` re-traces the app with its own numbers, layout and
  Nunito type (the Liquid Glass buttons are a drawn impression). Run
  `python3 tools/check-site-values.py` there first: it says if the script no longer matches the app.
Each device is shown once in each mode: the iPhone home light and its breath dark, the Watch home
dark and its breath (and the home-page poster) light.
The Watch takes five eighths of each picture's width, the iPhone three fifths (26-12-2026), so the
Watch's breath on the app page is the same file as the home page's poster.
The home screens are WebP stills (quality 88). The two breaths are
**videos with see-through edges** (25-12-2026), 30 frames a second, so they cast the same drop
shadow over the page's gradient as the pictures do. Each is three files: `.webm` (VP9 with
transparency) for Chrome, Firefox and Edge; `.mov` (HEVC with transparency) for Safari and every
browser on iPhone and iPad, which only Apple's encoder makes, so only on a Mac; and
`-still.webp`, the first frame, shown until the video plays. `_includes/breath-video.html` picks
the right file per browser and starts each video only as it scrolls near. About 2 MB of video on
the Calm Dandelion page in each browser, the Watch's part of it also the poster. Check the sizes after a
redraw, and that every `.mov` is there before publishing: without it, Safari shows only the still.

The SwimCharts **poster** on the home page is made from a week of swimming that never happened —
`SC_SAMPLE_DATA=poster` in a debug build of the Watch app. It moves: the pool behind the chart is
the app's own background, one frame at a time, written back out as a single loop by
`tools/site-animation.py` in the SwimCharts repository. Its frames are **not screenshots**. A
44 mm watch screen is 368 pixels wide and this page draws it at 678, so the app is asked to draw
its own screen at three times the size instead, and the picture is shrunk to fit — which is the
direction that keeps edges. The clock is the exception: watchOS draws it, not the app, so it is
laid in from one ordinary screenshot and is the one soft thing in the picture. The whole recipe is at the top of
`PosterSampleData.swift` there, and the tool checks every frame before it writes anything.
Its canvas gives it **five eighths of the column**, wider than the half a Watch takes on the
app page, because it is the only picture on the home page. The artwork inside that canvas is drawn
**at the size the widest column actually asks for**: `.outer-container` stops at 1620 px, which
leaves this picture 689 points, and a Retina screen turns that into 1,378 pixels. Draw the canvas
narrower than that and the browser stretches it, which is what makes small white type look blocky.
That is the tool's `--scale`, measured against that number rather than guessed, and the two stills
on the app page predate it.

Stills are PNG and the moving ones are animated WebP, because both need the transparent canvas and
the rounded corners. GIF was tried and banded the water; H.264 has no transparency at all.

## The App Store links

**One line of front matter feeds both**: `app_store:` in `swimcharts/index.html`, empty until the
app is on sale.

At the top is our own button — the app icon and the words, in a rounded box. The icon comes from
`tools/site-app-icon.py` in the SwimCharts repository, which reads the icon the app actually ships
and applies Apple's icon shape to it. Re-run it if the icon changes.

At the bottom of the page is Apple's *Download on the App Store* badge.
`swimcharts/img/app-store-badge.svg` is their file byte for byte, from their
[marketing guidelines](https://developer.apple.com/app-store/marketing/guidelines/). **Don't edit
it**, and keep to the rules there, since nothing checks them: at least 40 px tall, clear space
around it of a quarter its height, one badge per layout, and never the Apple logo standing in for
the word Apple. The stylesheet sets its size and nothing else.

## The Calm Dandelion pictures are captured or drawn

The Calm Dandelion screens are either **captured** from the app in the Simulator
(`tools/capture-screens.sh` in the quick-dandelion repository) or **drawn** by
`tools/site-screens.py`, which re-traces the app's own drawing code with its own numbers. Either
way the two moving pictures (and the home page poster) are one 1× breath each, from the tap to the
end of the closing fade, timed from the app's own settings, which loops cleanly. They're videos
(see above). Redo them after retuning the animation or changing the screens.

Its privacy notice and user guide are **not generated**: they are the words of the matching pages
inside the app (`SettingsCopy.swift`), copied by hand. Change the app first, then copy.

## The SwimCharts reading pages are generated

`swimcharts/privacy/index.md` and `swimcharts/guide/index.md` are **written by a script and must
not be edited here.** Their sources are `PRIVACY.md` and `GUIDE.md` in the SwimCharts repository,
which are also the sources of the same two pages inside the app. To change either:

1. Edit the document in the SwimCharts repository.
2. Paste the section below its `---` rule into the matching constant in the app
   (`PrivacyNotice.markdown` or `UserGuide.markdown`), and run `./verify.sh`.
3. Run `./tools/publish-site.sh`, which rewrites both pages here.
4. Review, commit, and merge to the publishing branch.

The script refuses to publish a page the app does not carry, so the site cannot promise something
the app in someone's pocket does not do.

## Running it locally

```
bundle install
bundle exec jekyll serve
```

## First-time setup (done once)

In this order — pointing DNS before claiming the domain lets someone else host a site on the
subdomain:

1. Settings → Pages → Source: the publishing branch.
2. Settings → Pages → Custom domain: `apps.marekkultys.com`. **Save before touching DNS.**
3. At the DNS provider: a CNAME record, `apps` → `marek-kultys.github.io` (the user domain, not
   this repository's name).
4. Once the certificate issues, tick Enforce HTTPS.
