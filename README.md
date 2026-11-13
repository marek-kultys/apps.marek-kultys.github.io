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

Two local stylesheets exist, and both add only what the main stylesheet has no reason to
define. `css/document.css` gives headings their margins on long reading pages — on
marekkultys.com an `h2` only ever appears alone in the header column, with nothing beneath it to
clear. `css/screens.css` lays out the rows of screenshots and sets the captions, which
marekkultys.com has none of. Each is loaded only by the pages that need it: the document layout
links the first, and any page can name one in its front matter with `stylesheet:`.

Keep both files to layout. A colour or a font size in either would be a second opinion about
the design, and the two would drift.

There is no analytics on this site and no third-party script of any kind.

## Adding an app

1. Add an entry to `_data/apps.yml` — the home page lists them in order.
2. Add `<name>/index.html` with `layout: main` and a `headline` in its front matter.

A page one level below an app sets `parent_name` and `parent_link` too, which adds that step to
the breadcrumb.

## Screenshots

They live beside the page that shows them — `swimcharts/img/` — as WebP, which is a seventh of
the size of the same picture as a PNG and is what every browser since 2020 reads. Each one is
captured from the simulator at the device's own pixel size, and the phone shots are halved to
600 px wide, so none of them is ever drawn larger than it was taken.

Give every `img` a `width` and `height` so the page does not jump while they load, and an `alt`
that says what the screen shows rather than what it is called. The row markup is
`.shots` + `.shots-watch` / `.shots-phone`, and the page must name `stylesheet: /css/screens.css`
in its front matter.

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
