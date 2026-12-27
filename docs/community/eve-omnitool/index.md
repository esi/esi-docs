---
search:
  exclude: true

title: EVE Omnitool
type: service
description: Market prices, cargo appraisal, industry calculators, and live intel for EVE Online, with no account needed for most tools.
maintainer:
  name: Darius Ahachion
  github: piotreka111
---

# EVE Omnitool

<div markdown="1" style="display: flex; flex-wrap: wrap; align-items: center; justify-content: center; gap: .6rem;">
<figure style="width: 48px; margin: 0;">
  <img src="logo.svg" alt="EVE Omnitool logo" style="display: block; width: 100%;">
</figure>

<div class="grid cards" markdown="1" style="flex: 1 1 18rem; margin: 0; grid-template-columns: repeat(2, minmax(0, 1fr));">

* [:octicons-browser-16: __Website__](https://eve-omnitool.com/){ .esi-card-link }
* [:simple-discord: __Discord__](https://discord.gg/gNxs5evzex){ .esi-card-link }

</div>
</div>

EVE Omnitool brings market prices, industry planning, live intel, and a New Eden atlas together in your browser. Check what your cargo is worth, work out what to build, and look for gate camps before you undock.

EVE Omnitool is free to use, and most tools work without an account. Market and universe data comes from ESI, and kills stream in from zKillboard.

## Market

* **Item search:** see buy and sell orders for any item, with the price, quantity, station, security, and distance in jumps.
* **Appraisal:** paste a cargo hold or hangar to get its estimated buy and sell value.
* **Station profit finder:** find items priced well below the local median, with no hauling needed.
* **Missing items:** list everything on sale at one station that nobody sells at another.
* **Trade hubs:** rank station markets by their live orders, or find the hubs close to your route.

![Cargo appraisal with estimated buy and sell values](appraisal.webp)

![Trade hubs along a route from Jita to Amamake](trade-hubs-route.webp)

### Margin finder

Pick two stations to see what you can buy in one and sell in the other. Results compare prices, volumes, margins, and profit per unit side by side, with colors marking losses and margins that fees would eat up. Narrow the list by category, group, minimum margin, or minimum profit.

![Margin finder comparing ship prices between Jita and Dodixie](margin-finder.webp)

## Industry

* **Manufacturing:** break an item down into its full production chain, then price the build with blueprint research, structure and rig bonuses, and job costs included.
* **What to build:** rank blueprints and reactions by profit, or enter the minerals you have and see what to turn them into.
* **Where to build:** compare system cost indices and public industry structures on a map.
* **Mining:** compare ore, ice, and gas by ISK per hour for your ship, skills, and boosts.
* **Reprocessing:** check whether items are worth more as minerals, or find the cheapest compressed ore for a mineral shopping list.
* **Planetary industry:** see which resources a system offers, follow the P0–P4 chain, and compare making a commodity with buying it.

New to mining? The [mining guides](https://eve-omnitool.com/guides) cover ships, ore, crystals, ice, gas, moons, and reprocessing.

![Production chain graph for a Rattlesnake](production-chain.webp)

## Intel

* **Live map:** watch regions light up as kills happen, then open a region to see its systems.
* **Route check:** enter your route to see recent kills and possible gate camps in each system.
* **D-Scan analysis:** paste a directional scan to group ships, structures, and drones by class and share the result with a link.
* **Dashboard:** see the latest kills and the most dangerous systems of the last hour and day.

![Live map of recent kills in Sinq Laison](live-map.webp)

## Universe

* **Sovereignty map:** see who holds each null-sec system, follow active campaigns, and move a slider back in time.
* **Directories:** look up alliances, corporations, regions, planets, and moons.
* **NPC agent finder:** filter agents by level, type, and location, and check the standing each one needs.

![Sovereignty map of New Eden](sovereignty-map.webp)

### System pages

Every system page shows its security, sovereignty, and where its gates lead. The kill history charts ship and pod losses over the last day, week, month, or year, so you can spot the dangerous hours before you travel. You can also browse the system's planets, moons, and stations.

![Amamake system page with kill history charts](system-page.webp)

### Item details

Look up any item to see its description, attributes, and the skills needed to use it, including their prerequisites. The page also lists what the item is built from, and links to its market prices and full production chain.

![Item page with attributes, required skills, and build materials](item-page.webp)

## What do I get by signing in?

Signing in with EVE SSO adds tools that use your own characters' data:

* An overview of your wallet, assets, and trading history.
* Your open orders, showing which ones have been outbid.
* Your contracts, assets, and blueprints across linked characters.
* Shopping lists for hauling runs, favourite items and stations, and an arbitrage scanner.
