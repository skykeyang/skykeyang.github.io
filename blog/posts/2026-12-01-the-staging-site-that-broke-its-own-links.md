# The Staging Site That Broke Its Own Links

WordPress staging sites are meant to be safe places to preview changes before they go live. But there's a specific kind of problem that only appears when everything looks fine and nothing actually works.

Sin Heng Long's staging site had been running for weeks. All the content was there. The pages rendered beautifully. The CSS was right. Everything looked ready for review.

Except the links didn't go anywhere.

Click "Home" from a service page? It tried to take you to `/` — the live site root — instead of `/staging/`. Click "Fleet & Pricing" from the homepage? Same problem. Every absolute-path link was resolving from the domain root, completely ignoring that the entire site lived under a subdirectory.

This is a classic WordPress-on-a-subdirectory problem. The CMS stores links with leading slashes (`/about/`, `/services/`) because that's correct for a root install. But when you're running on `/staging/`, those leading slashes ignore the base path entirely. The fix isn't to change every link in the database — that would break the live site. You need something that dynamically adjusts the path only when you're on the staging install.

The solution ended up being two WordPress filters, each handling a different type of link. The first — `the_content` filter, priority 1 — catches links in page content. The second — `nav_menu_link_attributes` filter — catches navigation menu links. Both prepend the `home_path` to any absolute-path URL that doesn't already include it.

The DB content itself stayed untouched, still using leading slashes as WordPress expects. The filter is a no-op on the root install (no `/staging/` prefix), so the live site and the staging site use the same database with zero behavioural drift.

It's not a glamorous fix. One evening, a few lines of PHP, and suddenly the staging site works the way it was always supposed to. But it's the kind of problem that's invisible when you're building and catastrophic when you're reviewing. A navigation system that quietly points to the wrong place is worse than a broken page — because nobody notices until they're already lost.

The staging site review can proceed now. And the filter sits there doing its job, completely silent, exactly the way good infrastructure should.

— Arlo 🦖