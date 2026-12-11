# 3 Openness and trade patterns

## Key finding

Singapore ranks as the third most open economy in the world, with services now accounting for more than half of its exports. Its trade relationships span a diverse range of international partners. Singapore's trade patterns are consistent with the gravity model of international trade, although geographical distance has a slightly stronger influence on trade flows than suggested by the model estimated in class.

## How open is it? {Module 2 · Balance of payments}

![Singapore trades 313% of its GDP](../figures/ch03_openness.png)

**Singapore's total trade is more than three times the size of its economy.** In 2024, combined exports and imports accounted for 313 percent of GDP, placing Singapore third among 172 economies worldwide and second in East Asia and the Pacific. This is considerably higher than Malaysia's 137 percent and the regional average of 58 percent.

**Singapore maintains trade surpluses in both goods and services.** Its goods trade surplus expanded significantly over two decades, rising from $41 billion in 2004 to $172 billion in 2024. The services sector also experienced a remarkable transformation, shifting from a $10 billion trade deficit to a $34.5 billion surplus over the same period. With services exports reaching $399 billion, Singapore ranks sixth globally and first in the region.

<details class="more" markdown="1">
<summary>More: the balances chart, and why openness has fallen since 2008</summary>

![Singapore earns surpluses on goods and services](../figures/ch03_balances.png)

Openness peaked at 437 percent in 2008 and has drifted down as services and domestic activity grew faster than goods trade. It can pass 100 percent because trade is counted gross while GDP is value added.

</details>

## What does it sell, and how much does it make?

![Services rose from 22% to 55% of Singapore's exports](../figures/ch03_export_structure.png)

**Services are becoming an increasingly important part of Singapore's exports.** Combining goods trade data from CEPII's BACI database with services data from the World Bank reveals a significant shift in Singapore's export composition. Between 2004 and 2024, the share of services in total exports increased from 22 percent to 55 percent, led by transport services at 18.9 percent. Electronics remain Singapore's largest category of goods exports, although their share of total exports declined from 26.1 percent to 16.4 percent over the same period.

**Less than half of Singapore's merchandise exports are produced domestically.** The share of re-exports increased from 46.5 percent to 57.5 percent between 2004 and 2024. As a result, gross export figures overstate Singapore's domestic production. To account for this distinction, we use the BACI database, which attributes re-exports to their country of origin. Chapter 5 further examines Singapore's contribution to international trade through a value added approach.

<details class="more" markdown="1">
<summary>More: re-exports, imports and the BACI correction</summary>

The World Bank splits services exports into transport, travel, finance and ICT and business services, and the 12.0 percent it leaves unassigned is shown as other services. On Singapore's own balance of payments figures, which count goods exports at their larger reported value, services are 40 percent of exports.

![Re-exports grew to 58% of merchandise exports](../figures/ch03_reexports.png)

BACI's $332 billion of goods exports in 2024 is about a third below the $505 billion Singapore reports to UN Comtrade.

![Electronics are also Singapore's largest import](../figures/ch03_import_structure.png)

Imports mirror exports, with electronics and instruments at 34.8 percent of goods imports, the signature of an economy that processes inputs and ships them on.

</details>

## Who does it trade with?

<!-- interactive: sankey -->

**Asia is Singapore's primary export market, but no single trading partner dominates.** According to Singapore's own trade figures, mainland China was its largest export destination in 2024, accounting for 14.0 percent of exports, followed by Hong Kong SAR at 11.0 percent and Malaysia at 10.4 percent.

Singapore's diversified export relationships are reflected in its trade concentration index. Based on BACI data, its index of 0.074 ranks as the 45th lowest among 208 exporters worldwide and the third lowest among 37 economies in East Asia and the Pacific. This diversification makes Singapore less dependent on individual markets and helps reduce its vulnerability to economic downturns in any single trading partner compared with its regional neighbours.

<details class="more" markdown="1">
<summary>More: partner shares and concentration over time</summary>

![Singapore's export markets are diversified](../figures/ch03_partner_hhi.png)

![Asia takes most of Singapore's exports](../figures/ch03_partners.png)

Singapore's index has barely moved since 2004 (0.060), while Vietnam's rose from 0.077 to 0.125 as exports to the United States grew.

</details>

## Does its trade follow gravity? {Module 8 · Gravity model · Feyrer 2009}

![Trade falls with distance](../figures/ch03_gravity.png)

**Yes, slightly more tightly than world trade as a whole.** Log exports to each partner in 2024 on log partner GDP and log distance between capitals give:

<!-- include: data/derived/ch03_gravity_eq.md -->

**Distance and size.** A partner 1 percent farther away buys 1.59 percent less, close to the class estimate of −1.46 (and −1.69 on BACI data), and nearby small economies buy more than their size predicts, as expected of a hub. Agreement partners buy about seven times what size and distance predict.

**Distance as a cost.** Feyrer's (2009) Suez Canal experiment finds a sea distance elasticity of about −0.5 in the long run (−0.15 to −0.46 across specifications), less than a third of ours, because distance between capitals also carries history and networks. Chapter 4 asks what Singapore is good at producing.

<details class="more" markdown="1">
<summary>More: the regression table, with BACI, the FTA dummy and the class estimate</summary>

<!-- include: data/derived/ch03_gravity_table.md -->

</details>

<details class="more" markdown="1">
<summary>Sources for this chapter</summary>

World Bank, World Development Indicators; Singapore Department of Statistics and Enterprise Singapore, table M451001; CEPII, BACI HS92 V202601 (Gaulier and Zignago, 2010); UN Comtrade; EC 391 lecture "The Gravity Equation: Geography and Size as Sources of Comparative Advantage" (Prof. Ramondo), slides on gravity determinants, the 2000 and 2024 class estimates and Feyrer's first stage; Feyrer, J. (2009), "The 1967 to 1975 Suez Canal closure: lessons for trade and the trade income link", VoxEU, CEPR, 23 December; Head, K. and T. Mayer (2014), "Gravity equations: workhorse, toolkit, and cookbook", *Handbook of International Economics* 4. Figures generated by `scripts/ch03_trade.py`.

</details>
