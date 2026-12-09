# Cost Guesser

Cost Guesser is a free daily price guessing game at [costguesser.com](https://costguesser.com/). Guess five prices, use higher/lower clues, and try to solve as many items as possible in the fewest guesses.

This is a static website. The complete gameplay, styles, question catalogue, illustrations, embedded product images, synthesized music and sound effects are included in `index.html`. Publishing the game requires no package installation, build step, server application or database.

## Files to publish

Keep these files together in the directory your host publishes:

| File | Purpose |
| --- | --- |
| `index.html` | Complete game and homepage search/sharing metadata. |
| `about.html` | Current rules, reference-price explanation and contact details. |
| `privacy.html` | Storage, analytics and privacy information. |
| `favicon.png` | Square site icon for browsers and search engines. |
| `favicon.ico` | Additional browser icon format. |
| `apple-touch-icon.png` | Icon for supported home-screen bookmarks. |
| `og-image.png` | Preview image when the site link is shared. |
| `robots.txt` | Crawler instructions and sitemap location. |
| `sitemap.xml` | Canonical public page URLs. |
| `README.md` | This owner and publishing guide. |

The favicon and sharing images are separate files referenced by the HTML. Keep their filenames and URLs consistent with the page metadata.

## Publish through the existing GitHub setup

1. Back up the current published files or make a Git commit before replacing them.
2. Copy the release files into the same published directory as the existing `index.html`. If the host publishes a folder such as `docs`, put the files there. Copy the files themselves rather than adding an extra enclosing folder to the URL.
3. Preserve the existing `CNAME`, custom-domain settings, DNS records, deployment workflow and other hosting configuration. This release does not require a change to the host or domain.
4. Commit the updated files and let the existing deployment finish.
5. Open [costguesser.com](https://costguesser.com/) and check the live release. If an older page appears, reload the page and check that the latest deployment completed successfully.

The metadata and internal page links target the root of `https://costguesser.com/`. If you intentionally move the site to another domain or a subdirectory, update canonical URLs, metadata, navigation links, the sitemap and the production analytics hostname check together.

You can open `index.html` locally to try the game. Browser storage, sharing permissions and absolute website links can behave differently when a page is opened as a local file. Use the live HTTPS site for the final check.

## Rules and scoring

- Each daily challenge contains **five items**, with **six guesses per item**.
- **Go higher** means the reference price is above the estimate; **go lower** means it is below.
- A guess within **about 2%** counts as solved. Precisely, an accepted estimate is from `referencePrice / 1.02` through `referencePrice * 1.02`, inclusive.
- Solving the item or using all six attempts reveals its reference price and source. A missed item still lets the player continue.
- Results record items solved, total guesses and first-try solves. Personal bests compare more solved items first, then fewer total guesses. There is no speed timer or shared online leaderboard.
- Inputs support cents, correctly grouped commas, and `k`, `m`, `b` or `t` suffixes. Invalid inputs and repeated numeric guesses do not consume an attempt.
- Current-item guesses stay visible. The completed result includes an expandable review of all five items and a shareable summary without answers.

## Daily challenge, practice and saves

The game opens into the daily challenge. A new set is available at **00:00 UTC**. The same catalogue version and UTC date produce the same ordered daily set for every player.

Practice unlocks after all five of the current day's items have been resolved, including any missed items. At the next UTC date, the new daily must be completed to unlock practice again. Practice results stay separate from daily records and streaks.

A streak counts daily challenges completed on consecutive UTC dates; solving every item is not required. The current streak remains available during the following day while that day's challenge is still unfinished.

Progress and records save in the current browser using `localStorage`. Refreshing restores a valid saved run. There is no account or cross-device sync. Clearing site data, switching browsers or moving between the local file and live site can result in a different save. When persistent storage is blocked, gameplay can continue for the session, but progress may be lost when the page closes.

Retry-game data uses the `costguesser.v3.` namespace. Sound preferences use `costguesser.audio.v1`. Earlier game versions' storage keys are left in place; old scoring formats are not converted into the current retry results.

## Music, effects and accessibility

Music and sound effects are synthesized in the browser with the Web Audio API. No separate audio files are required. Sound starts after a player interaction, subject to browser permissions.

The header speaker button provides independent music/effect toggles and a master volume control. Preferences save in the browser. Audio pauses when the page is hidden; background music also pauses on the completed result screen. If audio is blocked or unavailable, the visual game remains playable.

Wrong guesses show an immediate directional overlay, a persistent written clue and an entry in the visible guess history. Reduced-motion preferences suppress motion while preserving the written feedback. A submitted guess does not deliberately scroll the player down the page; advancing can bring the game back upward if it is out of view.

## Maintain the price catalogue

The current release contains **27 reference-price questions**, so items will recur. Expand the catalogue with carefully specified questions to keep the daily selection varied.

In `index.html`, search for `window.CostGuesserProducts`. Follow an existing question's structure. Each new record should have a unique ID, a positive USD price, the exact item/configuration, relevant date, price basis, explanatory text and a supporting source URL. Use the item text to identify the answer precisely; preserve source and image-credit fields where present.

Questions use fixed reference prices. Some refer to a historical launch, fee schedule or auction; historical dollar amounts are not adjusted for inflation. Keep an existing question's ID, price and price basis stable. Treat a later price, another model or a different sale as a new question with a new ID.

Do not expose the answer, explanatory reveal text or a price-bearing source URL before the guess. Check any new imagery's usage terms separately; the presence of an image in the code is not a blanket asset licence.

Changing question IDs or `CATALOG_VERSION` can change the daily schedule and saved-run keys. Plan catalogue releases around a UTC day boundary, and verify that the same date produces the same five items before publishing. Visual or metadata-only changes do not need a catalogue-version change.

## Search and sharing

Keep the homepage title and description accurate, the canonical URL consistent, the `WebSite` name set to Cost Guesser, and the favicon and social image publicly accessible.

The sitemap should list the canonical public pages that exist. Use accurate `lastmod` dates when included. A rotating challenge does not require invented daily page URLs. `robots.txt` should allow crawling of the public pages and assets and point to `https://costguesser.com/sitemap.xml`.

After a meaningful update, use [Google Search Console](https://search.google.com/search-console/) to inspect the homepage and request indexing. You can also submit the sitemap there. Google chooses the final search title, snippet, site name and icon; updates can take days or weeks and do not guarantee a ranking position. See Google's [recrawling guidance](https://developers.google.com/search/docs/crawling-indexing/ask-google-to-recrawl) and [sitemap guidance](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap).

## Analytics, contact and advertising

The existing Google Analytics 4 measurement ID is `G-EMFR4V18DL`. The analytics loader runs on `costguesser.com` and `www.costguesser.com`; local files and other preview hostnames do not load that tracker. Preserve the existing Search Console verification token unless the owner intentionally changes the verified property. Keep `privacy.html` accurate whenever tracking or storage changes.

The public contact address carried forward from the existing site is `hello@costguesser.com`. Confirm that this inbox is monitored, and update the About and Privacy pages together if it changes.

This release adds no advertising scripts and supplies no `ads.txt` file. To use AdSense later, connect the site with the real publisher details supplied in the owner's account and complete Google's site review. Ads cannot appear until the site is approved. Add any `ads.txt` entry from the actual account instead of copying an example publisher ID, and update the privacy and consent setup for the advertising configuration. Follow Google's [site setup instructions](https://support.google.com/adsense/answer/7584263?hl=en) and [ads.txt guide](https://support.google.com/adsense/answer/12171612?hl=en).

## Quick check after publishing

Open the live site on a phone and desktop. Confirm that a wrong guess clearly shows higher/lower feedback and remains in the history; that a solve or sixth miss reveals the answer and permits the next item; and that completing the five items unlocks practice. Check that refreshing restores progress, sound controls work after interaction, and About, Privacy, icons and the share image load from their public URLs.

Use a separate browser profile for a full test run if you want to preserve your own daily result. Listen on a physical phone as well as a computer: hardware mute switches, browser audio permissions and the software keyboard can affect the experience.
