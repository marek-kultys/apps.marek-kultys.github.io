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

Two things about the files, because the site stretches every image to the width of its column:

- **Each shot sits at the left of a transparent canvas wider than the device.** That is how a
  screen is sized on the page without a style: the file fills the column, as every image here
  does, and the device inside it takes the share of the column the canvas gives it — half for
  the Watch, three fifths for the phone. It also keeps the Watch sharp, since its screen is only
  368 px across and would go soft stretched to the full column.
- **They are PNGs.** The phone shots are around 700 KB each, which is more than the pictures on
  marekkultys.com, because a blurred photographic background is the one thing PNG compresses
  badly. Reducing the colours posterises the water into contour lines, so the choice is PNG at
  this size or JPG without the rounded corners.

**Do not give an `img` a `width` or `height` attribute.** They are presentational hints, and
since the main stylesheet sets `width` but not `height`, only the height hint survives — the
picture is then drawn at its full pixel height in a column a fraction of its pixel width, which
stretches it. Give each one `loading="lazy"` and an `alt` that says what the screen shows rather
than what it is called.

## The SwimCharts privacy notice is generated

`swimcharts/privacy/index.md` is **written by a script and must not be edited here.** Its source
is `PRIVACY.md` in the SwimCharts repository, which is also the source of the same page inside
the app. To change the policy:

1. Edit `PRIVACY.md` in the SwimCharts repository.
2. Paste the section below its `---` rule into `PrivacyNotice.markdown`, and run `./verify.sh`.
3. Run `./tools/publish-site.sh`, which rewrites the page here.
4. Review, commit, and merge to the publishing branch.

The script refuses to publish if the document and the app disagree, so the website cannot
promise something the app in someone's pocket does not do.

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
