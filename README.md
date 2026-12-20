# ColoCrossing deal guide: what's still in stock, is the $17.99/year VPS actually cheaper than $3.95/month, and which sold-out offers to ignore

The only ColoCrossing deal you can order right now at the advertised price is the Black Friday Cloud VPS line: **1GB for $17.99/year, 2GB for $29.99/year, 4GB for $49.99/year, 8GB for $96.99/year**. The $20 and $25 Xeon dedicated servers on that same page are marked Sold Out, and every annual plan on the older Special Offers page is Out of Stock. If you want monthly billing, the standing entry price is **$3.95/month** for 1GB.

What follows is the full current lineup with prices and stock status, the annual-vs-monthly math (the annual plans ship with smaller disks than the monthly ones), the listings that are dead but still ranking, and the terms that decide whether this host suits you at all.

> **Quick picks**
> - Small site, proxy, bot, or a box to break: **1GB Black Friday VPS, $17.99/year**, which works out to about $1.50/month. 👉 [Check the current Black Friday VPS stock and prices](https://cloud.colocrossing.com/aff.php?aff=2350)
> - Need 4GB of RAM: **$49.99/year** annual, or **$13.95/month** if you want the right to walk away. The annual version has 60GB of disk instead of 100GB.
> - Need real hardware: the **LA Xeon E3-1230v5, 32GB DDR4, 960GB SSD, 100TB transfer at $49.99/month** is the dedicated offer worth checking.

## Every ColoCrossing plan currently on the site

### Black Friday Cloud VPS (annual billing, in stock)

| Plan | RAM / vCPU / SSD | Transfer & port | Price | Status | Order |
| --- | --- | --- | --- | --- | --- |
| BF 1GB | 1GB / 1 / 20GB | 20TB, 1Gbps, 1 IPv4 | $17.99/year | In stock | [Order](https://cloud.colocrossing.com/aff.php?aff=2350) |
| BF 2GB | 2GB / 2 / 40GB | 20TB, 1Gbps, 1 IPv4 | $29.99/year | In stock | [Order](https://cloud.colocrossing.com/aff.php?aff=2350) |
| BF 4GB | 4GB / 3 / 60GB | 20TB, 1Gbps, 1 IPv4 | $49.99/year | In stock | [Order](https://cloud.colocrossing.com/aff.php?aff=2350) |
| BF 8GB | 8GB / 4 / 80GB | 20TB, 1Gbps, 1 IPv4 | $96.99/year | In stock | [Order](https://cloud.colocrossing.com/aff.php?aff=2350) |

The order buttons on these point at dedicated Black Friday SKUs (`black-friday-1gb-ram-vps-2026` and so on), so they're separate products from the monthly catalogue, not a discount applied to it. The page says "limited quantities available" but publishes no end date.

### Standing Cloud VPS (monthly billing)

| Plan | RAM / vCPU / SSD | Transfer & port | Price | Status | Order |
| --- | --- | --- | --- | --- | --- |
| 1GB | 1GB / 1 / 25GB | 20TB, 1Gbps, 1 IPv4 | $3.95/mo | In stock | [Order](https://cloud.colocrossing.com/aff.php?aff=2350) |
| 2GB | 2GB / 2 / 50GB | 20TB, 1Gbps, 1 IPv4 | $6.95/mo | In stock | [Order](https://cloud.colocrossing.com/aff.php?aff=2350) |
| 4GB | 4GB / 3 / 100GB | 20TB, 1Gbps, 1 IPv4 | $13.95/mo | In stock | [Order](https://cloud.colocrossing.com/aff.php?aff=2350) |
| 8GB | 8GB / 4 / 165GB | 20TB, 1Gbps, 1 IPv4 | $24.95/mo | In stock | [Order](https://cloud.colocrossing.com/aff.php?aff=2350) |
| 12GB | 12GB / 6 / 200GB | 20TB, 1Gbps, 1 IPv4 | $39.00/mo | 0 available | — |
| 16GB | 16GB / 8 / 330GB | 20TB, 1Gbps, 1 IPv4 | $45.00/mo | 0 available | — |

Linux and Windows are both supported, and provisioning is instant.

### Dedicated servers

| Plan | Specs | Network & IPs | Price | Status | Order |
| --- | --- | --- | --- | --- | --- |
| Xeon E3-1240v2 | 32GB DDR3, 1TB SSD | 40TB, 1Gbps, 1 IPv4 | $20.00/mo | Sold out | — |
| Xeon E3-1240v3 | 32GB DDR3, 1TB SSD | 40TB, 1Gbps, 1 IPv4 | $25.00/mo | Sold out | — |
| Xeon E3-1230v5 (Los Angeles) | 32GB DDR4, 960GB SSD | 100TB, 1Gbps, /30 IPv4 | $49.99/mo | Listed, check stock | [Order](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Xeon E3-1270v5 (Los Angeles) | 32GB DDR4, 2TB SSD | 100TB, 1Gbps, /30 IPv4 | $59.99/mo | Listed, check stock | [Order](https://cloud.colocrossing.com/aff.php?aff=2350) |

The two Black Friday boxes are DDR3 platforms from the Ivy Bridge and Haswell generations. Cheap for 32GB of RAM, but don't buy them expecting current-generation silicon. The two Los Angeles configs sit on the special offers page with live order links and a "while inventory lasts" note, so availability is the thing to confirm, not the price.

### Cloud Metal (dedicated CPU, cloud-style provisioning)

| Plan | vCPU / RAM / SSD | Transfer | Price | Order |
| --- | --- | --- | --- | --- |
| Cloud Metal 8GB | 4 dedicated cores / 8GB / 120GB | 20TB, 1Gbps | $20.00/mo | [Order](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Cloud Metal 16GB | 8 dedicated cores / 16GB / 250GB | 20TB, 1Gbps | $38.00/mo | [Order](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Cloud Metal 32GB | 8 dedicated cores / 32GB / 500GB | 20TB, 1Gbps | $78.00/mo | [Order](https://cloud.colocrossing.com/aff.php?aff=2350) |

These matter because the 12GB and 16GB Cloud VPS plans are out of stock. If you need more than 8GB of RAM today, Cloud Metal 16GB at $38/month is the realistic in-house upgrade, and 32GB at $78/month undercuts most dedicated boxes with comparable memory.

## Is the annual Black Friday VPS actually cheaper?

Yes, by a wide margin, and the size of the discount changes by tier.

| Plan | Annual price | Monthly plan × 12 | Saved | Disk: annual vs monthly |
| --- | --- | --- | --- | --- |
| 1GB | $17.99 | $47.40 | $29.41 | 20GB vs 25GB |
| 2GB | $29.99 | $83.40 | $53.41 | 40GB vs 50GB |
| 4GB | $49.99 | $167.40 | $117.41 | 60GB vs 100GB |
| 8GB | $96.99 | $299.40 | $202.41 | 80GB vs 165GB |

The 4GB tier is the standout: you pay 30% of the monthly-plan annual cost. It's also where the storage cut hurts most. 60GB instead of 100GB is a 40% reduction, and the 8GB tier loses more than half its disk (80GB against 165GB). On a box holding container images, mail, or backups, that gap is what pushes you into the next tier up, and the next tier up costs more than you saved.

Every plan includes 20TB of transfer on a 1Gbps port and one IPv4 address, annual or monthly. Bandwidth isn't the thing being rationed here; disk is.

There's a second comparison worth making. The 50%-off VPS code **CLOUD5024** appears on ColoCrossing's LowEndBox landing page with no date attached. If it still applies at checkout, a 1GB plan drops to $1.97/month, or $23.64 a year, with 25GB of disk and no annual commitment. The $17.99 annual SKU is still the lower number, so the coupon doesn't beat the Black Friday price. It buys flexibility and 5GB more disk for about $5.65 a year. 👉 [Order the $17.99/year 1GB plan here](https://cloud.colocrossing.com/aff.php?aff=2350)

## Which ColoCrossing deals are dead

A good chunk of what turns up for this search is expired. In order of how often it's still quoted:

**The $12/year and $31/year VPS.** The Special Offers page, dated April 2025, lists 1GB at $12.00/yr, 2GB at $23.00/yr, 4GB at $31.00/yr, 8GB at $49.00/yr and 12GB at $69.00/yr. Every one shows Out of Stock. Those prices are lower than the current Black Friday line, which is exactly why they keep circulating. You cannot buy them.

**The $20 and $25 dedicated servers.** Both E3-1240v2 and E3-1240v3 boxes on the Black Friday page are Sold Out with the order button disabled. No restock date is published.

**12GB and 16GB Cloud VPS.** Both show "0 Available". Anything you read about a $45/month 16GB plan is describing a product you can't currently order.

**FEB50OFF.** The 50%-off Cloud Metal code sits on a page dated April 2025 and its name references February. The underlying Cloud Metal prices ($20/$38/$78) are confirmed on a November 2026 price tracker, so the plans are real; the coupon is the questionable part. Type it into the cart and see, but don't budget around it.

**"Dedicated from $29" and "from $34.95".** Third-party directories list 14 dedicated plans starting at $29/month, with spec sheets that show "1 core" and occasionally "0 vCPU" for a 32GB machine. Those numbers come from automated scraping and don't hold up. Review sites quote $34.95 as the entry dedicated price. The cheapest dedicated configuration I could confirm on an official page with a working order link is the $49.99 Los Angeles box. Treat aggregator pricing as a lead, not a quote.

## What the $49.99 Los Angeles server actually gets you

An E3-1230v5 with 32GB of DDR4, a 960GB SSD, 100TB of monthly transfer on a 1Gbps port, a /30 IPv4 block (four usable addresses), and full root access. The $59.99 version doubles the SSD to 2TB. Both are in Los Angeles, both carry the 100% network uptime SLA and 24/7 ticket support.

Sixty dollars a month for 32GB of DDR4 and 100TB of transfer is a lot of machine for the money. The catch is age: E3-1230v5 is Skylake-era, so single-thread performance trails anything current. It's a good fit for backup targets, bulk storage, game servers, CI runners, and virtualization labs. It's a poor fit for anything latency-sensitive or license-billed per core.

There's also a Buffalo-only annual dedicated offer on the LowEndBox landing page: E3-1240 with 16GB RAM, 250GB SSD or 1TB HDD, 10TB transfer, at **$158.88/year**, or the 32GB version at **$188.88/year**. That's $13.24 and $15.74 per month respectively. If those pages are still live when you read this, it's the cheapest physical hardware ColoCrossing lists anywhere. The page carries no date and the bandwidth is 10TB rather than 40TB, so verify before sending a year of prepayment. 👉 [See the Los Angeles dedicated server listing](https://cloud.colocrossing.com/aff.php?aff=2350)

## Who shouldn't buy ColoCrossing

**Anyone who needs to talk to a human quickly.** Support is ticket-based, 24/7, and that's the only channel described on the product pages. No phone, no live chat.

**Anyone who might want their money back.** ColoCrossing's cloud knowledge base states that it does not offer refunds for Cloud VPS services, and that applies to monthly and annual terms, partial months, and unused time. A $17.99 annual plan is committed money the moment it's paid. Buy the annual tier for workloads you could rebuild on another host in an afternoon; use monthly billing while you're still deciding whether the box performs. 👉 [Start with a monthly 1GB plan at $3.95](https://cloud.colocrossing.com/aff.php?aff=2350)

**Anyone who wants managed support.** These are unmanaged servers. The Master Products and Services Agreement, which governs colocation and custom server orders, adds a 3.5% service charge to invoices paid by card or PayPal (the VPS order form doesn't show it, so ask if it matters to you), and the terms of service reserve the right to bill support at $125 per hour in 15-minute increments. Routine tickets are unlikely to hit that, but the clause exists. Trustpilot shows 2.7 for the brand, which is what a budget unmanaged provider tends to look like.

**Anyone who needs the newest hardware.** The headline Black Friday dedicated boxes are DDR3.

**Anyone who needs a specific city.** ColoCrossing's marketing claims 10 data centers across the US, Canada and Europe. Third-party directories only manage to verify Buffalo and Los Angeles. Colocation is advertised in LA, Dallas and Buffalo, and a 2024 promotion offered Buffalo or Chicago. Pick your location in the cart and confirm it there rather than assuming a city from a blog post.

## Before you check out

1. **Location.** The deals pages mostly show Buffalo and Los Angeles. Whatever the cart offers is what exists for that SKU.
2. **IPv4 count.** Cloud VPS gets one address. Dedicated servers get a /30 block.
3. **Transfer allowance.** 20TB on VPS, 40TB on the Black Friday dedicated boxes, 100TB on the LA E3 v5 servers, 10TB on the Buffalo annual dedicated offer.
4. **Billing term.** Annual pricing is roughly a third of monthly on the 1GB tier and about 30% on the 4GB tier. The trade is disk space and a year of commitment.
5. **Coupon field.** Try CLOUD5024 and FEB50OFF before paying. Both appear on ColoCrossing's own pages, neither page states an expiry, and neither is documented as stackable with the Black Friday annual SKUs.
6. **Currency.** Everything is quoted in US dollars.

## FAQ

**Can I still get the $20 or $25 Xeon dedicated server?**
No. Both are marked Sold Out on the Black Friday page. The cheapest dedicated configuration with a working order link is the $49.99 Los Angeles E3-1230v5.

**Is the $17.99/year VPS still orderable?**
It was when I checked, with a live order button and no published end date. The page only says quantities are limited, so the honest answer is "yes, today."

**Does CLOUD5024 still work?**
Unknown. The landing page that lists it has no date, and ColoCrossing doesn't document whether it stacks with annual SKUs. Test it in the cart before you commit to a billing cycle.

**How much cheaper is annual, really?**
On 1GB, $17.99 against $47.40 for twelve months of the monthly plan. On 4GB, $49.99 against $167.40. The catch is disk: 60GB instead of 100GB on the 4GB tier, 80GB instead of 165GB on the 8GB tier.

**Can I run Windows?**
Yes. The Cloud VPS product page lists both Linux and Windows, and instant provisioning is included on every plan.

## How to choose

Small site, VPN endpoint, monitoring node, or a box you'll rebuild without warning: **1GB Black Friday at $17.99/year**. Nothing else here is close on price per month.

You want 4GB of RAM and care about disk: **4GB monthly at $13.95**, because 100GB is worth more than the $117 you save on the annual version if you'd otherwise outgrow 60GB.

You want 4GB and care about price: **4GB annual at $49.99**. Just check your current disk usage first.

You need more than 8GB of RAM: the 12GB and 16GB VPS plans are out of stock, so look at **Cloud Metal 16GB at $38/month** or a dedicated box.

You need physical hardware: **LA E3-1230v5 at $49.99/month** for 32GB DDR4 and 100TB, or the Buffalo annual E3-1240 at $158.88/year if 10TB of transfer is enough.

Last thing to check before paying: whether your location and the plan you want are both actually available at that moment. Stock on this site moves. 👉 [Check what's in stock at ColoCrossing right now](https://cloud.colocrossing.com/aff.php?aff=2350)
