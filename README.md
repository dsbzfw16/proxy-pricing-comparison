# HTTPS Proxy API for Web Scraping: How It Works, How to Choose, and What It Really Costs — Proxy Types, Success Rates, and ScraperAPI Plan Pricing Compared (With Exclusive Discount Codes and Full Plan Breakdown)

If you've ever tried to scrape a website at scale, you've probably hit the same wall everyone does: your requests start returning 403s, your IP gets blocked, and suddenly the data pipeline you built over the weekend is dead on Monday morning. That's the moment most people start Googling "https proxy api" — and that's also the moment the rabbit hole opens up. There are dozens of providers, wildly different pricing models, and almost no honest comparison of what actually works.

This article is the one I wish I'd had when I first went down that hole. I'm going to walk through what an HTTPS proxy API actually is, how the different proxy types compare, why "credit" pricing is more slippery than it looks, and where a service like ScraperAPI fits into the picture — including a full breakdown of every plan on their pricing page and the discount codes that actually work right now. No fluff, no pretending every provider is great, no essay-style preamble. Just the stuff that matters when you're trying to pick.

## What Is an HTTPS Proxy API, and Why Do You Need One?

An HTTPS proxy API is, at its simplest, a service that takes a URL from you, fetches that URL through a rotating pool of IP addresses, and hands you back the HTML (or sometimes parsed JSON). The "HTTPS" part matters because most modern sites force HTTPS, and your scraper needs to handle TLS handshakes, certificate validation, and encrypted traffic without choking.

The reason you don't just run your own proxies is that the hard part isn't the proxy itself — it's the rotation, the geotargeting, the CAPTCHA handling, the retry logic, and the cat-and-mouse game with anti-bot systems like Cloudflare, DataDome, and PerimeterX. A decent HTTPS proxy API bundles all of that into a single endpoint. You send one request; they worry about the infrastructure.

