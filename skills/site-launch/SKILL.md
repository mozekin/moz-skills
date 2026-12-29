---
name: site-launch
description: Public websites and SEO. Open this first, even if the task looks routine, before building, redesigning or launching a public website or landing page, or changing its SEO, analytics, cookie consent, contact forms or accessibility. Makes sure visitors can use it, search engines can read it and enquiries arrive. For checking copy and claims use true-claims; for the release pipeline use prove-the-deploy.
---

# Site launch

A site has one job per page. Decide what the visitor should do next, then remove what gets in the way.

## Collect the facts before designing

Business name, contact details, area served, hours, licence or company numbers, prices, real photos, real reviews. List what's missing and ask. Never fill a gap with something plausible (see true-claims).

## Improving a site that already exists

Record what works before touching it:
- Every address that gets visits or links. Keep it, or redirect it permanently to its closest match.
- Pages that rank, with their titles and main wording.
- Analytics events and advertising conversions. A redesign that loses these hides its own results.
- The enquiry path, timed from first tap to finished.

## Rules

### Test signed out, in a private window
- **Seen:** a landing page video never played for new visitors. The sign-in check covered video files too, so signed-out visitors were redirected.
- **Check:** look for any redirect or refused file on every public page.

### Make cookie choices work straight away
- **Seen:** pressing Accept did nothing until the next page load, because the code pushed `'consent'`, `'update'` and the settings to `dataLayer` as three separate items, which Google's tag ignores. Calling `gtag('consent', 'update', {...})` fixed it.
- **Check:** accept, reject and ignore the banner, watching what's sent each time. Ignoring it counts as no: nothing optional loads until someone accepts. The same goes for "reject" and for the browser's Global Privacy Control signal.

### Keep private links out of analytics
- **Seen:** sign-in tokens from emailed links could end up in page view reports.
- Remove tokens and emails from the address before any tracking runs.

### Confirm enquiries arrive
Send the form for real and find the message in the inbox, spam folder included. Show a clear success message, keep a stored copy in case email fails, and add spam protection that doesn't block people.

### Help search engines and link previews
- The main text is in the HTML the server sends, not added later by script.
- Each page has its own title, description, preferred address and one main heading.
- The sitemap lists only live pages, and missing pages return a real 404.
- Structured data repeats only what visitors can see.
- Test sites sit behind a password or carry `noindex`. Don't block them in `robots.txt` as well, because search engines then can't see the `noindex`. Confirm it's gone from the live site.
- Shared links show the right title and image.

### Make it usable by everyone
- Complete the main task using only a keyboard, and always see where you are.
- Give text a contrast of at least 4.5 to 1. Large text (24 px, or about 19 px bold), icons and field borders need 3 to 1.
- Label every field, name every icon button, and describe images that carry meaning.
- Don't rely on colour alone, and respect the reduced motion setting.

### Hold a real phone
Check one-handed use, that the keyboard doesn't cover the form, and that calling is one tap for a local business.

### Use one set of design values
Define colours, spacing and type once, and have the site and the app read from it. If customers can add their own brand colour, work out readable text colours from it instead of hoping.

## Launch day

1. Domain works with and without `www`, always over HTTPS.
2. Prices, phone numbers and legal pages are read aloud by someone who knows them.
3. A real enquiry or purchase goes through from start to finish.
4. Analytics shows that visit once.
5. Uptime checks and error reporting are on.
6. The way back to the old site is written down.

## Finish

Report each check as done, failed or not tried, with the page. List what the owner still needs to supply. If the project's rules say not to run live checks or send test forms, list the steps for the person to run instead.
