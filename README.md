# Norwegian 4x4 Timer – website

Static marketing and legal site for the Norwegian 4x4 Timer iPhone app, published with GitHub Pages.

## Pages

| Path | Purpose |
| --- | --- |
| `/` | Splash page with screenshots and features |
| `/support/` | Support contact and common questions |
| `/privacy/` | Privacy policy (App Store submission requirement) |
| `/terms/` | Terms of service |

## Local preview

Any static server works. From the repository root:

```sh
python3 -m http.server 8091
```

Then open <http://localhost:8091/>.

## Publishing

In the repository settings under **Pages**, set the source to the `master` branch, root folder. The site is plain HTML and CSS with no build step; `.nojekyll` keeps GitHub Pages from running the content through Jekyll.

All links are relative, so the site works both at the default project URL (`https://notranslationlayer.github.io/4x4-static-site/`) and at a custom domain.

## Assets

Screenshots in `assets/img/` come from the 6.9" iPhone simulator captures used for the App Store listing. `app-icon.png` is the 1024×1024 app icon.

## App Store

The app is live at <https://apps.apple.com/app/apple-store/id6793446428?pt=126584930&ct=NTL&mt=8>, linked from the hero call to action on `index.html`. `assets/img/app-store-badge.png` is Apple's standard download badge, copied from the main NTL site.
