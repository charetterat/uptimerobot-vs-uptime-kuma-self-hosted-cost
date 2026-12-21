# UptimeRobot vs Uptime Kuma: Self-Hosted Cost for 20, 100 & 500 Monitors (2026) (updated 2026-12-22)

> At 20, 100, or 500 monitors, choose UptimeRobot Free at €0/month when 5-minute checks fit; for 60-second or faster alerts, compare UptimeRobot at €22–€179/month with one Uptime Kuma VPS at €5.49/month before operator time. Prices captured 2026-12-22.

This cost model compares the official UptimeRobot tiers needed for 20, 100, and 500 monitors with one self-hosted Uptime Kuma deployment on a Hetzner Cloud CPX02. Official public pages were captured on 2026-12-22. The UptimeRobot machine-readable pricing endpoint labels its anonymous amounts as EUR-geo pricing, so this guide keeps all list prices in EUR and labels labor as a scenario input rather than a measured market rate.

> [!NOTE]
> List prices, monitor quotas, check intervals, and platform claims reflect public pages captured on 2026-12-22. VAT, country-specific checkout currency, discounts, SMS/voice credits, backups, multi-region redundancy, incident-response labor, and real CPX02 capacity under 500 one-minute checks are unknown or excluded from the modeled total.

## Contents

