# Installation ideas:
1) Typical install: spa, client side
2) Maybe server side logging: client requests to server, server logs analytics. Could bypass Ad Blockers to collect more realistic statistics.

# [Custom Campaigns](https://support.google.com/analytics/answer/1033863?hl=en)

**utm_source:** Identify the advertiser, site, publication, etc. that is sending traffic to your property, for example: google, newsletter4, billboard.

**utm_medium:** The advertising or marketing medium, for example: cpc, banner, email newsletter.

**utm_campaign:** The individual campaign name, slogan, promo code, etc. for a product.

**utm_term:** Identify paid search keywords. If you're manually tagging paid keyword campaigns, you should also use utm_term to specify the keyword.

**utm_content:** Used to differentiate similar content, or links within the same ad. For example, if you have two call-to-action links within the same email message, you can use utm_content and set different values for each so you can tell which version is more effective.

> When you add parameters to a URL, you should always use utm_source, utm_medium, and utm_campaign.

`https://www.example.com/?utm_source=summer-mailer&utm_medium=email&utm_campaign=summer-sale`


Should we use Custom Campaigns for AB Testing and dev filtering?
- `https://www.scoopfoundation.com/?utm_source=prod&utm_medium=site&utm_campaign=prod-b`
- `https://www.scoopfoundation.com/?utm_source=prod&utm_medium=site&utm_campaign=prod-a`
- `https://www.scoopfoundation.com/?utm_source=dev&utm_medium=site&utm_campaign=dev-a`
- `https://www.scoopfoundation.com/?utm_source=dev&utm_medium=site&utm_campaign=dev-b`

Or would that be an event level entry? EG: a button click with a note on where it came from

[Advanced Google Analytics](https://analytics.google.com/analytics/academy/course/7)