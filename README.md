# YU JIXUN website

The source for [fundive.fun](https://fundive.fun/). This is a small static site served through Hugo. The existing GitHub Actions workflow publishes it to GitHub Pages whenever `main` changes.

## Preview locally

```sh
cd static && python3 -m http.server 4173
```

Then open `http://localhost:4173/`.

## Pages and files

- `static/index.html`: developer app collection and featured app
- `static/cloudmusic/index.html`: Cloud Music features and native screenshot gallery
- `static/about/index.html`: developer information, support email, and expandable FAQs
- `static/privacypolicy/index.html`: stable privacy directory, complete Cloud Music policy, and website privacy
- `static/cloudmusic/privacy/index.html`: direct Cloud Music policy for app-specific links
- `static/posts/`: redirects for old article URLs
- `static/assets/`: shared styles, small navigation script, and artwork
- `static/CNAME` and `static/app-ads.txt`: existing domain and ads verification

The app icon and older artwork in `static/assets/app/` come from the public listing for Cloud Music Player - Listener (App Store ID 1054011814). `static/assets/app/v6-7/` contains compressed WebP previews from the developer’s version 6.7 screenshot set, plus the original CarPlay capture. The current previews are resized native UIKit captures from the verified 2026-10-07 batch. The CarPlay poster combines the authentic CarPlay capture with marketing text. All use an example library and selected themes; they do not promise included music. They do not represent a bundled music catalog. Refresh these assets when the interface changes.

The cloud service marks in `static/assets/clouds/` are stored locally. Sources: [Google Drive product logo](https://developers.google.com/workspace/drive/api/guides/branding), [Dropbox brand logo](https://brand.dropbox.com/logo), and [Microsoft OneDrive icon](https://commons.wikimedia.org/wiki/File:Microsoft_OneDrive_Icon_(2025_-_present).svg).

## Stable URLs and adding an app

Keep `/`, `/cloudmusic/`, `/about/`, `/privacypolicy/` and `/posts/` legacy redirects working. Existing App Store marketing, support, and privacy URLs remain valid. `/privacypolicy/` includes the full Cloud Music disclosure so old app versions do not land on a directory alone. The dedicated policy URL is `/cloudmusic/privacy/`; existing apps do not need to change links.

For a new app, choose a permanent slug, add its detail page and `/<slug>/privacy/`, and list it on the homepage and privacy directory. Base its policy on that app’s verified data practices; do not copy Cloud Music’s SDK claims as a universal policy. Keep existing slugs stable after display names change. Update sitemap.xml and support content. App Store privacy labels must be completed separately for each app. Cloud Music disclosure currently appears both at the legacy policy URL and the dedicated URL; update both together when its data practices change.

Website galleries display twelve iPhone captures; CarPlay uses the original landscape capture in its own full-width feature panel. The iPad showcase was removed at the developer’s request; do not re-add iPad screenshot sections without a new request. The app still supports iPad.

The Cloud Music detail page leads with the native Player and Songs screenshots. On mobile, the images appear before the headline; the complete twelve-image gallery follows the hero before the feature descriptions.


## October 15, 2026 preview refresh

`static/assets/app/v6-7-7/` contains proportionally resized WebP framebuffer captures from the unchanged 6.7.7 screenshot edition: the real letter rail with a temporary 60-song example library and the player with complete aspect-fit artwork. These are explicitly labelled as previews of the upcoming update while the verified public App Store version is 6.7.5. The new feature card and FAQ explain the 50-song threshold, title/artist sorting, multiple initials, and search hiding. Do not replace preview wording with availability claims until release is verified. The full-size captures, source app and layout evidence stay in the Cloud Music QA workspace; app code, private QA libraries and build artifacts are not part of this website repository.


## Thailand Expat Assistant — November 6, 2026

The app collection now includes Thailand Expat Assistant (外籍居民助手), currently in internal testing. Stable pages are `/thailand-expat-assistant/`, `/thailand-expat-assistant/support/` and `/thailand-expat-assistant/privacy/`. Privacy choices are at the policy’s `#choices` anchor, with Chinese at `#zh-choices`. The dedicated English and Simplified Chinese policy is based on the app’s on-device records/OCR, optional native REST Firebase Authentication/Firestore usage summaries and text feedback, user-confirmed email photos, Apple location/geocoding, public GitHub reference downloads, Frankfurter requests and user-directed exports. No personal screenshots, private app source, credentials, or app build artifacts are published. The elephant icon is the app’s branding asset. Cloud Music’s privacy disclosures and existing URLs remain separate. App Store privacy labels must still be completed separately.

The shared website header and footer use **App Support**, with no personal-name badge. Developer identity and contact details remain in the relevant legal and about content.

## Cloud Music 6.8.2 — November 22, 2026
The current Cloud Music content describes the released 6.8.2 feature set. New native, ad-free screenshot-edition captures live in static/assets/app/v6-8-2/; full resolution captures, source hashes, isolated fixture metadata, and capture-only harness changes are retained in the Cloud Music website-update evidence folder, not in this public repository. Covers can be selected, manually cropped, confirmed, and saved for individual songs. The custom equalizer has its own ten-band editor. Privacy disclosures at both stable URLs include photo selection, camera use, and local artwork storage. The older dated asset folders are retained as historical assets. These screenshots use example data and do not represent included music or changes to a production app binary.
