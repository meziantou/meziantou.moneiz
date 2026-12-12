# Meziantou.Moneiz

Moneiz is a web application for managing your bank accounts:

- See all the transactions in one place
- Plan recurring transactions (salary, rent, electricity, etc.)
- Categorize transactions and analyze spending using charts
- Search for transactions using many criteria
- Create budgets (i.e. $200 per month for leisure activities)
- Import and export transactions of all your accounts in the most common formats (Excel, OFX, QIF, CSV)

A hundred currencies are supported with their conversion rates.

![Moneiz - Transactions](img/Moneiz-transactions.png)

![Moneiz - Scheduler](img/Moneiz-scheduler.png)

![Moneiz - Charts](img/Moneiz-charts.png)

## Hosting

The site is hosted on [Cloudflare Workers Static Assets](https://developers.cloudflare.com/workers/static-assets/).

[Open the Worker in the Cloudflare dashboard](https://dash.cloudflare.com/67153cc74361d5bdf8f64339c6ba9aaa/workers/services/view/meziantou-moneiz/production)

- `wrangler.jsonc`: Cloudflare configuration
- `src/Meziantou.Moneiz/wwwroot/_headers`: HTTP response headers

To test the published site locally:

```bash
dotnet publish src/Meziantou.Moneiz/Meziantou.Moneiz.csproj --configuration Release --output artifacts/publish
npx wrangler dev
```

Every push to `main` is deployed by the [CI workflow](.github/workflows/publish.yml). The other branches only run `wrangler deploy --dry-run`, which fails if a file exceeds the 25 MiB limit of Cloudflare Workers. The deployment requires the `CLOUDFLARE_API_TOKEN` repository secret, a Cloudflare API token created from the "Edit Cloudflare Workers" template, with access to the `meziantou.net` zone.

### Switch the domain from Azure

`moneiz2.meziantou.net` is still served by the Azure Static Web App. To move it to Cloudflare:

1. In `wrangler.jsonc`, replace `workers_dev` with the `routes` line.
2. Delete the `moneiz2` CNAME record (`polite-stone-0b9f2640f.azurestaticapps.net`). Cloudflare refuses to attach the domain while it exists.
3. Deploy right away by merging the change to `main`. This creates the new DNS record and the certificate.
4. Check the site, then delete the Azure Static Web App, the `AZURE_STATIC_WEB_APPS_API_TOKEN` secret, and this section.
