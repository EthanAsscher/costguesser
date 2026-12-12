Cost Guesser search update

The site folder contains three web pages. The homepage is based on the saved
Cost Guesser source from 9 December 2026. If that matches the version you
host, place the three HTML files in the site's root alongside its existing
images and privacy page. Keep your hosting configuration and other assets.

If you have edited the live homepage since that version, review homepage.patch
from the root of your current checkout with "git apply --check homepage.patch"
and apply it with "git apply homepage.patch" after review. This lets you
integrate the homepage edits into newer game code. Compare about.html with
your current About page before replacing it, including any site-specific tags.
If you maintain a sitemap, add the URL of the new guide.

query-map.csv covers the 40 queries you supplied. It belongs with your site
notes. Only the HTML pages are for publishing.

After release, check the homepage and guide in Search Console URL Inspection.
For each priority query, compare clicks, impressions, CTR and average position
over equal periods and open the Pages tab to see which URL was shown.