- [📊 Monthly cost for 20, 100 and 500 monitors](#monthly-cost-for-20-100-and-500-monitors)
- [🧭 Selection rule and non-fit boundaries](#selection-rule-and-non-fit-boundaries)
- [❓ FAQ and decision checklist](#faq-and-decision-checklist)

## 📊 Monthly cost for 20, 100 and 500 monitors

**Verified official list prices (2026-12-22).** UptimeRobot lists Free at €0/month with 50 monitors and a 5-minute interval; Solo 50 at €22/month billed monthly or €19/month with annual billing and a 60-second interval; Team 100 at €41/month or €35/month annual with a 30-second interval; and Scale 500 at €179/month or €149/month annual with a 15-second interval. Hetzner lists CPX02 at €5.49/month excluding VAT for 1 AMD vCPU, 1 GB RAM, 20 GB NVMe storage, and 20 TB included traffic. Region-specific stock and checkout availability were not verified and are unknown.

| Monitors | UptimeRobot published bill (monthly / annual equivalent) | Fastest published interval on that tier | Uptime Kuma VPS floor | Modeled monthly operator time | Modeled Kuma total | Lower modeled line item |
|---:|---|---|---|---:|---:|---|
| 20 | Free €0 for 5-minute checks; Solo 50 €22 monthly / €19 annual for 60-second checks | 300 sec on Free; 60 sec on Solo | €5.49 | 0.5 h × €40/h = €20.00 | **€25.49** | UptimeRobot in both modes: €0 for 5-minute checks or €22 vs €25.49 for 60-second checks |
| 100 | Team 100 €41 monthly / €35 annual | 30 sec | €5.49 | 1.0 h × €40/h = €40.00 | **€45.49** | UptimeRobot, €4.49 lower than modeled Kuma on monthly billing and €10.49 lower on annual billing |
| 500 | Scale 500 €179 monthly / €149 annual | 15 sec | €5.49 | 2.5 h × €40/h = €100.00 | **€105.49** | Uptime Kuma, €73.51 lower than monthly Scale and €43.51 lower than annual Scale |

**Modeled total formula:** `€5.49 VPS + (operator hours × €40)`. The €40/hour rate, 0.5/1.0/2.5 monthly hours, and one-VPS design are explicit scenario assumptions, not vendor prices or measured workloads. Replace them with your loaded hourly cost and observed maintenance time.

**Probe volume check:** at one check every 60 seconds for a 30-day month, 20 / 100 / 500 monitors schedule 864,000 / 4,320,000 / 21,600,000 probes. Uptime Kuma documents 20-second intervals, but this model holds the interval at 60 seconds; the capacity of a CPX02 for 500 checks is not benchmarked here and is unknown.

| Project | What it is | Tags |
|---|---|---|
| [UptimeRobot official pricing](https://uptimerobot.com/?red=ventur8ceb3d) | Official plan page with the Free 50-monitor tier, paid monitor-count tiers, check intervals, alert re-check behavior, multi-location monitoring, and the machine-readable pricing link used for this 2026-12-22 capture. | `pricing`, `uptime-monitoring`, `hosted` |
| [Hetzner Cloud regular-performance pricing](https://www.hetzner.com/cloud/regular-performance/) | Official shared-cloud table listing CPX02 at €5.49/month excluding VAT with 1 AMD vCPU, 1 GB RAM, 20 GB NVMe, and included traffic; this is the infrastructure floor in the TCO model. | `vps`, `infrastructure`, `self-hosted` |

## 🧭 Selection rule and non-fit boundaries

| Decision signal | Prefer UptimeRobot | Prefer self-hosted Uptime Kuma |
|---|---|---|
| 20 monitors and 5-minute checks are acceptable | Free at €0/month is cheaper than any VPS | Only when policy requires an internal deployment or custom integrations justify the VPS |
| 20 monitors and 60-second checks are required | Solo 50 at €22 monthly or €19 annual is €3.49–€6.49 below the modeled Kuma total | Choose only if actual monthly operator time is below 0.41 h at €40/h versus monthly Solo, or below 0.34 h versus annual Solo |
| 100 monitors | Team at €41 monthly or €35 annual is cheaper in the €40/h model | Choose only if monthly operator time stays below 0.89 h versus monthly Team, or below 0.74 h versus annual Team |
| 500 monitors | Scale starts at 15-second checks and managed multi-location monitoring | At 2.5 h/month and €40/h, Kuma models €43.51–€73.51 lower; choose only if monthly operator time stays below 3.59 h versus annual Scale or 4.34 h versus monthly Scale |
| One outage must be confirmed from independent networks | UptimeRobot re-checks from other data centers and providers before alerting | One VPS is one observation point and is not suitable for independent network confirmation |

**Selection rule:** use UptimeRobot when the bill includes features that would otherwise require multiple regions, status pages, and operations ownership. Use one Uptime Kuma VPS only when it is an internal, operational service you can patch, back up, monitor, and recover.

**Not suitable for a one-VPS design:** teams that need provider-independent outage confirmation, tested 500-check headroom, automatic failover, or after-hours incident response without an on-call owner. UptimeRobot Scale is listed on the self-serve page up to 500 monitors; pricing for more than 500 monitors or custom intervals is an Enterprise quote and is unknown. Uptime Kuma is MIT-licensed software, but the VPS, notification accounts, backups, monitoring of the monitor, and maintenance time remain your responsibility.

| Project | What it is | Tags |
|---|---|---|
| [Uptime Kuma source repository](https://github.com/louislam/uptime-kuma) | MIT-licensed self-hosted monitoring project documenting HTTP, TCP, DNS, push, Docker, and other monitor types, 20-second intervals, and 90+ notification services; no software license fee is charged. | `open-source`, `monitoring`, `docker` |
| [Uptime Kuma official documentation](https://uptime.kuma.pet/docs) | Official installation, configuration, and notification-method documentation; notification providers may require separate accounts and delivery costs that are outside this server-side TCO model. | `docs`, `notifications`, `installation` |

## ❓ FAQ and decision checklist

**Is UptimeRobot Free enough for 20 monitors?** It covers up to 50 monitors at a 5-minute interval for €0/month. It does not provide the 60-second interval; Solo 50 is the first paid tier that does in the captured pricing.

**What is the break-even when my labor rate is different?** Use `(UptimeRobot price − €5.49) ÷ loaded hourly labor rate`. This gives the maximum monthly operator hours before the hosted bill wins. At €40/hour, the monthly-billing thresholds are 0.41 h for 20 monitors on Solo 50, 0.89 h for 100 on Team, and 4.34 h for 500 on Scale. Use the annual-equivalent price for annual thresholds.

**Does €105.49 reproduce UptimeRobot Scale?** No. It is a one-VPS model with 2.5 hours of assumed maintenance and no independent second region. Scale’s captured page lists 15-second checks and multi-location monitoring. Replicating multi-region confirmation on Kuma requires more nodes; the cost, coordination, and failure behavior are unknown.

**Are these prices USD?** The captured UptimeRobot machine-readable page labels its anonymous plan amounts as EUR-geo marketing amounts, and Hetzner’s listed CPX02 price is EUR excluding VAT. USD conversion, country-specific checkout currency, taxes, organization discounts, and future changes are unknown.

**What is excluded from the total?** VAT and sales tax, backups, a second VPS or region, SMS/voice credits, domain and status-page hosting, notification-provider fees, migration, and after-hours incident response. UptimeRobot’s captured pricing lists SMS/voice credits separately; buyer-specific consumption is unknown.

**Decision checklist:** confirm the required check interval, number of independent regions, allowed false-alert rate, recovery objective, monthly maintenance hours, backup policy, and on-call owner. Only then compare the hosted bill with `€5.49 + operator hours × your loaded rate`.

| Project | What it is | Tags |
|---|---|---|
| [UptimeRobot machine-readable pricing](https://uptimerobot.com/pricing.md) | Official machine-readable pricing sheet documenting monitor tiers, monthly and annual amounts, check intervals, annual totals, SMS/voice credit packs, and the EUR-geo currency note used for this comparison. | `machine-readable`, `pricing`, `billing` |

---

## About this list

- **5** entries across **3** sections.
- Compiled from public sources; every linked project carries its own license.
- Last updated: **2026-12-22**.
- Data lives in `data/content.json` — this README is generated, do not edit by hand.

## License

The text and curation in this repository are licensed under CC BY 4.0. Linked projects keep their own licenses.
