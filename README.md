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

`css/document.css` is the only local stylesheet. It adds heading margins for long reading
pages, which the main stylesheet has no reason to define — on marekkultys.com an `h2` only ever
appears alone in the header column. It defines spacing and nothing else. Keep it that way: a
colour or a font size here would be a second opinion about the design, and the two would drift.

There is no analytics on this site and no third-party script of any kind.

## Adding an app

1. Add an entry to `_data/apps.yml` — the home page lists them in order.
2. Add `<name>/index.html` with `layout: main` and a `headline` in its front matter.

A page one level below an app sets `parent_name` and `parent_link` too, which adds that step to
the breadcrumb.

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
