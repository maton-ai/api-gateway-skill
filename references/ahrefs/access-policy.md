# Ahrefs access policy

An access policy limits which endpoints Ahrefs connections may call through Maton. Change it only when the user asks; see the Connections section of SKILL.md. Also at https://docs.maton.ai/ahrefs#permissions.

## Read-only access policy

The rules the Maton console saves when the user picks **Read** for Ahrefs: its 163 read-only endpoints. Endpoints Maton has found to return credentials, start jobs, or spend credits are left out; a few reads that can change state or return a secret depending on their parameters stay in, and their descriptions say how. Save them as `policy.json` and pass `--access-policy-file policy.json` to `maton connection create` or `maton connection update`; trim or extend them when the user wants narrower or wider access.

```bash
maton connection create ahrefs --access-policy-file policy.json
maton connection update {connection_id} --access-policy-file policy.json
```

```json
{
  "allow": [
    {"method": "POST", "path": "v3/batch-analysis/batch-analysis"},
    {"method": "GET", "path": "v3/bot-analytics/crawled-pages"},
    {"method": "GET", "path": "v3/bot-analytics/crawled-pages-by-crawler"},
    {"method": "GET", "path": "v3/bot-analytics/crawler-categories"},
    {"method": "GET", "path": "v3/bot-analytics/crawlers"},
    {"method": "GET", "path": "v3/bot-analytics/stats"},
    {"method": "GET", "path": "v3/bot-analytics/status-codes"},
    {"method": "GET", "path": "v3/brand-radar/ai-responses"},
    {"method": "POST", "path": "v3/brand-radar/ai-responses"},
    {"method": "POST", "path": "v3/brand-radar/citations-history"},
    {"method": "POST", "path": "v3/brand-radar/citations-overview"},
    {"method": "GET", "path": "v3/brand-radar/cited-domains"},
    {"method": "POST", "path": "v3/brand-radar/cited-domains"},
    {"method": "GET", "path": "v3/brand-radar/cited-pages"},
    {"method": "POST", "path": "v3/brand-radar/cited-pages"},
    {"method": "GET", "path": "v3/brand-radar/impressions-history"},
    {"method": "POST", "path": "v3/brand-radar/impressions-history"},
    {"method": "GET", "path": "v3/brand-radar/impressions-overview"},
    {"method": "POST", "path": "v3/brand-radar/impressions-overview"},
    {"method": "GET", "path": "v3/brand-radar/mentions-history"},
    {"method": "POST", "path": "v3/brand-radar/mentions-history"},
    {"method": "GET", "path": "v3/brand-radar/mentions-overview"},
    {"method": "POST", "path": "v3/brand-radar/mentions-overview"},
    {"method": "GET", "path": "v3/brand-radar/sov-history"},
    {"method": "POST", "path": "v3/brand-radar/sov-history"},
    {"method": "GET", "path": "v3/brand-radar/sov-overview"},
    {"method": "POST", "path": "v3/brand-radar/sov-overview"},
    {"method": "POST", "path": "v3/brand-radar/topics"},
    {"method": "POST", "path": "v3/brand-radar/web-pages"},
    {"method": "POST", "path": "v3/competitive-analysis/content-gap"},
    {"method": "POST", "path": "v3/competitive-analysis/link-intersect-refdomains"},
    {"method": "POST", "path": "v3/competitive-analysis/link-intersect-refpages"},
    {"method": "GET", "path": "v3/content-helper/topics"},
    {"method": "GET", "path": "v3/gsc/anonymous-queries"},
    {"method": "GET", "path": "v3/gsc/ctr-by-position"},
    {"method": "GET", "path": "v3/gsc/keyword-history"},
    {"method": "GET", "path": "v3/gsc/keywords"},
    {"method": "GET", "path": "v3/gsc/metrics-by-country"},
    {"method": "GET", "path": "v3/gsc/page-history"},
    {"method": "GET", "path": "v3/gsc/pages"},
    {"method": "GET", "path": "v3/gsc/pages-history"},
    {"method": "GET", "path": "v3/gsc/performance-by-device"},
    {"method": "GET", "path": "v3/gsc/performance-by-position"},
    {"method": "GET", "path": "v3/gsc/performance-history"},
    {"method": "GET", "path": "v3/gsc/positions-history"},
    {"method": "GET", "path": "v3/keywords-explorer/matching-terms"},
    {"method": "GET", "path": "v3/keywords-explorer/overview"},
    {"method": "GET", "path": "v3/keywords-explorer/related-terms"},
    {"method": "GET", "path": "v3/keywords-explorer/search-suggestions"},
    {"method": "GET", "path": "v3/keywords-explorer/service-notices"},
    {"method": "GET", "path": "v3/keywords-explorer/volume-by-country"},
    {"method": "GET", "path": "v3/keywords-explorer/volume-history"},
    {"method": "GET", "path": "v3/management/brand-radar-prompts"},
    {"method": "GET", "path": "v3/management/brand-radar-reports"},
    {"method": "GET", "path": "v3/management/keyword-list-keywords"},
    {"method": "GET", "path": "v3/management/keyword-lists"},
    {"method": "GET", "path": "v3/management/locations"},
    {"method": "GET", "path": "v3/management/project-competitors"},
    {"method": "GET", "path": "v3/management/project-keywords"},
    {"method": "GET", "path": "v3/management/projects"},
    {"method": "GET", "path": "v3/public/crawler-ip-ranges"},
    {"method": "GET", "path": "v3/public/crawler-ips"},
    {"method": "GET", "path": "v3/public/domain-rating-free"},
    {"method": "POST", "path": "v3/public/domain-rating-free"},
    {"method": "GET", "path": "v3/public/domain-rating-top-domains"},
    {"method": "GET", "path": "v3/rank-tracker/competitors-domains"},
    {"method": "GET", "path": "v3/rank-tracker/competitors-overview"},
    {"method": "GET", "path": "v3/rank-tracker/competitors-pages"},
    {"method": "GET", "path": "v3/rank-tracker/competitors-stats"},
    {"method": "GET", "path": "v3/rank-tracker/overview"},
    {"method": "GET", "path": "v3/rank-tracker/serp-overview"},
    {"method": "GET", "path": "v3/serp-overview/serp-overview"},
    {"method": "GET", "path": "v3/site-audit/issues"},
    {"method": "GET", "path": "v3/site-audit/page-content"},
    {"method": "GET", "path": "v3/site-audit/page-explorer"},
    {"method": "GET", "path": "v3/site-audit/projects"},
    {"method": "GET", "path": "v3/site-explorer/ai-responses-count"},
    {"method": "GET", "path": "v3/site-explorer/all-backlinks"},
    {"method": "GET", "path": "v3/site-explorer/anchors"},
    {"method": "GET", "path": "v3/site-explorer/backlinks-stats"},
    {"method": "GET", "path": "v3/site-explorer/broken-backlinks"},
    {"method": "GET", "path": "v3/site-explorer/crawled-pages"},
    {"method": "GET", "path": "v3/site-explorer/domain-rating"},
    {"method": "GET", "path": "v3/site-explorer/domain-rating-history"},
    {"method": "GET", "path": "v3/site-explorer/keyword-lists"},
    {"method": "GET", "path": "v3/site-explorer/keywords-history"},
    {"method": "GET", "path": "v3/site-explorer/linked-anchors-external"},
    {"method": "GET", "path": "v3/site-explorer/linked-anchors-internal"},
    {"method": "GET", "path": "v3/site-explorer/linkeddomains"},
    {"method": "GET", "path": "v3/site-explorer/metrics"},
    {"method": "GET", "path": "v3/site-explorer/metrics-by-country"},
    {"method": "GET", "path": "v3/site-explorer/metrics-history"},
    {"method": "GET", "path": "v3/site-explorer/organic-competitors"},
    {"method": "GET", "path": "v3/site-explorer/organic-keywords"},
    {"method": "GET", "path": "v3/site-explorer/outlinks-stats"},
    {"method": "GET", "path": "v3/site-explorer/pages-by-backlinks"},
    {"method": "GET", "path": "v3/site-explorer/pages-by-internal-links"},
    {"method": "GET", "path": "v3/site-explorer/pages-by-traffic"},
    {"method": "GET", "path": "v3/site-explorer/pages-history"},
    {"method": "GET", "path": "v3/site-explorer/paid-pages"},
    {"method": "GET", "path": "v3/site-explorer/refdomains"},
    {"method": "GET", "path": "v3/site-explorer/refdomains-history"},
    {"method": "GET", "path": "v3/site-explorer/top-pages"},
    {"method": "GET", "path": "v3/site-explorer/total-search-volume-history"},
    {"method": "POST", "path": "v3/site-explorer/traffic-audience-overlap"},
    {"method": "POST", "path": "v3/site-explorer/traffic-channels"},
    {"method": "POST", "path": "v3/site-explorer/traffic-chart"},
    {"method": "POST", "path": "v3/site-explorer/traffic-competitor-overlap"},
    {"method": "POST", "path": "v3/site-explorer/traffic-geography"},
    {"method": "POST", "path": "v3/site-explorer/traffic-landing-pages"},
    {"method": "POST", "path": "v3/site-explorer/traffic-metrics"},
    {"method": "POST", "path": "v3/site-explorer/traffic-page-classifications"},
    {"method": "POST", "path": "v3/site-explorer/traffic-previous-pages"},
    {"method": "POST", "path": "v3/site-explorer/traffic-previous-websites"},
    {"method": "POST", "path": "v3/site-explorer/traffic-referring-pages"},
    {"method": "POST", "path": "v3/site-explorer/traffic-referring-subdomains"},
    {"method": "POST", "path": "v3/site-explorer/traffic-referring-websites"},
    {"method": "POST", "path": "v3/site-explorer/traffic-search-terms"},
    {"method": "POST", "path": "v3/site-explorer/traffic-sources"},
    {"method": "POST", "path": "v3/site-explorer/traffic-top-pages"},
    {"method": "POST", "path": "v3/site-explorer/traffic-utm-params"},
    {"method": "GET", "path": "v3/site-explorer/url-rating-history"},
    {"method": "GET", "path": "v3/social-media/activity-history"},
    {"method": "GET", "path": "v3/social-media/authors"},
    {"method": "GET", "path": "v3/social-media/channel-metrics"},
    {"method": "GET", "path": "v3/social-media/channels"},
    {"method": "GET", "path": "v3/social-media/post-metrics"},
    {"method": "GET", "path": "v3/social-media/posts"},
    {"method": "GET", "path": "v3/subscription-info/limits-and-usage"},
    {"method": "GET", "path": "v3/web-analytics/browser-versions"},
    {"method": "GET", "path": "v3/web-analytics/browser-versions-chart"},
    {"method": "GET", "path": "v3/web-analytics/browsers"},
    {"method": "GET", "path": "v3/web-analytics/browsers-chart"},
    {"method": "GET", "path": "v3/web-analytics/chart"},
    {"method": "GET", "path": "v3/web-analytics/cities"},
    {"method": "GET", "path": "v3/web-analytics/cities-chart"},
    {"method": "GET", "path": "v3/web-analytics/continents"},
    {"method": "GET", "path": "v3/web-analytics/continents-chart"},
    {"method": "GET", "path": "v3/web-analytics/countries"},
    {"method": "GET", "path": "v3/web-analytics/countries-chart"},
    {"method": "GET", "path": "v3/web-analytics/devices"},
    {"method": "GET", "path": "v3/web-analytics/devices-chart"},
    {"method": "GET", "path": "v3/web-analytics/entry-pages"},
    {"method": "GET", "path": "v3/web-analytics/entry-pages-chart"},
    {"method": "GET", "path": "v3/web-analytics/exit-pages"},
    {"method": "GET", "path": "v3/web-analytics/exit-pages-chart"},
    {"method": "GET", "path": "v3/web-analytics/languages"},
    {"method": "GET", "path": "v3/web-analytics/languages-chart"},
    {"method": "GET", "path": "v3/web-analytics/operating-systems"},
    {"method": "GET", "path": "v3/web-analytics/operating-systems-chart"},
    {"method": "GET", "path": "v3/web-analytics/operating-systems-versions"},
    {"method": "GET", "path": "v3/web-analytics/operating-systems-versions-chart"},
    {"method": "GET", "path": "v3/web-analytics/referrers"},
    {"method": "GET", "path": "v3/web-analytics/referrers-chart"},
    {"method": "GET", "path": "v3/web-analytics/source-channels"},
    {"method": "GET", "path": "v3/web-analytics/source-channels-chart"},
    {"method": "GET", "path": "v3/web-analytics/sources"},
    {"method": "GET", "path": "v3/web-analytics/sources-chart"},
    {"method": "GET", "path": "v3/web-analytics/stats"},
    {"method": "GET", "path": "v3/web-analytics/top-pages"},
    {"method": "GET", "path": "v3/web-analytics/top-pages-chart"},
    {"method": "GET", "path": "v3/web-analytics/utm-params"},
    {"method": "GET", "path": "v3/web-analytics/utm-params-chart"}
  ],
  "deny": []
}
```

