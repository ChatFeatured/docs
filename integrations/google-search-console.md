# Google Search Console

> Connect Google Search Console to see Google Search clicks and queries, import your AI Overviews and AI Mode numbers, submit sitemaps, and check whether a URL is indexed.

The Google Search Console integration links a Search Console property to your project. Open it from **Integrations**, in the **Google** section, by clicking the **Google Search Console** card. The page has four tabs: **Sitemaps**, **Search Performance**, **AI Overviews** and **URL Inspection**. The same connection also feeds the Site Audit and the AI agent.

## Before you start

* You need a Google account with access to the site in [Search Console](https://search.google.com/search-console). Domain properties (`sc-domain:example.com`) and URL-prefix properties (`https://example.com/`) both work.
* Owners, Admins and Members can connect and change the integration. Viewers can read the data.

Connecting doesn't change the Google account you use to log in to ChatFeatured.

## Connect

**1. Sign in with Google**

Click **Connect Google Search Console**, choose the Google account that can see your property, and allow the requested permissions.

**2. Check the property**

ChatFeatured picks the property that matches your project's domain. If it can't, choose one from the **Brand Domain** dropdown, then click **Use this property**.

The property stays fixed for this project once it's set. To use a different one, open **Manage Connection**, click **Disconnect**, then connect again.

The tabs appear once a property is selected. If the dropdown shows **No properties found**, the Google account you connected can't see any Search Console property. Get access in Search Console, then click **Refresh**.

Data is read from Google when you open a tab, so it's available as soon as a property is selected.

## Sitemaps

**Submitted Sitemaps** lists the sitemaps Google has for the property, with when they were submitted and last read, the number of URLs, and a status.

To submit one, enter its URL under **Submit New Sitemap** and click **Submit Sitemap**. **Add another** lets you send several at once.

## Search Performance

Shows clicks, impressions, CTR and average position from Google Search.

* Switch between **Pages** and **Queries**.
* Pick a period: **24 hours**, **7 days**, **28 days** or **3 months**. Search Console data lags by about two days.
* Click a row to see the queries that sent a page traffic, or the pages that ranked for a query.
* In the **Pages** view, the search icon on a row opens that URL in URL Inspection.

## AI Overviews

Search Console's **Generative AI on Search results** report shows how often Google's AI Overviews and AI Mode linked to your site and how often people clicked. Google doesn't offer this report through its API yet, so you import its export.

**1. Export from Search Console**

In [Search Console](https://search.google.com/search-console), open **Performance**, then **Generative AI on Search results**. Pick a date range of 7 days or longer, leave the chart on **Daily** with no page, country or device filter, then click **Export** and choose **Download CSV**. Google downloads a zip file.

**2. Upload the zip**

On the **AI Overviews** tab, click **Upload export** and pick the zip file as Google saved it.

The tab then shows AI clicks, impressions and click-through rate for the last 28 days, and the pages and countries behind them.

* Each upload adds its days to the ones already imported and overwrites any days it shares with them, so export again whenever you want newer numbers. Search Console keeps this report for a limited time, so a regular export also builds a longer history than Google shows.
* **Pages** and **Countries** always come from your latest upload and cover that upload's date range.
* Google counts AI Overviews and AI Mode together and doesn't share the queries behind them.
* **Remove imported data** deletes everything imported from the report. Disconnecting Search Console doesn't.

## URL Inspection

Enter a full URL and click **Inspect**. The result shows Google's verdict, coverage and indexing state, whether robots.txt allows crawling, the last crawl time, and the canonical Google chose next to the one your page declares. **View in Google Search Console** opens Google's full report.

Results are cached for 24 hours; click **Refresh** for a fresh inspection.

## Where else the data shows up

* **Website Analytics.** Once you've imported the generative AI report, a **Google AI Overviews and AI Mode** section shows its clicks, impressions, pages and countries. See [Website Analytics](../using-chatfeatured/website-analytics.md).
* **Site Audit.** A page's detail view shows its Search Console clicks, impressions and queries, and the Site Explorer adds an **Index** column (**Indexed** or **Not indexed**). See [Site Audit](../using-chatfeatured/site-audit.md).
* **Site Audit, AI numbers.** Once you've imported the generative AI report, the Site Explorer adds an **AI share** column, and a page's detail view shows its AI impressions, AI clicks and AI share. These cover your latest upload's dates, not the period picked above the table. **AI share** is the part of the page's Google Search impressions on those days that came from AI Overviews and AI Mode.
* **Performance reports.** A report whose dates include imported days gets a **Google AI Overviews and AI Mode** section with AI clicks, impressions and click-through rate for those days. You can hide it in the report's display settings like any other section.
* **AI agent.** The agent can read your Search Console data in chat.
* **API and MCP.** `searchConsole.aiReport` reads the imported report, `searchConsole.importAiReport` uploads an export and `searchConsole.removeAiReport` deletes it.

## Reconnect or disconnect

Both buttons are under **Manage Connection**. **Reconnect** runs the Google sign-in again. **Disconnect** removes the connection.

## Troubleshooting

> [accordion] "Google authentication expired. Please reconnect your Google account."
>
> Google stopped accepting the saved sign-in, for example because access was revoked in your Google account. Click **Reconnect** under **Manage Connection**.

> [accordion] "Google authorization is missing the Search Console scope."
>
> You unticked the Search Console permission on Google's consent screen. Click **Reconnect** and allow all requested permissions.

> [accordion] "Permission denied. The Google account may lack access to this property or URL."
>
> The connected Google account can't read that property, or the URL you inspected is outside it. A URL-prefix property only covers URLs under its exact prefix. Check the property shown next to **Brand Domain**, or get access to it in Search Console.

> [accordion] "This is the standard Performance export, which ChatFeatured already reads from Google."
>
> The file came from the main Performance report. Export from **Performance**, then **Generative AI on Search results** instead.

> [accordion] "This export is filtered by page." (or country, or device)
>
> A filter narrows every number in the export. Remove it in Search Console and export again.

> [accordion] "Part of the export is missing." or "These files come from more than one export."
>
> Upload one export at a time, as the zip file Google saved. If your browser unpacked the zip, select every CSV file inside the one folder.

> [accordion] "This export is by week or month.", "by the hour." or "covers fewer than 7 days."
>
> ChatFeatured stores one number per day. Choose a range of 7 days or longer, set the chart to **Daily**, and export again.

## Related

* [Site Audit](../using-chatfeatured/site-audit.md)
* [Google Analytics](./google-analytics.md)


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.

---

This page mirrors [docs.chatfeatured.com/integrations/google-search-console](https://docs.chatfeatured.com/integrations/google-search-console).
