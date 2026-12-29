# Google Ads by Porter Metrics

Stop paying for clicks that never convert. Ask Claude why your cost per conversion moved, which searches waste money and where there is room to grow, and approve the changes yourself.

## What you can ask

- "Why did my cost per conversion go up last month?"
- "Audit my Google Ads account and tell me where I am wasting budget."
- "Which search terms should become negative keywords?"
- "Compare Performance Max with my Search campaigns."
- "Raise the daily budget of my best campaign to 80 dollars."
- "Connect my Google Ads account."
- "Send this data to my Google Sheet every Monday."

## What is included

- **Commands:** `connect`, `performance`, `audit`, `report`, `export`, `search-terms`, `negative-keywords` and `new-campaign`.
- **Skills:** google ads reporting, google ads audit, google ads search terms and google ads campaign management, and Porter setup with blends, exports and reports.
- **From Porter's skill gallery:** `search-terms-audit`, `google-ads-ad-relevance-audit`, `google-ads-results-scraper`, `ad-landing-page-outline-builder`, `landing-page-hero-section-writer`.
- **Agents:** an analyst and a change reviewer. Neither of them changes anything.

## What it can do in your account

The plugin connects to Porter's server, which uses the official Google Ads API with the access you grant when you sign in. Through it, Claude can:

- **Read** campaigns, ad groups, ads, keywords, search terms, audiences and performance.
- **Create** campaigns, ad groups, ads, keywords, negative keywords, assets, audiences and budgets.
- **Change** budgets, bids, targeting, content and status, including turning campaigns on, which **spends money**.
- **Delete** campaigns, ad groups, ads, keywords, assets and budgets. Deleting cannot be undone.
- **Create, change and delete** saved blends, scheduled exports and hosted reports in your Porter account.
- **Write** to the Google Sheet or BigQuery table you choose for an export.
- **Share** a report by link or by email with the people you name.
- **Send** to Porter a problem report, when you agree to it.

Claude asks before publishing, spending or deleting. You can keep approval on for every change in your connector settings.

## Data

Your questions go to Porter's server, and Porter queries the platform to answer them. The plugin installs no programs on your computer and has no hooks. To upload a file, Claude runs one short upload step that sends it to Porter or its file storage, and only for a file you choose. See the [privacy policy](https://portermetrics.com/en/privacy-policy/) and the [terms](https://portermetrics.com/en/tos/).

## Get started

```text
/plugin install porter-google-ads --marketplace portermetrics/claude-porter-google-ads-plugin
```

Sign in to Porter, or create your account there, and ask "connect my account". You need access to the Google Ads account you want to use.

Support: support@portermetrics.com
