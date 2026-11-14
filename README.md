# apps.marekkultys.com

A catalogue of the apps I build, and the pages each one needs in public — starting with
SwimCharts and its privacy notice.

Built with Jekyll, the same as [marekkultys.com](https://marekkultys.com). GitHub Pages builds
it natively: push to the publishing branch and the site rebuilds. There is no build step to run
and no Action to maintain.

## The design is linked, not copied

Every page loads the compiled stylesheet from `marekkultys.com/css/styles.css`. The typeface,
the colours, the column widths and the type scale all come from there, so restyling the main
site restyles this one, and there is no second copy of the CSS to keep in step.

Almost everything on these pages uses a class the main site already defines:
`container-two-thirds shift` and `container-one-third shift-back` for the column pair,
`block-margin` and `caption-margin` for the spacing around an image and its caption, `caption`
for the caption itself, `shadow` for the drop shadow, and `entry` for a page of running text,
which is what a post on marekkultys.com uses. **Reach for one of those before writing a rule
here**: a rule written here is a second opinion about the design, and the two then drift.

There is **one** local stylesheet, `css/app-store.css`, and the test a rule has to pass to get
into it is that it could not be built from the main site's classes. It covers the two App Store
links on the SwimCharts page: the button at the top, because nothing in the main sheet draws a
rounded box with a shadow, and the size of Apple's badge, because the main sheet makes every image
fill its column. A page opts in through `stylesheet:` in its front matter, so only the SwimCharts
page loads it; every other page still loads exactly one stylesheet.

There is no analytics on this site and no third-party script of any kind.

## Adding an app

1. Add an entry to `_data/apps.yml` — the home page lists them in order.
2. Add `<name>/index.html` with `layout: main` and a `headline` in its front matter.

A page one level below an app sets `parent_name` and `parent_link` too, which adds that step to
the breadcrumb.

## Screenshots

They live beside the page that shows them, in `swimcharts/img/`, and they use the main site's own
image-and-caption markup — image in `container-two-thirds shift`, caption in
`container-one-third shift-back`, exactly as the case studies do.

Each shot is a simulator screenshot sitting inside a black device body, on a transparent canvas
wider than the device. The canvas is how a screen is sized on the page without a style: the file
fills the column, as every image here does, and the device inside it takes the share of the column
the canvas gives it — half for the Watch, three fifths for the phone.

**Do not give an `img` a `width` or `height` attribute.** They are presentational hints, and since
the main stylesheet sets `width` but not `height`, only the height hint survives — the picture is
then drawn at its full pixel height in a column a fraction of its pixel width, which stretches it.
Give each one `loading="lazy"` and an `alt` that says what the screen shows rather than what it is
called.

### The device bodies

Drawn, not photographed, by `tools/device-chrome.py` in the SwimCharts repository. Every number in
it is a measurement rather than a judgement, and the file says where each one comes from.

The **Apple Watch Series 6** case is measured off Apple's own artwork for that exact watch, which
ships inside Xcode at `/Library/Developer/DeviceKit/Chrome/watch2b.devicechrome` and is what the
Simulator draws around the screen. Its layout file gives the bezel, the case corner, and the
length, thickness and height of both the Digital Crown and the side button. None of it is
eyeballed, and the artwork itself is not copied — only the dimensions are.

One number there is **not** a measurement: the Watch's bezel is half what Apple's artwork states,
because at the size a watch is shown on this page the real border reads as a slab of black rather
than as a case. It is tagged `CODE-OWNED:` in the tool with the reason, so that the next time the
file is checked against Apple's artwork it is not quietly corrected back.

The **iPhone 16** has no equivalent in Xcode for that model, so its case corner is taken
concentric with the screen's: the radius of one is the radius of the other plus the bezel between
them. That is how Apple draws a case, and it lands within a few percent of what the Watch's own
measured numbers turn out to be, which is the check that it is right.

Screenshots are captured on simulators of exactly those two devices, so the picture inside the
body is the right shape for it. Adding another device means adding its screen size, its bezel, its
case corner and its buttons — four measurements, nothing drawn by eye.

### The still ones are PNGs

A blurred photographic background is the one thing PNG compresses badly, and reducing the colours
posterises the water into contour lines — so they are large: 759 KB for the month, 134 KB for the
Watch. The alternative is JPG, which cannot carry the transparent canvas or the rounded corners.

### The moving ones are animated WebP

One per device, showing the pool background actually moving. Each is 71 frames spanning the
background's own 7.1-second loop, so it repeats without a jump at the seam. 750 KB for the Watch,
1.9 MB for the phone.

They were GIFs first, and GIF could not do it. A GIF holds 256 colours, and gently shifting water
is nothing but close shades — so it banded into contour lines, and the only way to keep the file in
hand was to halve the frame rate until the water stuttered. WebP has none of those limits: full
colour, every frame, and smooth transparency for the rounded corners.

H.264 in a `<video>` would be smaller again. It is not used because video carries no transparency —
the corners would be square and the canvas could not size it — and because a `<video>` cannot be
sized by `img { width: 100% }`, so it would need a style of its own, which is the thing this site
avoids.

## The two App Store links

They both go to the same place, and **where that is lives on one line of front matter**:
`app_store:` in `swimcharts/index.html`. It is empty until the app is on sale, so both currently
go nowhere; filling that line in is the whole change.

### At the top: our own button

The app's icon and the words *Get SwimCharts on the App Store* in a white rounded box, in the main
column with everything else, with a rule under it. The whole box is the link, so there is one link
rather than two side by side. Its shape and shadow are the local stylesheet's only real work; the
words inside are an ordinary paragraph, so the typeface, size, weight and ink still come from the
main site.

The icon is drawn by `tools/site-app-icon.py` in the SwimCharts repository from the icon the app
actually ships, so the page cannot show one the App Store does not. The corner is the number in it
worth keeping: the artwork is a plain square, because iOS applies the icon shape itself, and
Apple's corner is *continuous* rather than circular — it leaves the straight side earlier and meets
it more gently. The shape here was fitted to Apple's own curve rather than rounded off with a
circle, and lands within a pixel of it at full size. Unlike the screenshots it is not sized by a
canvas: the stylesheet sets its size, so the file is a plain square. Re-run the tool if the app
icon changes.

### At the bottom: Apple's badge

The first item in the list at the foot of the page is Apple's own *Download on the App Store*
badge. `swimcharts/img/app-store-badge.svg` is Apple's file, byte for byte, taken from the artwork
on their [marketing guidelines page](https://developer.apple.com/app-store/marketing/guidelines/).
It is the preferred black badge in UK English. **Do not edit it** — the guidelines say to use only
the badge Apple supplies, and not to modify, angle or animate it. That includes the grey border,
which is part of the artwork, and it is why the badge has no hover state when the button above it
does.

The rest of the guidelines the page has to keep to, since nothing checks them:

- **At least 40 px tall onscreen.** It is drawn at 234.4 × 78.3, which is the only thing the stylesheet
  says about it.
- **Clear space of a quarter of its height**, with nothing inside that space. Its margins leave
  more than the list's own spacing would.
- **Not the dominant artwork**, and **one badge per layout**. So it stays this size, and the button
  at the top of the page is deliberately not a second Apple badge.
- **Never the Apple logo in place of the word Apple**, and never the standalone Apple logo. Which
  is why the button at the top spells out *App Store* rather than carrying the logo.

## The SwimCharts reading pages are generated

`swimcharts/privacy/index.md` and `swimcharts/guide/index.md` are **written by a script and must
not be edited here.** Their sources are `PRIVACY.md` and `GUIDE.md` in the SwimCharts repository,
which are also the sources of the same two pages inside the app. To change either:

1. Edit the document in the SwimCharts repository.
2. Paste the section below its `---` rule into the matching constant in the app
   (`PrivacyNotice.markdown` or `UserGuide.markdown`), and run `./verify.sh`.
3. Run `./tools/publish-site.sh`, which rewrites both pages here.
4. Review, commit, and merge to the publishing branch.

The script refuses to publish a page the app does not carry, so the website cannot promise
something the app in someone's pocket does not do. One document failing stops the whole run, so
the two pages can never be half-published against each other.

## Running it locally

```
bundle install
bundle exec jekyll serve
```

## First-time setup (done once)

In this order — GitHub warns that pointing DNS before claiming the domain lets someone else
host a site on the subdomain:

1. Settings → Pages → Source: the publishing branch.
2. Settings → Pages → Custom domain: `apps.marekkultys.com`. **Save this before touching DNS.**
3. At the DNS provider: a CNAME record, `apps` → `marek-kultys.github.io` (the user domain, not
   this repository's name).
4. Wait for the certificate to issue, then tick Enforce HTTPS.
