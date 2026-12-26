# instagram scraper api: HikerAPI pricing, endpoints, real costs, limits, and when another tool is better

If you want an Instagram scraper API that charges a prepaid balance per request rather than forcing a monthly subscription, **HikerAPI is one of the cheapest credible options to shortlist**. Its Standard rate is **$1 per 1,000 requests**, dropping to **$0.60 per 1,000** at the Ultra tier, and it advertises more than **100 Instagram endpoints** covering profiles, posts, Reels, comments, followers, stories, hashtags, locations and search.

The catch is equally important: cheap requests are not the same as cheap completed records. HikerAPI normally charges for `400`, `403` and `404` responses, many endpoints return Instagram-shaped JSON that you must interpret yourself, and its cheapest tiers require a larger prepaid balance. It also makes the most sense for teams comfortable handling pagination, endpoint overlap and platform-compliance risk in their own code.

If you mainly need clean profile, post or Reel records with no follower lists, a managed dataset product may save more engineering time than it costs. If you specifically need **followers/following, likers, stories or hard-to-find account endpoints at low per-call cost**, HikerAPI is much harder to replace.

You can test it with **100 free requests** before depositing anything:

[👉 Try HikerAPI and test its Instagram endpoints with 100 free requests](https://hikerapi.com/p/rj3yk7q8)

*Disclosure: the HikerAPI links in this article are affiliate links. If you sign up and spend through them, I may earn a commission at no extra cost to you. I have kept the billing rules and the reasons not to buy in the article rather than hiding them behind the referral link.*

## HikerAPI plans and current prices

HikerAPI does not sell conventional monthly or annual subscriptions. You top up a prepaid balance and spend it per request. The “unlock at balance” figure in the table is **the balance you must hold to switch to that tier, not a separate activation fee**.

| Plan | Request price | Cost per 1,000 requests | Balance needed to unlock | Key differences | Purchase |
| --- | ---: | ---: | ---: | --- | --- |
| Start | $0.02 | $20 | $20 balance | All 100+ Instagram endpoints; aimed at testing and small experiments | [ Buy HikerAPI Start at the best available rate](https://hikerapi.com/p/rj3yk7q8) |
| Standard | $0.001 | $1 | $100 balance | All 100+ endpoints; 20× cheaper per request than Start; HikerAPI’s most popular tier | [ Choose HikerAPI Standard on the official site](https://hikerapi.com/p/rj3yk7q8) |
| Business | $0.00069 | $0.69 | $300 balance | All 100+ endpoints; HikerAPI guarantees 1,000,000 requests per day at this tier | [ Get HikerAPI Business for higher-volume jobs](https://hikerapi.com/p/rj3yk7q8) |
| Ultra | $0.0006 | $0.60 | $599 balance | All 100+ endpoints; lowest published rate; 1,000,000 requests per day guaranteed | [ Choose HikerAPI Ultra at the lowest published rate](https://hikerapi.com/p/rj3yk7q8) |

Three details about that table matter more than the headline discount:

- **Adding funds does not automatically move you to a cheaper tier.** You select the tier yourself on the pricing page after reaching its balance threshold.
- **Once unlocked, a rate stays on your account permanently.** HikerAPI says the rate does not downgrade later, even if your balance falls close to zero. You do not have to top up another $100 or $599 to preserve it.
- **HikerAPI’s FAQ says balances never expire.** Its own pricing page explains that unused prepaid balance stays available, and there are no recurring charges or forced monthly spending. If you only need 20,000 requests over several months, this is a genuine advantage over subscription bundles you must consume before renewal.

A sensible buying path is therefore not “deposit $599 immediately.” Use the free requests, then Start or Standard to measure how many paid calls your real workflow consumes. Move up only after the savings repay the larger balance you have to keep on deposit. At Standard pricing, moving from Standard to Business saves **$0.31 per 1,000 requests**. Recovering an extra $200 of tied-up balance takes roughly **645,000 requests**, assuming you had the choice of spending that money elsewhere. That arithmetic, rather than the size of the discount, should decide your tier.

[👉 Open HikerAPI’s pricing and account page to check your current tier](https://hikerapi.com/p/rj3yk7q8)

## What HikerAPI actually charges for

“$1 per 1,000 requests” sounds simpler than the billing rules really are. Most endpoints cost one request credit per successful call, but HikerAPI’s documentation says a few endpoints cost **two or three requests**. Check the endpoint’s price before estimating a large crawl from a single example.

The HTTP status policy is where budgets can drift:

| Response from the API | Normally charged? |
| --- | --- |
| `200` success | Yes: 1 request for most endpoints, 2 or 3 for a few |
| `400` bad input, `403` forbidden, `404` not found | **Yes**, normally 1 request |
| `401` unauthorized, `402`, `410`, `422`, `429` rate limited | No |
| Server errors | No |

HikerAPI reports the cost of a call in a response header. Use it. Do not estimate spend solely as `rows returned ÷ 1,000`.

Consider two jobs that look identical in a sales comparison:

- A clean list of 10,000 active usernames producing almost entirely `200` responses can run close to 10,000 paid calls.
- A scraped list containing deleted accounts, typos, private resources and dead post links can generate thousands of billable `404` and `403` responses. At the same nominal rate, you pay for results you cannot use.

Clean your input list first, cache identifiers you already resolved, and set conservative retry rules. A retry after a server error or `429` is free according to the published policy, but a retry loop that keeps requesting nonexistent resources can burn balance without producing data.

HikerAPI is also not a “pay only for valid records” product. If your workload has a high failure rate, compare its effective cost per usable record against providers that explicitly charge per successful record. Bright Data’s Instagram Scraper API, for example, states that its pricing is per successful record. Apify actors have their own result and input-read charges, with failed or invalid inputs treated differently depending on the actor.

## What data and endpoints you get

HikerAPI advertises **100+ Instagram endpoints**, and its published OpenAPI catalog shows both REST-style paths and GraphQL-oriented endpoints. An independent review counted **167 documented paths, with 47 tagged as legacy**, so the size of the catalog is both a strength and a source of confusion.

You can cover the main public Instagram research jobs:

| Job | Examples of available capability |
| --- | --- |
| Account research | User profiles, user info, account lookup and top search |
| Content collection | User posts, Reels, post details, tagged-style content endpoints |
| Engagement analysis | Comments, comment replies, likers where exposed |
| Audience research | Followers and following endpoints, subject to what Instagram returns |
| Stories and account extras | Stories and highlights endpoints |
| Discovery | Hashtags, locations, keyword search and GraphQL top search |

That coverage is the main reason to choose HikerAPI over narrower tools. ScrapeCreators, for example, is stronger as a polished multi-platform creator-data API, but an independent comparison notes that it does **not** offer live stories or follower/following lists. HikerAPI does list those capabilities.

The trade-off is data shape. HikerAPI mirrors Instagram’s own mobile, GraphQL and web responses. You often get rich, authentic-looking objects rather than a flattened table, and multiple endpoints may return overlapping versions of the same entity. Your integration should store:

1. The raw response or a compressed archive.
2. The exact endpoint path and parameters.
3. The Instagram user or media ID, not just the username.
4. The request ID or response cost header if available.
5. The timestamp of collection.

Usernames change. User IDs do not change as casually. If your pipeline joins profiles to posts by username alone, a rename can split one creator into two records.

## Two endpoint behaviors that can quietly ruin a scrape

Reading the OpenAPI descriptions turns up details that generic “best Instagram API” lists rarely mention.

### Search cursors are short-lived

The `/gql/topsearch` endpoint accepts a `query` and an optional `end_cursor`. Its own parameter description warns that the cursor is **short-lived**: request the next page promptly or duplicates can appear. It also offers a `flat=true` option to return a flat `items[]` list instead of `stream_rows`.

Practical consequence: do not collect 50 cursors and process them tomorrow from a queue. Page sequentially, persist items immediately, and deduplicate by media ID and user ID anyway.

### Comment sorting affects whether pagination ever ends

`/v2/media/comments` returns about **15 comments per request** according to its catalog description. It accepts a `sort_order` with options including `popular`, `recent`, `meta_verified`, `followers`, `following`, `questions` and `follower_count`.

HikerAPI’s own description says only **`recent`**, newest first, is checked to always reach the end of the list. In other orders, on some posts older than roughly 300 days, Instagram can keep returning a `next_page_id` while repeating comments you already have.

If you are building a comment archive, `sort_order=recent` is the safer default. Pass the same sort order on every page. Add both a seen-comment-ID set and a hard maximum-page guard even then. Never write a loop whose only stop condition is `next_page_id is None` on an old post sorted by `popular`.

A minimal integration skeleton looks like this. Confirm the exact endpoint parameters and your API-key header in the live docs before deploying:

python
import os
import time
import requests

BASE = "https://api.hikerapi.com"
HEADERS = {"x-access-key": os.environ["HIKERAPI_KEY"]}

def get_json(path, params):
    for attempt in range(4):
        r = requests.get(
            f"{BASE}{path}",
            params=params,
            headers=HEADERS,
            timeout=30,
        )

        # Inspect HikerAPI's response headers and log billable calls here.
        if r.status_code in (401, 402, 410, 422, 429) or r.status_code >= 500:
            time.sleep(2 ** attempt)
            continue

        # 400/403/404 can be billable; do not blindly retry them.
        r.raise_for_status()
        return r.json()

    raise RuntimeError(f"Request failed after retries: {path}")

# Newest-first pagination is the documented safer choice for comments.
media_id = "1780000000000000000"
next_page_id = None
seen_comments = set()
pages = 0

while pages < 200:
    params = {
        "id": media_id,
        "sort_order": "recent",
    }
    if next_page_id:
        params["next_page_id"] = next_page_id

    data = get_json("/v2/media/comments", params)
    pages += 1

    for item in data.get("comments", []) or []:
        cid = item.get("pk") or item.get("id")
        if cid and cid not in seen_comments:
            seen_comments.add(cid)
            # Write new records to your database or queue here.

    next_page_id = data.get("next_page_id")
    if not next_page_id:
        break


Treat the field names in that loop as code to adapt to a real response sample, not as a frozen schema. Save one real JSON response from every endpoint you use and write schema tests against it.

## Speed and accuracy: what independent testing actually found

A December 2026 comparison published by GetAnyAPI tested seven profile APIs across 63 sequential profile calls on three public handles, `natgeo`, `airbnb` and `tasty`. HikerAPI recorded:

- **9 out of 9** HTTP `200` responses with matching IDs.
- A maximum follower-count difference of **1** against the cross-service median.
- Post-count values of **32,280 / 4,242 / 5** for the three handles.
- A **median response time of 1,177 ms**, with a range of **817–2,161 ms**.

For context, HeraScrape’s reported median was 1,209 ms and Scrappa’s was 1,283 ms, while ScrapeCreators’ median in that particular test was 2,848 ms. HikerAPI looked fast in that narrow test.

Do not turn that into a guarantee. The benchmark tested profile lookups only, from one machine, on a tiny handle set. It did not test uptime, comments, Reels, stories, hashtags, private accounts or long pagination chains. Follower agreement across services also measured consensus between scrapers, not direct verification with Instagram’s internal database. Live follower counts move, and one-count differences are normal.

Another constraint reported by the Which Social API review is a **15 requests-per-second cap on paid plans**. At 15 RPS, a million requests takes at least 18.5 hours of perfectly saturated request time. A “1,000,000 requests/day guaranteed” tier is about capacity entitlement, not permission to send unlimited concurrent traffic from one client. Design queues around the documented rate limit and handle `429` responses with backoff.

## HikerAPI vs other Instagram scraper APIs

There is no single cheapest Instagram scraper API once units are aligned. Some charge per HTTP call, some per returned post, some per successful profile, and some in credits where comments or profiles consume different amounts.

| Option | Published pricing basis from current pages | Best reason to choose it | Main catch |
| --- | --- | --- | --- |
| **HikerAPI** | $20 per 1,000 requests at Start; $1 Standard; $0.69 Business; $0.60 Ultra. Prepaid balance, no subscription. | Low per-request cost plus followers/following, stories and likers endpoints. | Bills most `400`/`403`/`404` responses; raw/overlapping endpoint shapes; account-pool and compliance questions below. |
| **Bright Data Instagram Scraper API** | Pay per successful record; check its pricing page for the applicable volume rate. New accounts are advertised with 5,000 free monthly credits. | Managed pipeline: proxy rotation, anti-bot handling and parsing are bundled; outputs NDJSON, JSON, CSV, Parquet and more. | Less control over raw Instagram-specific endpoints; async/discovery jobs can run past a synchronous request’s one-minute window. |
| **Apify Instagram Scraper actor** | The third-party `instagram-data-api` actor lists posts from $0.47 per 1,000 on Free/Starter and $0.35 on Business, plus input-read charges such as $1.40 per 1,000 inputs on Starter. | Easy scheduled runs, exports to CSV/Excel/JSON, no-code integrations, pay only for actor results rather than maintaining parsers. | Price depends on what you fetch; details, comments, mentions and stories cost more than basic posts, and some features need a paid Apify plan. Its add-ons can change the bill sharply. |
| **ScrapeBadger** | Charges credits per API request: examples are 8 credits for a standard profile read, 12 for paginated listings, 15 for followers/following and 23 for stories/highlights. | Clean REST design, `GET` endpoints, cursor pagination, social graph and stories, plus async callbacks. | Credits are not dollars until you check its credit-pack pricing; followers are also constrained by Instagram’s visibility limits. |
| **BeatAPI** | Example public profile action at $0.003 per request; site advertises a starting public rate of $3 per 1,000 calls and 93 catalog actions. | One API key and MCP support for agents alongside SEO, web and other social data. | Per-action prices and billing units vary; check each action before scaling. MCP previews can omit data until retrieved separately. |

ScrapeBadger’s documentation supplies a useful warning about followers regardless of which vendor you choose. It says Instagram typically shows a viewer only about the **first 50 followers** of another account, so its `/followers` endpoint stops there, while `/following` can paginate through the full list. HikerAPI’s OpenAPI or marketing coverage of “followers API” should not be read as a promise that you can download a complete 2-million-person follower list from one public account.

Choose by job rather than by the lowest number in a pricing headline:

- **Follower samples, story endpoints, likers and lowest per-request cost:** HikerAPI belongs on the shortlist. Accept its billing and compliance trade-offs.
- **A few million clean post/profile rows for a data warehouse, with minimal parser maintenance:** Bright Data’s managed dataset model or a well-specified Apify actor can be cheaper after engineering time is counted.
- **No-code monitoring with CSV exports:** Apify is usually easier to hand to an operations team.
- **Agent workflows using MCP alongside other data sources:** BeatAPI’s single-key model is worth comparing, even though its starting Instagram price is higher than HikerAPI’s Standard rate.
- **Live comments on very old posts:** test the exact sort order and pagination behavior before signing a contract with any provider. Instagram’s own response behavior, not just the API wrapper, determines whether you reach the end.

## The risks HikerAPI’s pricing page does not emphasize

You should know these before leaving money on a prepaid balance.

### Account-pool risk

An independent October 2026 review, and HikerAPI’s own About-page description as summarized by that review, point to a **managed pool of logged-in Instagram accounts** recovering from login and challenge errors. HikerAPI mirrors Instagram’s mobile, GraphQL and web interfaces.

That architecture is different from scraping only public pages without accounts. The reviewer specifically noted that it may fall outside the reasoning people associate with *Meta v. Bright Data*. Court decisions do not make every subsequent scraping workflow universally legal or immune from enforcement. Accounts can be challenged or banned, endpoints can change, and Instagram can alter response shapes without notice.

If your legal team requires an officially licensed Meta API only, HikerAPI is not that. Meta’s official Instagram APIs are better for accounts you own or manage, publishing workflows and sanctioned integrations, but they do not give general competitors’ public-data firehoses at scraper prices.

### Company and reputation transparency

The same review reported that:

- HikerAPI’s privacy policy placed it in Kazakhstan, but it did not publish a legal entity name and address in the places the reviewer checked.
- Trustpilot had withheld its rating over fake-review guideline issues and removed fake reviews.
- Its 167 paths included 47 tagged legacy, making integrations harder to keep tidy.

Those are trust signals to weigh, not proof that the service will fail tomorrow. They are good reasons to avoid large unused balances, keep your own local copies of purchased data, and verify support responsiveness with the free tier before committing $599.

### No-login convenience does not remove your legal obligations

Even when a provider handles the Instagram login, you remain responsible for what you collect and how you use it. Publicly visible does not mean unrestricted.

For a production system:

- Collect public data only unless you have explicit authorization.
- Do not use follower lists to infer private demographics or sensitive traits.
- Minimize personal data retention and honor deletion requests where applicable.
- Respect platform terms, robots/access restrictions and applicable privacy law.
- Keep credentials server-side and log spend per endpoint.
- Expect schema drift and pin alerts on empty or malformed responses, not just non-200 HTTP codes.

## Which HikerAPI tier should you actually buy?

**Testing an idea:** use the 100 free requests first. Do not deposit $20 until you have confirmed the exact endpoints return the fields you need and your code handles pagination correctly.

**A few thousand occasional lookups:** Start at $20 per 1,000 requests is expensive relative to Standard, but a $20 balance is cheap insurance while learning the catalog. Calculate your error rate before staying on it for long.

**A recurring pipeline below Business scale:** Standard at $1 per 1,000 is the sweet spot. The $100 balance threshold is reasonable for most production projects, and the rate remains locked afterward.

**Sustained high volume:** Business saves $0.31 per 1,000 against Standard. At 1 million requests, that is $310 of savings. Ultra saves another $0.09 per 1,000 against Business, or $90 per million requests. At those volumes, failure billing, endpoint multiplicity and concurrency limits matter more than the last $90.

If your expected monthly volume is 50,000 clean requests, Standard costs about **$50 in requests**, before failed-resource billing and multi-request endpoints. Business would cost about $34.50, but only after tying up $300 in balance to unlock it. For many teams, Standard is the financially sensible tier even when Business looks better in a comparison table.

## Bottom line

HikerAPI is worth buying when you value **endpoint breadth and low prepaid per-request pricing**, especially for followers/following, stories, likers and Instagram-shaped data that managed scrapers often omit. It is less convincing if you want billing strictly per successful record, a single canonical response schema, a fully transparent corporate footprint, or an official Meta-approved data channel.

Start small, measure the billable non-200 rate, log response cost headers, use `recent` for long comment crawls, and do not prepay $599 just to unlock a theoretical rate. You can run that test directly here:

[👉 Open HikerAPI, claim the 100 free requests, and compare the live plans](https://hikerapi.com/p/rj3yk7q8)
