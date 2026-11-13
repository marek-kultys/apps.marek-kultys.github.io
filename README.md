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

There is no local stylesheet, and there should not be one. Everything on these pages uses a
class the main site already defines: `container-two-thirds shift` and `container-one-third
shift-back` for the column pair, `block-margin` and `caption-margin` for the spacing around an
image and its caption, `caption` for the caption itself, `shadow` for the drop shadow, and
`entry` for a page of running text, which is what a post on marekkultys.com uses. A rule written
here would be a second opinion about the design, and the two would drift.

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

## The app icon and the App Store line

The top of the SwimCharts page carries the app's icon with the words *Get SwimCharts on Apple's
App Store* under it, both in the main column with everything else on the page, and both linking to
the same place. **That place is one line of front matter**: `app_store:` in
`swimcharts/index.html`. It is empty until the app is on sale, so the link currently goes
nowhere; filling that line in is the whole change.

The icon is drawn by `tools/site-app-icon.py` in the SwimCharts repository from the icon the app
actually ships, so the page cannot show one the App Store does not. Two numbers in it are
measurements:

- **The corner.** The artwork is a plain square, because iOS applies the icon shape itself. Apple's
  corner is *continuous*, not circular — it leaves the straight side earlier and meets it more
  gently — so the shape was fitted to Apple's own curve rather than rounded off with a circle. It
  lands within a pixel of it at full size.
- **The canvas.** The icon sits at the left of a canvas five times its width, so it draws at a
  fifth of the column it is in: about 120 px on a wide screen and a little under 70 px on a phone,
  where that column is the full width. Same trick as the screenshots, and for the same reason —
  nothing here sets an image size. Change `CANVAS_SHARE` in the tool to make the icon bigger or
  smaller; nothing on the page needs touching.

Re-run the tool if the app icon changes.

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
