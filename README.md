# PlansPreview-Legal

Public legal and support pages for the **PlansPreview** app (web, iOS, Android), served with GitHub
Pages from the root of `main`:

**https://shopork.github.io/PlansPreview-Legal/**

| Page | English | Hebrew |
|---|---|---|
| Home | [`index.html`](index.html) | [`index-he.html`](index-he.html) |
| Privacy Policy | [`privacy.html`](privacy.html) | [`privacy-he.html`](privacy-he.html) |
| Terms of Use | [`terms.html`](terms.html) | [`terms-he.html`](terms-he.html) |
| Support | [`support.html`](support.html) | [`support-he.html`](support-he.html) |

These URLs are used in the app's App Store metadata (`apps/app/store.config.json` in
[ShoPork/PlansPreview](https://github.com/ShoPork/PlansPreview)): `privacyPolicyUrl`, `supportUrl`
and `marketingUrl`.

## How it's built

Plain, self-contained HTML with one shared stylesheet (`style.css`, light and dark mode, mobile
friendly). No build step and no scripts. Hebrew pages use `dir="rtl"`; every page links to its other
language. `.nojekyll` makes GitHub Pages serve the files as they are.

## Editing

- Edit the HTML directly. Keep the English and Hebrew pages in sync, and update the effective date on
  the privacy policy / terms when their content changes.
- The privacy policy describes only what the app really does (see `docs/SPEC.md`,
  `docs/ARCHITECTURE.md` and `supabase/` in the app repo). If the app adds analytics, crash
  reporting, ads, a new service provider or in-app account deletion, update the policy in the same
  release.
- Never push to `main`: open a pull request.
