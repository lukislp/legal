# legal

Legal texts for the apps published by Lukas Körber (GitHub: lukislp), served at
**https://legal.lktec.org**. Today these are the privacy policies of the iOS apps
MowDeck and StudyAtrium, in German (primary) and English.

The legal notice (Impressum) is not part of this repository; it lives at
https://lktec.org/impressum (English: https://lktec.org/en/imprint).

## Scope: who is responsible for what

MowDeck and StudyAtrium are self-hosted software. The texts here cover what the
publisher of the apps is responsible for: the apps as distributed through the
App Store, the public demo instances he operates, and (StudyAtrium) the review
instance used only for Apple's App Review. He offers no hosted service to others.

**Every self-hosted server installation is run by its own operator.** Whoever runs
the server a user connects to is the controller for the account and content data
stored there and must publish their own privacy policy for it. These texts do
not replace that policy. MowDeck ships a starting template for operators at
[`apps/web/static/legal/privacy.md`](https://github.com/lukislp/mowdeck/blob/main/apps/web/static/legal/privacy.md).
StudyAtrium has one too, in the studyatrium repository:
[`docs/operator-privacy-template.md`](https://github.com/lukislp/studyatrium/blob/main/docs/operator-privacy-template.md).
Section 5 of both StudyAtrium policies links to it.

## Structure

Plain static HTML (no build step, no Jekyll: see `.nojekyll`), deployed to GitHub Pages by
`.github/workflows/pages.yml` on every push to `main`. The workflow runs `scripts/check.py`
first and publishes only if it passes, then copies just the public files (pages, `assets/`,
`favicon.ico`, `CNAME`) into the Pages artifact.

| Path | Content |
| --- | --- |
| `index.html`, `en/index.html` | start page (DE, EN) |
| `<app>/index.html`, `en/<app>/index.html` | privacy policy of an app (DE, EN) |
| `studyatrium/support/index.html`, `en/studyatrium/support/index.html` | support page of StudyAtrium (DE, EN): the support URL for App Store Connect |
| `studyatrium/accessibility/index.html`, `en/studyatrium/accessibility/index.html` | accessibility statement of StudyAtrium (DE, EN): the Accessibility URL for App Store Connect, linked from the app |
| `studyatrium/terms/index.html`, `en/studyatrium/terms/index.html` | terms of use of the StudyAtrium push relay and the Alexa skill's voice bridge (DE, EN) |
| `studylife/**/index.html`, `en/studylife/**/index.html` | forwarding pages from the former StudyLife URLs to `/studyatrium/` (meta refresh, canonical link, noindex) |
| `404.html` | page for unknown addresses (GitHub Pages serves it with HTTP 404) |
| `robots.txt`, `sitemap.xml` | crawler rules (same AI-training opt-out as lktec.org) and the list of canonical pages |
| `assets/style.css` | the only stylesheet; light and dark via `prefers-color-scheme` |
| `scripts/check.py` | site check, run in CI on every pull request |
| `CNAME` | custom domain `legal.lktec.org` |

The pages load nothing from other hosts: no web fonts, no CDN, no analytics,
no cookies, no JavaScript.

## Changing a text

1. Branch off `main` and edit the German **and** the English page together.
   The German version is the binding one; the English one is a translation.
2. Update the "Stand" / "Last updated" date and the version number at the top
   of the page you changed.
3. Run the check locally (standard library only):

   ```sh
   python3 scripts/check.py
   ```

   It fails on a page without `lang`, title, skip link, language switch or
   footer links (imprint, privacy notice of this website, change history), on
   a missing stable anchor (`STABLE_ANCHORS`: section ids that the apps or
   other sites link to, the same in both languages), on a broken internal
   link, on any resource loaded from another host, and on open-point markers (`data-todo`, `TODO`, `OFFEN:`,
   `OPEN:`). Mark anything still to be decided with such a marker: the check
   then blocks the pull request until it is resolved.
4. Open a pull request. The commit history of `main` is the public change log
   of every text (linked as "Änderungsverlauf" / "Change history" on each page).

## Licence

The texts are licensed under
[Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE).
Reusing them does not make them correct for another app or service: check every
statement against what your software and your installation actually do.