## Endpoints

The read endpoints in this policy are listed with descriptions at https://docs.maton.ai/ahrefs#permissions. To narrow or widen access, change the rules above; a path is relative to the app, and `{id}` matches one path segment.

## Endpoints

The Ahrefs endpoints Maton has reviewed, each marked read or write, for building custom rules. Paths are relative to the app, as in an access policy; `{id}` matches one path segment.

| Method | Path | Access | Resource | Description |
| --- | --- | --- | --- | --- |
| POST | v3/batch-analysis/batch-analysis | read | batch analysis | Compares SEO, backlink, and search traffic metrics across multiple URLs or domains in one request. |
| GET | v3/bot-analytics/crawled-pages | read | bot analytics | Lists pages requested by bots in a Bot Analytics project and summarizes bot activity by page. |
| GET | v3/bot-analytics/crawled-pages-by-crawler | read | bot analytics | Lists which bots requested each page in a Bot Analytics project, with one row per page and bot. |
| GET | v3/bot-analytics/crawler-categories | read | bot analytics | Groups bot requests to a Bot Analytics project by crawler category. |
| GET | v3/bot-analytics/crawlers | read | bot analytics | Lists bots that requested pages in a Bot Analytics project and summarizes their activity by bot. |
| GET | v3/bot-analytics/stats | read | bot analytics | Summarizes bot traffic to a project from server or CDN logs. |
| GET | v3/bot-analytics/status-codes | read | bot analytics | Groups bot requests to a Bot Analytics project by the HTTP status code returned. |
| GET | v3/brand-radar/ai-responses | read | brand radar | Returns the prompts and AI responses that mention your brand or its competitors, with cited sources. |
| POST | v3/brand-radar/ai-responses | read | brand radar | Returns the prompts and AI responses that mention your brand or its competitors, with cited sources. |
| POST | v3/brand-radar/citations-history | read | brand radar | Every entity provided in `brands` (and `competitors`, when applicable) must include at least one value in `url_groups`. |
| POST | v3/brand-radar/citations-overview | read | brand radar | Every entity provided in `brands` (and `competitors`, when applicable) must include at least one value in `url_groups`. |
| GET | v3/brand-radar/cited-domains | read | brand radar | Lists domains cited in AI responses that mention your brand or its competitors. |
| POST | v3/brand-radar/cited-domains | read | brand radar | Lists domains cited in AI responses that mention your brand or its competitors. |
| GET | v3/brand-radar/cited-pages | read | brand radar | Lists pages cited in AI responses that mention your brand or its competitors. |
| POST | v3/brand-radar/cited-pages | read | brand radar | Lists pages cited in AI responses that mention your brand or its competitors. |
| GET | v3/brand-radar/impressions-history | read | brand radar | Tracks impressions for your brand and its competitors in AI responses over time. |
| POST | v3/brand-radar/impressions-history | read | brand radar | Tracks impressions for your brand and its competitors in AI responses over time. |
| GET | v3/brand-radar/impressions-overview | read | brand radar | Counts impressions for your brand and its competitors in AI responses. |
| POST | v3/brand-radar/impressions-overview | read | brand radar | Counts impressions for your brand and its competitors in AI responses. |
| GET | v3/brand-radar/mentions-history | read | brand radar | Tracks mentions of your brand and its competitors in AI responses over time. |
| POST | v3/brand-radar/mentions-history | read | brand radar | Every entity provided in `brands` (and `competitors`, when applicable) must include at least one value in `names`. |
| GET | v3/brand-radar/mentions-overview | read | brand radar | Counts mentions of your brand and its competitors in AI responses. |
| POST | v3/brand-radar/mentions-overview | read | brand radar | Every entity provided in `brands` (and `competitors`, when applicable) must include at least one value in `names`. |
| GET | v3/brand-radar/sov-history | read | brand radar | Tracks the share of voice of your brand and its competitors in AI responses over time. |
| POST | v3/brand-radar/sov-history | read | brand radar | Tracks the share of voice of your brand and its competitors in AI responses over time. |
| GET | v3/brand-radar/sov-overview | read | brand radar | Returns the share of voice of your brand and its competitors in AI responses. |
| POST | v3/brand-radar/sov-overview | read | brand radar | Returns the share of voice of your brand and its competitors in AI responses. |
| POST | v3/brand-radar/topics | read | brand radar | Lists the topics covered by AI responses and shows which brands appear in each topic. |
| POST | v3/brand-radar/web-pages | read | brand radar | Provides web pages that mention the requested brands or competitors. |
| POST | v3/competitive-analysis/content-gap | read | competitive analysis | Compares organic and paid keyword rankings for a target and its competitors to identify keyword gaps. |
| POST | v3/competitive-analysis/link-intersect-refdomains | read | competitive analysis | Lists referring domains with links to the target or its competitors, with separate link counts for each. |
| POST | v3/competitive-analysis/link-intersect-refpages | read | competitive analysis | Lists referring pages with links to the target or its competitors, with separate link counts for each. |
| GET | v3/content-helper/topics | read | content helper | Analyzes pages ranking for a keyword and returns the topics they cover. |
| GET | v3/gsc/anonymous-queries | read | gsc insights | Lists keywords that currently rank for a project but are absent from its Google Search Console data for the selected period. |
| GET | v3/gsc/ctr-by-position | read | gsc insights | Returns average Google Search Console click-through rates grouped by each keyword's rounded average ranking position. |
| GET | v3/gsc/keyword-history | read | gsc insights | Tracks Google Search Console performance for selected keywords over time. |
| GET | v3/gsc/keywords | read | gsc insights | Lists keywords from Google Search Console with their search performance and associated pages. |
| GET | v3/gsc/metrics-by-country | read | gsc insights | Returns Google Search Console click metrics grouped by country for a project. |
| GET | v3/gsc/page-history | read | gsc insights | Tracks Google Search Console performance for selected pages over time. |
| GET | v3/gsc/pages | read | gsc insights | Lists pages from Google Search Console with their search performance and associated keywords. |
| GET | v3/gsc/pages-history | read | gsc insights | Counts distinct pages in a project's Google Search Console performance data over time. |
| GET | v3/gsc/performance-by-device | read | gsc insights | Summarizes Google Search Console performance by device type for a selected date range. |
| GET | v3/gsc/performance-by-position | read | gsc insights | Groups Google Search Console performance by ranking range. |
| GET | v3/gsc/performance-history | read | gsc insights | Tracks Google Search Console performance for a project over time. |
| GET | v3/gsc/positions-history | read | gsc insights | Tracks Google Search Console keyword counts by ranking range over time. |
| GET | v3/keywords-explorer/matching-terms | read | keywords explorer | Finds keyword ideas that match the given terms in a selected country. |
| GET | v3/keywords-explorer/overview | read | keywords explorer | Returns search volume, difficulty, and other metrics for the given keywords in a selected country. |
| GET | v3/keywords-explorer/related-terms | read | keywords explorer | Finds related keywords based on what top-ranking pages also rank for or talk about. |
| GET | v3/keywords-explorer/search-suggestions | read | keywords explorer | Returns search suggestions for the given keywords in a selected country. |
| GET | v3/keywords-explorer/service-notices | read | keywords explorer | Returns the service notices currently displayed in Keywords Explorer. |
| GET | v3/keywords-explorer/volume-by-country | read | keywords explorer | Retrieves search volume metrics for a specified keyword broken down by country. |
| GET | v3/keywords-explorer/volume-history | read | keywords explorer | Retrieves historical search volume data for a specified keyword within a given country and date range. |
| GET | v3/management/brand-radar-prompts | read | management | Lists custom prompts tracked in a Brand Radar report. |
| POST | v3/management/brand-radar-prompts | write | management | Adds custom prompts to a Brand Radar report for selected countries. |
| PATCH | v3/management/brand-radar-prompts | write | management | Updates the countries and tags of custom prompts in a Brand Radar report. |
| PUT | v3/management/brand-radar-prompts-delete | write | management | Deletes custom prompts from a Brand Radar report. |
| GET | v3/management/brand-radar-reports | read | management | Lists custom Brand Radar reports. |
| POST | v3/management/brand-radar-reports | write | management | Creates a Brand Radar report with brands, competitors, and optional custom-prompt tracking frequencies. |
| PATCH | v3/management/brand-radar-reports | write | management | Updates targeting, filters, and custom-prompt tracking frequencies for an existing Brand Radar report. |
| DELETE | v3/management/brand-radar-reports | write | management | Deletes the specified Brand Radar reports and their tracked prompts from the workspace. |
| GET | v3/management/keyword-list-keywords | read | management | Lists the keywords in a saved keyword list. |
| PUT | v3/management/keyword-list-keywords | write | management | Adds keywords to a saved keyword list. |
| PUT | v3/management/keyword-list-keywords-delete | write | management | Deletes keywords from a saved keyword list. |
| GET | v3/management/keyword-lists | read | management | Lists saved keyword lists in the workspace. |
| POST | v3/management/keyword-lists | write | management | Creates a keyword list, with or without initial keywords. |
| PATCH | v3/management/keyword-lists | write | management | Name, location, and keyword changes commit before folder and access changes. |
| DELETE | v3/management/keyword-lists | write | management | Deletes the specified keyword lists from the workspace. |
| GET | v3/management/locations | read | management | Retrieves a list of management locations filtered by country code and optionally by US state. |
| GET | v3/management/project-competitors | read | management | Lists competitors tracked in a Rank Tracker project. |
| POST | v3/management/project-competitors | write | management | Adds competitors to a Rank Tracker project. |
| POST | v3/management/project-competitors-delete | write | management | Deletes competitors from a Rank Tracker project. |
| GET | v3/management/project-keywords | read | management | Returns all tracked keywords for a specific Rank Tracker project, including associated tracking metadata. |
| PUT | v3/management/project-keywords | write | management | Adds keywords to a Rank Tracker project for tracking in selected locations. |
| PUT | v3/management/project-keywords-delete | write | management | Deletes keywords from a Rank Tracker project. |
| PUT | v3/management/project-keywords-tags | write | management | Adds tags to tracked keywords or replaces all their tags when `update_mode` is `replace`. |
| PUT | v3/management/project-keywords-tags-delete | write | management | Removes the specified tags from tracked keywords. |
| GET | v3/management/projects | read | management | Lists existing Ahrefs projects and their access and tracking information. |
| POST | v3/management/projects | write | management | Creates a project in the workspace. |
| DELETE | v3/management/projects | write | management | Deletes the specified projects from the workspace. |
| PATCH | v3/management/update-project | write | management | At least one of `name`, `access`, or `folder` must be set. |
| GET | v3/public/crawler-ip-ranges | read | public | Returns the IP ranges used by the Ahrefs public web crawler. |
| GET | v3/public/crawler-ips | read | public | Returns the individual IP addresses used by the Ahrefs public web crawler. |
| GET | v3/public/domain-rating-free | read | public | Returns a domain's Domain Rating; free with any API key. |
| POST | v3/public/domain-rating-free | read | public | Returns a domain's Domain Rating; free with any API key. |
| GET | v3/public/domain-rating-top-domains | read | public | Lists the domains with the highest Domain Rating; free with any API key. |
| GET | v3/rank-tracker/competitors-domains | read | rank tracker | Lists domains that rank for a project's tracked keywords and shows their share of voice. |
| GET | v3/rank-tracker/competitors-overview | read | rank tracker | Returns tracked competitors' keyword rankings for a Rank Tracker project, with optional date comparison. |
| GET | v3/rank-tracker/competitors-pages | read | rank tracker | Lists pages that rank for a project's tracked keywords, with optional date comparison. |
| GET | v3/rank-tracker/competitors-stats | read | rank tracker | Summarizes how each competitor performs for tracked keywords in a Rank Tracker project. |
| GET | v3/rank-tracker/overview | read | rank tracker | Returns rankings for keywords tracked in a Rank Tracker project, with optional date comparison. |
| GET | v3/rank-tracker/serp-overview | read | rank tracker | Returns the search results for a keyword tracked in a Rank Tracker project. |
| GET | v3/serp-overview/serp-overview | read | serp overview | Returns the top search results for a keyword in a selected country. |
| GET | v3/site-audit/issues | read | site audit | Lists issues found in the latest or a historical Site Audit crawl. |
| GET | v3/site-audit/page-content | read | site audit | Returns HTML or text from a Site Audit crawl. |
| GET | v3/site-audit/page-explorer | read | site audit | Lists crawled pages in a Site Audit project with their crawl and on-page metrics. |
| GET | v3/site-audit/projects | read | site audit | Summarizes the health and issues of Site Audit projects from the latest or a historical crawl. |
| GET | v3/site-explorer/ai-responses-count | read | site explorer | Counts citations and distinct cited pages for a target by AI search platform as of a selected date. |
| GET | v3/site-explorer/all-backlinks | read | site explorer | Lists backlinks to a target, with the option to group similar links. |
| GET | v3/site-explorer/anchors | read | site explorer | Lists the anchor text of backlinks to a target, with metrics for each anchor. |
| GET | v3/site-explorer/backlinks-stats | read | site explorer | Summarizes links to a domain or URL as of a selected date. |
| GET | v3/site-explorer/broken-backlinks | read | site explorer | Lists backlinks that point to broken pages on the target site. |
| GET | v3/site-explorer/crawled-pages | read | site explorer | Lists pages that Ahrefs crawled for a target. |
| GET | v3/site-explorer/domain-rating | read | site explorer | Retrieves the domain rating and related metrics for a specified domain or URL as of a specific date. |
| GET | v3/site-explorer/domain-rating-history | read | site explorer | Tracks Domain Rating for a domain or URL over time. |
| GET | v3/site-explorer/keyword-lists | read | site explorer | Returns keyword lists with estimated organic traffic from Google and other search metrics. |
| GET | v3/site-explorer/keywords-history | read | site explorer | Tracks how many organic keywords a target ranks for over time, grouped by ranking range. |
| GET | v3/site-explorer/linked-anchors-external | read | site explorer | Lists the anchor text of links from a target to other sites. |
| GET | v3/site-explorer/linked-anchors-internal | read | site explorer | Lists the anchor text of links between pages on the same site. |
| GET | v3/site-explorer/linkeddomains | read | site explorer | Lists external domains that a target links to. |
| GET | v3/site-explorer/metrics | read | site explorer | Summarizes organic and paid Google search performance, including estimated traffic, for a target on a selected date. |
| GET | v3/site-explorer/metrics-by-country | read | site explorer | Reports Google search metrics for a website, including estimated organic and paid traffic by country on a selected date. |
| GET | v3/site-explorer/metrics-history | read | site explorer | Tracks estimated organic and paid Google search traffic and its value for a target over time. |
| GET | v3/site-explorer/organic-competitors | read | site explorer | Lists sites that rank for the same organic keywords as a target, with estimated organic traffic from Google. |
| GET | v3/site-explorer/organic-keywords | read | site explorer | Lists a target's Google organic keyword rankings and estimated search traffic, with optional date comparison. |
| GET | v3/site-explorer/outlinks-stats | read | site explorer | **This is a beta version of the endpoint. |
| GET | v3/site-explorer/pages-by-backlinks | read | site explorer | Ranks a target's pages by the number of external links they receive. |
| GET | v3/site-explorer/pages-by-internal-links | read | site explorer | Ranks a target's pages by the number of internal links they receive. |
| GET | v3/site-explorer/pages-by-traffic | read | site explorer | Groups pages of a target by estimated monthly organic Google traffic. |
| GET | v3/site-explorer/pages-history | read | site explorer | Tracks how many of a target's pages rank in Google's top 10 or top 100 organic results over time. |
| GET | v3/site-explorer/paid-pages | read | site explorer | Lists a target's pages in paid Google search and their estimated traffic, with optional date comparison. |
| GET | v3/site-explorer/refdomains | read | site explorer | Lists domains that link to a target, with backlink metrics for each domain. |
| GET | v3/site-explorer/refdomains-history | read | site explorer | Tracks the number of domains that link to a target over time. |
| GET | v3/site-explorer/top-pages | read | site explorer | Lists a target's top pages by estimated organic Google traffic, with optional date comparison. |
| GET | v3/site-explorer/total-search-volume-history | read | site explorer | Tracks total search volume for keywords a target ranks for in the top 10 or top 100 results. |
| POST | v3/site-explorer/traffic-audience-overlap | read | site explorer | Finds websites with a distinctive audience overlap with the target, or measures overlap with selected sites. |
| POST | v3/site-explorer/traffic-channels | read | site explorer | Estimates visits to a target by acquisition channel. |
| POST | v3/site-explorer/traffic-chart | read | site explorer | Tracks estimated visits, visitors, and page views for a target over time. |
| POST | v3/site-explorer/traffic-competitor-overlap | read | site explorer | Estimates shared visitors between a target and its organic competitors or selected sites, as a share of each audience. |
| POST | v3/site-explorer/traffic-geography | read | site explorer | Estimates visits by visitor country, region, continent, or city. |
| POST | v3/site-explorer/traffic-landing-pages | read | site explorer | Estimates visits by the page on the target where each visit starts. |
| POST | v3/site-explorer/traffic-metrics | read | site explorer | Estimates overall traffic and engagement for a target. |
| POST | v3/site-explorer/traffic-page-classifications | read | site explorer | Estimates page views by page type, search intent, or topic for viewed, previous, or referring pages. |
| POST | v3/site-explorer/traffic-previous-pages | read | site explorer | Estimates visits by the page visited within 30 minutes before the target, even if it did not link to the target. |
| POST | v3/site-explorer/traffic-previous-websites | read | site explorer | Estimates visits by the site visited within 30 minutes before the target, even if it did not link to the target. |
| POST | v3/site-explorer/traffic-referring-pages | read | site explorer | Estimates visits by the URL of the referring page, across all channels. |
| POST | v3/site-explorer/traffic-referring-subdomains | read | site explorer | Estimates visits by the host of the referring page, across all channels. |
| POST | v3/site-explorer/traffic-referring-websites | read | site explorer | Estimates visits by the root domain of the referring page, across all channels. |
| POST | v3/site-explorer/traffic-search-terms | read | site explorer | Estimates visits from search by search term and the visitor’s country. |
| POST | v3/site-explorer/traffic-sources | read | site explorer | Estimates visits by the website, named source, or campaign source that brought the visitor to the target. |
| POST | v3/site-explorer/traffic-top-pages | read | site explorer | Lists the target's pages by estimated page views, whether or not a visit started there. |
| POST | v3/site-explorer/traffic-utm-params | read | site explorer | Estimates visits grouped by a selected UTM parameter. |
| GET | v3/site-explorer/url-rating-history | read | site explorer | Tracks URL Rating for a target over time. |
| GET | v3/social-media/activity-history | read | social media | Lists events in the history of a social media post, such as scheduling or publishing. |
| GET | v3/social-media/authors | read | social media | Lists users who created social media posts in the account. |
| GET | v3/social-media/channel-metrics | read | social media | Tracks follower counts for connected social media channels over time. |
| GET | v3/social-media/channels | read | social media | Lists connected social media channels and their connection status. |
| POST | v3/social-media/post | write | social media | Creates a draft, schedules a post, or publishes it now on one or more social media channels. |
| PATCH | v3/social-media/post | write | social media | Updates a draft or scheduled social media post, with the option to publish now. |
| DELETE | v3/social-media/post | write | social media | Deletes a draft, failed, or eligible scheduled social media post. |
| GET | v3/social-media/post-metrics | read | social media | Returns engagement metrics for a social media post. |
| GET | v3/social-media/posts | read | social media | Lists social media posts across connected channels. |
| GET | v3/subscription-info/limits-and-usage | read | subscription information | Returns the subscription plan and API unit usage and limits for the workspace and API key. |
| GET | v3/web-analytics/browser-versions | read | web analytics | Returns traffic and engagement for a Web Analytics project, grouped by browser version. |
| GET | v3/web-analytics/browser-versions-chart | read | web analytics | Tracks traffic and engagement over time for a Web Analytics project, grouped by browser version. |
| GET | v3/web-analytics/browsers | read | web analytics | Returns traffic and engagement for a Web Analytics project, grouped by browser. |
| GET | v3/web-analytics/browsers-chart | read | web analytics | Tracks traffic and engagement over time for a Web Analytics project, grouped by browser. |
| GET | v3/web-analytics/chart | read | web analytics | Tracks overall traffic and engagement for a Web Analytics project over time. |
| GET | v3/web-analytics/cities | read | web analytics | Returns traffic and engagement for a Web Analytics project, grouped by city. |
| GET | v3/web-analytics/cities-chart | read | web analytics | Tracks traffic and engagement over time for a Web Analytics project, grouped by city. |
| GET | v3/web-analytics/continents | read | web analytics | Returns traffic and engagement for a Web Analytics project, grouped by continent. |
| GET | v3/web-analytics/continents-chart | read | web analytics | Tracks traffic and engagement over time for a Web Analytics project, grouped by continent. |
| GET | v3/web-analytics/countries | read | web analytics | Returns traffic and engagement for a Web Analytics project, grouped by country. |
| GET | v3/web-analytics/countries-chart | read | web analytics | Tracks traffic and engagement over time for a Web Analytics project, grouped by country. |
| GET | v3/web-analytics/devices | read | web analytics | Returns traffic and engagement for a Web Analytics project, grouped by device type. |
| GET | v3/web-analytics/devices-chart | read | web analytics | Tracks traffic and engagement over time for a Web Analytics project, grouped by device type. |
| GET | v3/web-analytics/entry-pages | read | web analytics | Lists the pages where visits to a Web Analytics project start. |
| GET | v3/web-analytics/entry-pages-chart | read | web analytics | Tracks traffic over time for the pages where visits to a Web Analytics project start. |
| GET | v3/web-analytics/exit-pages | read | web analytics | Lists the pages where visits to a Web Analytics project end. |
| GET | v3/web-analytics/exit-pages-chart | read | web analytics | Tracks traffic over time for the pages where visits to a Web Analytics project end. |
| GET | v3/web-analytics/languages | read | web analytics | Returns traffic and engagement for a Web Analytics project, grouped by browser language. |
| GET | v3/web-analytics/languages-chart | read | web analytics | Tracks traffic and engagement over time for a Web Analytics project, grouped by browser language. |
| GET | v3/web-analytics/operating-systems | read | web analytics | Returns traffic and engagement for a Web Analytics project, grouped by operating system. |
| GET | v3/web-analytics/operating-systems-chart | read | web analytics | Tracks traffic and engagement over time for a Web Analytics project, grouped by operating system. |
| GET | v3/web-analytics/operating-systems-versions | read | web analytics | Returns traffic and engagement for a Web Analytics project, grouped by operating system version. |
| GET | v3/web-analytics/operating-systems-versions-chart | read | web analytics | Tracks traffic and engagement over time for a Web Analytics project, grouped by operating system version. |
| GET | v3/web-analytics/referrers | read | web analytics | Returns traffic and engagement for a Web Analytics project, grouped by referring URL. |
| GET | v3/web-analytics/referrers-chart | read | web analytics | Tracks traffic and engagement over time for a Web Analytics project, grouped by referring URL. |
| GET | v3/web-analytics/source-channels | read | web analytics | Returns traffic and engagement for a Web Analytics project, grouped by acquisition channel. |
| GET | v3/web-analytics/source-channels-chart | read | web analytics | Tracks traffic and engagement over time for a Web Analytics project, grouped by acquisition channel. |
| GET | v3/web-analytics/sources | read | web analytics | Returns traffic and engagement for a Web Analytics project, grouped by traffic source. |
| GET | v3/web-analytics/sources-chart | read | web analytics | Tracks traffic and engagement over time for a Web Analytics project, grouped by traffic source. |
| GET | v3/web-analytics/stats | read | web analytics | Summarizes traffic and engagement for a Web Analytics project. |
| GET | v3/web-analytics/top-pages | read | web analytics | Lists the most visited pages in a Web Analytics project. |
| GET | v3/web-analytics/top-pages-chart | read | web analytics | Tracks traffic over time for the most visited pages in a Web Analytics project. |
| GET | v3/web-analytics/utm-params | read | web analytics | Returns traffic and engagement for a Web Analytics project, grouped by the selected UTM parameter. |
| GET | v3/web-analytics/utm-params-chart | read | web analytics | Tracks traffic and engagement over time for a Web Analytics project, grouped by the selected UTM parameter. |
