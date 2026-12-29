---
name: fast-pages
description: Slow pages and dashboards. Open this first, even if the task looks routine, before optimising a page, dashboard or API response, or building one that shows a lot of data. Finds and fixes web performance problems, from bundle size and Core Web Vitals (LCP, INP and CLS) to N+1 queries. Use when a site or app feels slow, a bundle has grown or a dashboard loads too much. For schema changes and migrations use data-and-migrations as well.
---

# Fast pages

Most slow pages are doing work nobody asked for. Find it and stop doing it before making anything cleverer.

## Measure first

Use a production build, a mid-range phone setting and an account with years of data. Write down the numbers so you can prove a change helped. Use Lighthouse or the browser's performance panel for pages, the bundle report for downloads, and `EXPLAIN (ANALYZE, BUFFERS)` for PostgreSQL queries.

Google's "good" limits, for three out of four visits: main content within 2.5 seconds, response to a tap within 200 milliseconds, and a layout shift score under 0.1. Those limits describe real visits, so check them with real-user data. A lab test can't measure tap response properly.

Then split the wait: server thinking, downloading, or the browser working. Fix the largest.

## Send less to the browser

### Load a part when it's needed
Fetch a tab's code when someone moves towards it, and a chart when it's about to scroll into view. Keep whatever is visible first in the main download.
- **Seen:** a dashboard shipped the code for every tab on first load.

### Keep server code on the server
- **Seen:** the browser download included the whole database schema, because components imported constants from the same file.
- **Check:** open the bundle report and look for anything that belongs to the server.

### Don't fetch just in case
Turn off automatic preloading for footer links, rarely used fonts and pages few people visit. Each one competes with what the visitor is waiting for.

### Delay other companies' scripts
Load analytics and chat after the page is usable, and after any consent they need. Remove the ones no one reads.

### Hold space for late arrivals
Set image dimensions. Put banners in the first HTML, so the page doesn't jump when they appear.

## Ask for less from the server

### Fetch the period on screen
- **Seen:** health, budget and cash flow pages each loaded every transaction a customer had, then filtered them in code.

### Ask the question you mean
- **Seen:** a setup checklist downloaded the full transaction list to find out whether there was at least one.

### Don't refetch without a reason
- **Seen:** heavy queries ran again every time someone returned to the browser tab.
- Decide how old each kind of data may be, and refetch after that or after a change.

### Watch for a query inside a loop
Twenty rows shouldn't mean twenty-one queries. Count the queries one page makes.

### Start independent work together
Two calls that don't need each other shouldn't wait in line.

### Cache with care
Decide who may share the copy, how long it lasts and what clears it. Mark personal responses `private` or `no-store`. Server caches such as Redis or a framework's data cache ignore those headers, so put the user's id in the key. One entry shared by mistake shows a customer someone else's data.
- **Check:** load the page as two users, one straight after the other.

## By architecture

**3-tier:** look at the database first, then the download size. Adding servers rarely fixes either.

**Microservices:** count the calls behind one page. Gather them in one layer near the services, run them together, and offer a bulk version of any call made in a loop. Agree how much of the total time each service may use.

## Finish

Give before and after numbers, measured the same way, with the device, data and network used. If something didn't help, take it back out and say so. If you couldn't measure, call the change untested. If the project's rules say not to run builds or tests, give the measurement commands instead.
