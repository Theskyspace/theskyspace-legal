# theskyspace-legal

Static-HTML privacy policies and terms of service for every theskyspace app, served via GitHub Pages on `legal.<DOMAIN>`.

No Jekyll, no build step. Pages are plain HTML with one shared stylesheet.

## Live URLs

- Directory: `https://legal.<DOMAIN>/`
- tidyroll: `https://legal.<DOMAIN>/apps/tidyroll/privacy.html`

## Layout

```
.
├── _shared/style.css                # one stylesheet for all pages
├── _template/
│   ├── privacy.template.html        # copy + fill {{PLACEHOLDERS}}
│   └── terms.template.html
├── apps/
│   └── <app-slug>/
│       ├── privacy.html
│       └── terms.html
├── CNAME                            # GitHub Pages custom domain
├── index.html                       # directory of apps
└── 404.html
```

## Adding a new app

```bash
APP=newapp
cp -r _template apps/$APP
mv apps/$APP/privacy.template.html apps/$APP/privacy.html
mv apps/$APP/terms.template.html   apps/$APP/terms.html
```

Then open both files and fill the placeholders:

| Placeholder            | What goes in                                                                                          |
|------------------------|--------------------------------------------------------------------------------------------------------|
| `{{APP_NAME}}`         | Display name (e.g. `newapp`)                                                                          |
| `{{LAST_UPDATED}}`     | Date in `DD Mon YYYY` format                                                                           |
| `{{LEAD_PARAGRAPH}}`   | One-sentence intro (renders as drop-cap serif lead)                                                   |
| `{{TLDR_LINE_1..3}}`   | Three short cells for the "At a glance" grid                                                          |
| `{{APP_DATA_SUMMARY}}` | One sentence summarizing what the app stores locally                                                  |
| `{{APP_DATA_BULLETS}}` | `<li>`-list of every data category the app stores or accesses                                         |
| `{{SDK_DISCLOSURES}}`  | One `<h3>SDK name</h3>` + `<ul>` per SDK (AdMob, Firebase, etc.)                                      |
| `{{PURPOSES_BULLETS}}` | `<li>`-list of why you collect each category                                                          |
| `{{SHARING_SUMMARY}}`  | One paragraph naming each third party and linking their policy                                        |
| `{{CONTROL_CARDS}}`    | `<li>`-list with `.ctrl-icon` + `.ctrl-body` children (see tidyroll privacy.html for the SVG icon shape) |
| `{{RETENTION_SUMMARY}}`| One paragraph on how long data lives                                                                  |
| `{{SECURITY_SUMMARY}}` | One paragraph on encryption + sandbox claims                                                          |

Finally, list the app on `/index.html` and commit:

```bash
git add . && git commit -m "Add $APP legal pages" && git push
```

GitHub Pages redeploys within ~30s.

## One-time setup (already done if `legal.<DOMAIN>` resolves)

1. Push this repo to GitHub under `<GH-OWNER>/theskyspace-legal` (public).
2. In repo Settings → Pages: source = `Deploy from a branch`, branch = `main`, folder = `/ (root)` → Save.
3. Replace `<DOMAIN>` in the `CNAME` file with your apex domain.
4. At your DNS provider: add `CNAME` record `legal` → `<GH-OWNER>.github.io`.
5. Back in repo Settings → Pages: tick **Enforce HTTPS** once the cert is issued (5–60 min).

## Editing rules

- Never push secrets — this repo is public.
- Never delete `CNAME` — that drops the custom-domain binding.
- Bump `{{LAST_UPDATED}}` whenever you change the substance of any policy.
- If a policy starts collecting a new data category (e.g. you add Firebase Analytics), surface a re-consent prompt in the app before pushing the update.

## Contact

`theskyspacedev@gmail.com`