Services like 👉 [ScraperAPI](https://www.scraperapi.com/?fp_ref=coupons) sit in this category. They rotate across 40 million-plus IPs in 50-plus countries, handle CAPTCHAs automatically, and only charge you for successful requests (200 and 404 status codes). That last point is more important than it sounds — many providers charge for every attempt, including the ones that fail.

## The Three Proxy Types You'll Actually See

Before comparing providers, you need to know what's actually inside the box. There are three main proxy flavors, and they behave very differently under load.

**Datacenter proxies** are the cheapest and fastest. They come from cloud providers (AWS, DigitalOcean, etc.) and share IP ranges that are well-known to anti-bot vendors. Great for unprotected sites, useless against anything with Cloudflare in front of it.

**Residential proxies** are IPs assigned by real ISPs to real households. They look like normal user traffic, which makes them dramatically harder to detect. They're more expensive and slower, but they're the workhorse for anything protected.

**Mobile proxies** are IPs from cellular carriers. They're the rarest and most expensive, but they have the highest trust score of any IP type. Most HTTPS proxy API providers don't expose mobile proxies directly — they bundle them into "premium" or "ultra premium" tiers.

A good API hides this complexity from you. You set a flag like `premium=true` and the provider figures out whether you need residential, mobile, or a custom bypass. The catch is that each flag usually costs extra credits. More on that in a minute.

## The Credit Multiplier Trap: Why "100,000 Credits" Doesn't Mean 100,000 Requests

This is the part of the HTTPS proxy API market that almost no review explains clearly, and it's the single biggest source of bill shock. Most providers — ScraperAPI included — bill on a "credit" system where the headline number on the pricing page (e.g., "100,000 API credits") is not the number of pages you can scrape.

The real cost per request depends on two things: the domain you're scraping and the feature flags you enable. Here's how it stacks up:

| **Domain Category** | **Base Credits per Request** | **Examples** |
| --- | --- | --- |
| Normal websites | 1 | Blogs, news sites, simple HTML |
| E-commerce | 5 | Amazon, eBay, Walmart |
| SERP (search engines) | 25 | Google, Bing |
| Social media | 30 | LinkedIn |

On top of that, feature flags add extra credits:

| **Parameter** | **Extra Credits** | **Notes** |
| --- | --- | --- |
| `render=true` (JS rendering) | +10 | All plans |
| `premium=true` (premium proxy) | +10 | All plans |
| `ultra_premium=true` | +30 | Paid plans only |
| Anti-bot bypass (Cloudflare, DataDome, PerimeterX) | +10 each | Auto-applied |
| `premium=true` + `render=true` combined | +25 | Not +20 |
| `ultra_premium=true` + `render=true` combined | +75 | Not +40 |

That last row is the kicker. Combining features costs more than the sum of the individual costs — it's non-linear stacking, and it's not prominently documented. On the Hobby plan ($49/month, 100K credits), scraping a protected site with ultra-premium plus JavaScript rendering burns 75 credits per request. That works out to about 1,333 actual requests — not 100,000.

This isn't unique to ScraperAPI. Most credit-based HTTPS proxy APIs use some version of this multiplier system. The takeaway: before you commit to any plan, look up your specific target URLs in the provider's cost estimator and run the math with multipliers applied.

## ScraperAPI Plan Pricing: Every Tier, Side by Side

Here's the full plan lineup currently on the ScraperAPI pricing page. Nothing omitted.

| **Plan** | **Monthly Price** | **Annual (per month)** | **API Credits** | **Concurrent Threads** | **Geotargeting** | **Purchase Link** |
| --- | --- | --- | --- | --- | --- | --- |
| Free | $0 | — | 1,000 | 5 | No | [Start free](https://www.scraperapi.com/?fp_ref=coupons) |
| Hobby | $49 | $44.10 | 100,000 | 20 | US & EU only | [Get Hobby](https://www.scraperapi.com/?fp_ref=coupons) |
| Startup | $149 | $134.10 | 1,000,000 | 50 | US & EU only | [Get Startup](https://www.scraperapi.com/?fp_ref=coupons) |
| Business | $299 | $269.10 | 3,000,000 | 100 | Country-level (50+ countries) | [Get Business](https://www.scraperapi.com/?fp_ref=coupons) |
| Scaling | $475 | $427.50 | 5,000,000 | 200 | Country-level | [Get Scaling](https://www.scraperapi.com/?fp_ref=coupons) |
| Enterprise | Custom | Custom | 5,000,000+ | 200+ | Country-level | [Contact Enterprise](https://www.scraperapi.com/?fp_ref=coupons) |

Annual billing knocks 10% off, which is a meaningful discount if you're already committed. The free tier is genuinely free — 1,000 credits a month, no credit card required — and there's a 7-day trial that bumps you up to 5,000 credits for testing. Worth using both before you spend a dime.

A few things to flag about the structure:

- **Credits do not roll over.** Whatever you don't use by the end of the billing cycle is gone. No accumulation.
- **Pay-As-You-Go is only available on the Scaling plan ($475/month) and above.** If you exhaust credits mid-cycle on a lower tier, you're cut off until the next period — your only option is to upgrade.
- **Geotargeting beyond US and EU requires the Business plan ($299/month).** If you need country-level targeting in, say, Japan or Brazil, you're locked into the higher tiers.

## Real Cost per 1,000 Requests: What Each Plan Actually Delivers

The headline prices only make sense once you factor in multipliers. Here's the effective cost per 1,000 requests at each tier across common scraping scenarios:

| **Plan** | **Standard (1 credit)** | **JS Rendering (10)** | **E-commerce (5)** | **SERP (25)** | **Ultra-Premium + JS (75)** |
| --- | --- | --- | --- | --- | --- |
| Hobby ($49) | $0.49 | $4.90 | $2.45 | $12.25 | $36.75 |
| Startup ($149) | $0.15 | $1.49 | $0.75 | $3.73 | $11.18 |
| Business ($299) | $0.10 | $1.00 | $0.50 | $2.49 | $7.48 |
| Scaling ($475) | $0.10 | $0.95 | $0.48 | $2.38 | $7.13 |

The pattern is straightforward: the per-request cost drops sharply as you move up tiers, but only if you're actually using the volume. If you're on the Business plan and only scraping 100,000 pages a month, you're paying $299 for capacity you're not touching. The break-even between Startup and Business lands somewhere around 800K-1M credits of actual usage.

## Success Rates: Where HTTPS Proxy APIs Win and Where They Fail

No HTTPS proxy API works equally well on every site. Independent benchmarks tell a sharply bimodal story — providers tend to be either great on a category or completely useless on it.

Here's where ScraperAPI lands, based on third-party testing:

| **Target Site** | **Success Rate** | **Avg Speed** | **Cost per 1K (Business)** |
| --- | --- | --- | --- |
| Zillow | 100% | 10.5s | $0.49 |
| Etsy | 99% | 4.8s | $4.90 |
| Amazon | 98% | 6.5s | $2.45 |
| LinkedIn | 95% | 17.8s | $14.70 |
| Walmart | 93% | 11.4s | $2.45 |
| Indeed | 90% | 15.8s | $4.90 |
| StockX | 84% | 3.9s | $4.90 |
| Realtor.com | 12% | 11.8s | $0.49 |
| Instagram | 0% | — | — |
| Booking.com | 0% | — | — |
| Twitter/X | 0% | — | — |

The takeaway: ScraperAPI is genuinely strong on e-commerce (Amazon, Walmart, Etsy) and real estate (Zillow). It is a dead zone on social media — Instagram, Twitter/X, and Booking.com all return 0% success in independent testing. LinkedIn works, but at 30 credits per request, it's expensive.

This isn't a ScraperAPI-specific problem. Every HTTPS proxy API has sites it can't crack. The lesson is to test your specific targets on the free tier before you commit to a paid plan.

## Structured Data Endpoints: Worth the Premium?

Beyond raw HTML retrieval, ScraperAPI offers 18 structured data endpoints across five platforms — Amazon, Google, Walmart, eBay, and Redfin — that return parsed JSON instead of HTML. The Amazon endpoint returns 18-plus fields (price, reviews, BSR, variants, images, seller info, etc.), and the Google SERP endpoint returns organic results, ads, featured snippets, and People Also Ask.

These are available on every plan, including Free. The credit cost is the same as a regular request to that domain (5 for Amazon, 25 for Google), so you're not paying extra for the parsing — you're just paying the domain multiplier.

For small teams without developers, structured data endpoints save real time. For teams with engineering capacity scraping at scale, building your own parser with a 1-credit standard request is usually cheaper — but you eat the maintenance cost when the site changes its layout.

## Active Discount Codes (Verified This Month)

A handful of promo codes are floating around for ScraperAPI. I can only confirm the ones that have been tested recently by third-party coupon sites; treat the others as "try it, your mileage may vary."

- **START10** — 10% off the first month on subscriptions for new users. This one is widely reported as working.
- **CRAFTO25** — claimed to provide 30% instant savings on eligible purchases. Less universally confirmed; worth testing at checkout.

There's also an automatic 10% discount when you switch from monthly to annual billing on any paid plan — no code required. If you're going to use the service for more than a couple of months, that's the safer play.

To try any of these, head over to 👉 [ScraperAPI's signup page](https://www.scraperapi.com/?fp_ref=coupons) and apply the code at checkout.

## How to Choose the Right HTTPS Proxy API for Your Use Case

The "best" HTTPS proxy API depends almost entirely on what you're scraping and how much code you're willing to write. Here's a decision framework:

**You're a developer building a data pipeline at scale (100K+ pages/day).**
You want a credit-based API with strong proxy infrastructure, good documentation, and structured data endpoints for popular sites. ScraperAPI fits this profile well — especially if your targets are Amazon, Google, Walmart, or Zillow, where its success rates are 93-100%. The 👉 [Business plan](https://www.scraperapi.com/?fp_ref=coupons) at $299/month is the sweet spot for most production workloads.

**You're scraping JavaScript-heavy SPAs.**
You need reliable headless rendering. ScraperAPI charges +10 credits per request for `render=true`, which is competitive but not the cheapest. If JS rendering is your primary use case, also benchmark ScrapingBee and Scrapfly, which sometimes handle rendering more efficiently.

**You're targeting heavily protected sites (Cloudflare, DataDome, PerimeterX).**
ScraperAPI's bypass mechanism costs +10 credits per request and works reasonably well, but it's not invincible. For the hardest targets, Bright Data's Web Unlocker is the only major provider that doesn't charge extra for JavaScript rendering — every request costs the same flat rate.

**You need to scrape sites that require login.**
ScraperAPI explicitly forbids scraping behind login walls. You'll need a browser-based tool that operates within your existing session — that's a different category of product entirely, and outside the scope of an HTTPS proxy API.

**You're a non-technical user who just wants data in a spreadsheet.**
An HTTPS proxy API is the wrong tool for you. They're built for developers. If you don't write code, look at no-code scraping extensions instead.

## Practical Tips for Not Burning Money on Credits

If you do go with a credit-based HTTPS proxy API, a few habits will save you a lot of money:

**Test on the free tier first.** Use the 1,000 free credits (and the 7-day trial with 5,000 credits) to test success rates on your specific target sites before committing to a paid plan. Document which sites need JavaScript rendering or premium proxies so you can estimate realistic monthly costs.

**Use the cost estimator before running batches.** ScraperAPI has a Domain Multiplier tool in the dashboard that tells you the credit cost for any URL before you scrape it. There's also an API endpoint (`https://api.scraperapi.com/account/urlcost`) you can call programmatically to bulk-check costs.

**Disable premium features unless the target requires them.** Domain-based pricing is automatic — Amazon always costs 5, Google always costs 25. But feature flags like `render=true` and `premium=true` are opt-in. Don't enable them globally; enable them per request only when needed.

**Watch for the 10-minute cache on difficult targets.** ScraperAPI applies a forced result cache on hard targets, meaning you may receive data that's up to 10 minutes old. If you're scraping time-sensitive data (live pricing, stock levels), this can bite you.

**Check your dashboard daily.** There are no proactive usage alerts — no email or SMS when credits are running low. You have to check manually, especially during the first month while you're building intuition for how fast credits burn on your specific targets.

## Common Questions About HTTPS Proxy APIs

**Is an HTTPS proxy API the same as a regular proxy?**
No. A regular proxy gives you an IP address and you handle everything else — rotation, headers, retries, CAPTCHAs. An HTTPS proxy API is a managed service that handles all of that for you. You send one HTTP request to the API, it does the rest.

**Can I use a free HTTPS proxy API in production?**
Most free tiers (including ScraperAPI's 1,000 credits/month) are fine for testing and small personal projects but not for production. They typically have low concurrency limits, no premium proxies, and no SLA.

**How many concurrent requests do I need?**
It depends on your volume. ScraperAPI's Hobby plan allows 20 concurrent threads, which is enough for ~50-100K requests per day if each takes 5-10 seconds. The Business plan's 100 threads handles roughly 500K-1M per day. If you're not sure, start low and scale up.

**Do HTTPS proxy APIs work on mobile?**
The APIs themselves are HTTP endpoints — you can call them from any environment that speaks HTTP, including mobile apps. But the proxies behind the API are typically datacenter and residential. Mobile proxies are rare and expensive; some providers expose them via "ultra premium" flags.

**What's the difference between ScraperAPI and a raw proxy provider like Bright Data?**
ScraperAPI is a full scraping API — you send a URL, get HTML or JSON back, and they handle proxies, CAPTCHAs, and retries. Bright Data sells raw proxy access (you build the scraper) and also offers a scraping API (Web Unlocker). Raw proxies are cheaper per GB but require you to build and maintain all the infrastructure.

## Final Verdict

If you're searching for an HTTPS proxy API, the realistic choice set is small. The market is dominated by a handful of providers with similar feature sets and similar pricing models, and the differences come down to success rates on specific sites, credit multiplier transparency, and pricing predictability.

ScraperAPI is a solid pick for developer teams scraping high-volume, well-supported targets — Amazon, Google, Walmart, Zillow. The structured data endpoints are genuinely useful, the proxy infrastructure is large (40M+ IPs in 50+ countries), and the documentation is above average. The credit multiplier system is the biggest risk; if you don't understand how multipliers stack, you will overspend. Run the math for your specific use case before committing.

If you're on a budget or just want to test the waters, the free tier and the 7-day trial cost nothing and give you real data on whether the service works for your targets. Start there.

👉 [Try ScraperAPI free](https://www.scraperapi.com/?fp_ref=coupons)

The cheapest option isn't always the one with the lowest headline price. It's the one whose credit multiplier math actually works out to a low cost-per-successful-request for the specific sites you need to scrape. Do that calculation before you sign up for anything.
