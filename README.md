# laravel-analytics-cloudflare

Cloudflare driver for Laravel Analytics bridge.

The driver reads the HTTP traffic of a Cloudflare zone from the GraphQL Analytics API (`httpRequestsAdaptiveGroups`). It doesn't use Cloudflare Web Analytics, so no tracking script is needed, but the site must be proxied through Cloudflare (orange cloud in the DNS settings). The numbers are HTTP requests to the page path, not visits counted by a script in the browser.

It needs two credentials:

- **Zone ID** of the domain
- **API token** with read access to the zone analytics

## 1. Find the Zone ID

1. Log in to the [Cloudflare Dashboard](https://dash.cloudflare.com/).
2. Select the domain of your website.
3. Copy the **Zone ID** from the API section on the right side of the overview page.

## 2. Create an API token

1. Go to [My Profile → API Tokens](https://dash.cloudflare.com/profile/api-tokens).
2. Click **Create Token** and choose **Create Custom Token**.
3. Add the permission **Zone → Analytics → Read**.
4. Under **Zone Resources**, include the zone of your website.
5. Create the token and copy it.

How far back the data goes depends on the Cloudflare plan of the zone.

## 3. Configure the Analytics Bridge

`./config/analytics-bridge.php` already contains:

```php
return [
    'default' => env('ANALYTICS_DRIVER'),

    'drivers' => [
        'cloudflare' => [
            'siteTag' => env('CLOUDFLARE_SITETAG'),
            'token' => env('CLOUDFLARE_TOKEN'),
        ],
        /* ... */
    ],
    /* ... */
];
```

Despite its name, `CLOUDFLARE_SITETAG` takes the Zone ID. Add the values to your `.env` file:

```
ANALYTICS_DRIVER="cloudflare"
CLOUDFLARE_SITETAG="<zone ID>"
CLOUDFLARE_TOKEN="<API token>"
```
