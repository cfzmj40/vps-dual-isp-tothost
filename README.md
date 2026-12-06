# VPS Dual ISP TOTHOST: Which Line Actually Gives You a Dual ISP IP, What 250Mbps Dedicated Really Means, and Is TOT GT Worth Paying Extra For? (Full Plan Tables and a Picking Rule for Each Use Case)

TOTHOST sells dual ISP IPs on two lines only. **TOT D**, also sold as TOT Duo, puts one dual ISP IPv4 on each VM over a 200Mbps shared port. **TOT GT** puts one to twenty-four dual ISP IPv4 addresses on 250Mbps of dedicated bandwidth with a 90% commitment. Every other line in the catalogue, including the cheap TOT K, ships a single-carrier IP.

Prices split the two lines hard at the bottom and barely at all in the middle. TOT D starts at **213,750 VND/month** for 1 vCPU and 1GB RAM. TOT GT starts at **532,800 VND/month**. Line up the closest pair, TOT D24 at 2 vCPU / 4GB / 40GB for 470,250 VND against TOT GT A at 2 vCPU / 4GB / 40GB for 532,800 VND, and the GT premium is 62,550 VND/month, roughly 13%, for dedicated bandwidth, up to three dual ISP IPs instead of one, weekly backups, HA, and no self-serve control panel.

What follows covers which line hands you which kind of IP, every plan with a price where one exists, what the 90% bandwidth commitment actually promises, three operating details about GT that the sales page doesn't put in front of you, and a rule for picking a plan from your use case.

> **Quick pick**
> - Only need the IP profile on a small VM: **TOT D11** at 213,750 VND/month, or **D12** at 261,250 if 1GB of RAM is too tight.
> - Dual ISP plus HA and room for a real workload: **TOT D24** at 470,250 VND/month.
> - Several IPs per VM, or traffic that would saturate a shared port: **TOT GT A** at 532,800 VND/month, up to 3 dual ISP IPv4, provisioned in 3 to 24 hours, managed through support.
>
> 👉 [Check current TOT GT availability and pricing](https://billing.tothost.vn/aff.php?aff=501)

## Which TOTHOST line actually gives you a dual ISP IP

Five lines, five different IP setups. Getting this wrong is the expensive mistake, because a dual ISP IP is usually the reason someone searches for TOTHOST in the first place.

| Line | IP type | Bandwidth | Location | Dual ISP? |
| --- | --- | --- | --- | --- |
| TOT K | 1 IPv4 + 1 IPv6, single carrier | 100Mbps shared | Hanoi (VNPT / CMC) or Ho Chi Minh City (FPT) | No |
| TOT M | 1 native IPv4, single carrier | 150Mbps shared | Hanoi (VNPT) | No |
| TOT D (Duo) | 1 dual ISP IPv4 | 200Mbps shared | Hanoi (VNPT) | **Yes** |
| TOT GT | 1 to 24 dual ISP IPv4 | 250Mbps dedicated, 90% commitment | Hanoi (VNPT) | **Yes** |
| TOT VDC | 1 to 64 IPv4, native | 200Mbps shared | Hanoi (VNPT) | No |

TOT K is the only line with a southern location, through FPT in Ho Chi Minh City; its Hanoi deployments run on VNPT or CMC. TOT D and TOT GT are Hanoi VNPT only. If you want a dual ISP address in Ho Chi Minh City, TOTHOST doesn't sell one. The HCMC option sits on the single-carrier KVM line.

TOT VDC is a different product shape rather than a bigger VPS. You buy a pool of CPU, RAM and storage plus up to 64 IPv4 addresses, then carve it into your own VMs. That's why it lists native IPv4 and not dual ISP. It suits resellers and agencies managing several environments, and it isn't a substitute for TOT D when the IP profile is the actual requirement.

TOTHOST's own performance dashboard grades the lines K E4, M E3-, D E3- and GT E3. That is the provider scoring itself, so read it as an ordering inside the catalogue, not as an outside benchmark.

## TOT GT plans: dedicated bandwidth and up to 24 dual ISP IPs

Four plans, all VMware, all with HA and unlimited traffic, all on the same 250Mbps dedicated port. CPU, RAM, disk and IP ceiling are what change: 3, 6, 13 and 24 dual ISP IPv4 addresses respectively.

All four sit in **PRE-ORDER** on the store page with the note "ready to use within 3-24hrs". Same-day, not same-minute. If you need a VM running five minutes after payment, this line will disappoint you.

| Plan | vCPU / RAM / SSD | Dual ISP IPv4 | Bandwidth | Price (VND/month)* | Order |
| --- | --- | --- | --- | --- | --- |
| TOT GT A | 2 vCPU Gold / 4GB / 40GB | up to 3 | 250Mbps dedicated, 90% | **532,800** | [TOT GT A](https://billing.tothost.vn/aff.php?aff=501) |
| TOT GT B | 4 vCPU Gold / 8GB / 50GB | up to 6 | 250Mbps dedicated, 90% | **948,600** | [TOT GT B](https://billing.tothost.vn/aff.php?aff=501) |
| TOT GT C | 8 vCPU Gold / 16GB / 200GB | up to 13 | 250Mbps dedicated, 90% | **2,037,600** | [TOT GT C](https://billing.tothost.vn/aff.php?aff=501) |
| TOT GT D | 16 vCPU Gold / 32GB / 500GB | up to 24 | 250Mbps dedicated, 90% | **4,215,600** | [TOT GT D](https://billing.tothost.vn/aff.php?aff=501) |

\*Third-party figures published 29 June 2026; the TOTHOST store pages reviewed showed specs and PRE-ORDER status without prices.

The "up to 3" on the A plan is a ceiling, not the default. The June 2026 price table states each GT price includes one dual ISP IP, and the plan can hold up to three.

## TOT D plans: the cheaper route to a dual ISP IP

Ten plans, 200Mbps shared, exactly one dual ISP IPv4 each, HA included, two snapshots plus a monthly backup. Windows is supported from D12 upward, so D11 is Linux only.

| Plan | vCPU / RAM / SSD | Dual ISP IPv4 | Bandwidth | Price (VND/month)* | Order |
| --- | --- | --- | --- | --- | --- |
| TOT D11 | 1 vCPU / 1GB / 20GB | 1 | 200Mbps shared | **213,750** | [TOT D11](https://billing.tothost.vn/aff.php?aff=501) |
| TOT D12 | 1 vCPU / 2GB / 20GB | 1 | 200Mbps shared | **261,250** | [TOT D12](https://billing.tothost.vn/aff.php?aff=501) |
| TOT D22 | 2 vCPU / 2GB / 40GB | 1 | 200Mbps shared | **384,750** | [TOT D22](https://billing.tothost.vn/aff.php?aff=501) |
| TOT D24 | 2 vCPU / 4GB / 40GB | 1 | 200Mbps shared | **470,250** | [TOT D24](https://billing.tothost.vn/aff.php?aff=501) |
| TOT D33 | 3 vCPU / 3GB / 40GB | 1 | 200Mbps shared | **479,750** | [TOT D33](https://billing.tothost.vn/aff.php?aff=501) |
| TOT D36 | 3 vCPU / 6GB / 60GB | 1 | 200Mbps shared | **650,750** | [TOT D36](https://billing.tothost.vn/aff.php?aff=501) |
| TOT D44 | 4 vCPU / 4GB / 60GB | 1 | 200Mbps shared | **603,250** | [TOT D44](https://billing.tothost.vn/aff.php?aff=501) |
| TOT D46 | 4 vCPU / 6GB / 80GB | 1 | 200Mbps shared | **707,750** | [TOT D46](https://billing.tothost.vn/aff.php?aff=501) |
| TOT D68 | 6 vCPU / 8GB / 100GB | 1 | 200Mbps shared | **869,250** | [TOT D68](https://billing.tothost.vn/aff.php?aff=501) |
| TOT D610 | 6 vCPU / 10GB / 120GB | 1 | 200Mbps shared | **954,750** | [TOT D610](https://billing.tothost.vn/aff.php?aff=501) |

\*Same third-party source and date as the GT table.

Two jumps in that list reward reading the specs instead of the plan number. D33 to D36 costs 171,000 VND more for 3GB of extra RAM and 20GB of extra disk. D36 to D44 goes **down** by 47,500 VND while trading 2GB of RAM for an extra core at the same 60GB of disk. Workloads that care about cores rather than memory should look past the bigger number.

## The other lines, for comparison

| Line | What you get | Price (VND/month) |
| --- | --- | --- |
| TOT K | KVM, 100Mbps shared, 1 IPv4 + 1 IPv6; entry plan K Lite at 1 vCPU / 512MB / 8GB; only line with Ho Chi Minh City | not published in the sources reviewed |
| TOT M | VMware with HA, 150Mbps shared, 1 native IPv4, monthly backup + 2 snapshots, Hanoi VNPT; Windows from the M12 plan | not published in the sources reviewed |
| TOT VDC | VMware resource pool, 200Mbps shared, up to 8 to 64 IPv4 depending on plan, you create and manage the VMs | 580,500 (VDC-01) to 5,301,450 (VDC-06) |

## What the 250Mbps dedicated bandwidth actually promises

Three separate things sit inside that phrase, and only the first is unusual in this price range.

Dedicated means the 250Mbps is provisioned to your VM rather than shared across customers on the same port. That is the real line between GT and everything else TOTHOST sells at 100, 150 and 200Mbps, all of which are shared.

The 90% figure is a commitment level rather than a promise of the full port at every moment. If you plan to push sustained traffic, ask TOTHOST support what happens when the commitment isn't met; the product pages reviewed don't publish an SLA credit.

Traffic is unlimited across all four GT plans, which makes the bandwidth ceiling the constraint that matters rather than a monthly quota. Location is fixed at Hanoi on VNPT, so there's no southern GT and no CMC GT to choose from.

## Three things about TOT GT that aren't in the plan table

**No customer control panel.** TOTHOST states that TOT GT currently has no separate control panel for users and that some VPS management operations have to be handled through TOTHOST support. The company adds that this doesn't mean you lack root or Administrator access inside the operating system. In practice, tasks that are two clicks on the TOT D or TOT M panel become a support round trip on GT. Weigh that against the bandwidth.

**Provisioning is queued.** PRE-ORDER with a stated 3 to 24 hour window. Budget a day, not an hour, and don't schedule a migration around it.

**Backups run on a different rhythm.** GT gets weekly backups. TOT D and TOT M get two snapshots plus a monthly backup. Weekly beats monthly on cadence, but D and M hand you two snapshots you can restore yourself, while recovery on GT goes through the same support channel as everything else. If self-service rollback matters more than backup frequency for your workload, that comparison doesn't come out the way the spec sheet suggests.

👉 [Open the TOTHOST store and check GT stock before you plan the migration](https://billing.tothost.vn/aff.php?aff=501)

## What the prices above are, and what they aren't

TOTHOST's store pages in the version reviewed list plan names, specs and the PRE-ORDER flag, but no prices. The VND figures in this article come from a Vietnamese review published on 29 June 2026, which states that GT prices include one dual ISP IP and the 250Mbps dedicated bandwidth at 90%.

An English-language aggregator separately lists TOT D in US dollars and notes on the page that prices and stock were not confirmed with the provider. Two third-party price sets, no published official price list, and no verified exchange rate attached to either. That's the reason no VND-to-USD conversion appears here: a converted figure wouldn't match the invoice you receive.

👉 [See the live TOT D plan list and current prices](https://billing.tothost.vn/aff.php?aff=501)

## Picking a plan from your use case

- **One dual ISP IP, small site or bot, tightest budget:** TOT D11 at 213,750 VND/month. Linux only.
- **A site that needs 2GB of RAM:** TOT D12 at 261,250, or D22 at 384,750 if you want a second core.
- **Production that needs HA, dual ISP and headroom:** TOT D24 at 470,250, then D46 at 707,750 when the database grows.
- **More than one IP per VM** (proxies, per-site addresses, a gateway): GT A for up to 3, GT B for 6, GT C for 13, GT D for 24.
- **Sustained large transfers, CDN origin, streaming:** GT, because a shared 200Mbps port on D is where you'll hit the wall.
- **Build and resell many VMs:** TOT VDC, accepting native IPv4 rather than dual ISP.
- **Ho Chi Minh City required:** TOT K, which isn't a dual ISP line at all.

👉 [Compare TOT D and TOT GT side by side in the TOTHOST store](https://billing.tothost.vn/aff.php?aff=501)

## FAQ

**What is a dual ISP IP, in practical terms?**
TOTHOST has its own explainer on the subject. The working description used by Vietnamese providers is an IP whose registration and routing show two carriers instead of one, which reads closer to a home broadband connection than to a data-centre block. TOTHOST's dashboard describes the D-series IPs as good quality with some optimised routes. Independent IP-reputation testing isn't something this article can offer.

**TOT GT or TOT D, if I only need the IP?**
TOT D. The cheapest GT plan costs 2.5 times the cheapest D plan, and the near-identical GT A / D24 pair still carries a 62,550 VND/month premium. Pay that only if you need dedicated bandwidth, more than one IP per VM, or weekly backups.

**Can I run Windows?**
Yes on all four GT plans. On TOT D from D12 upward, on TOT M from M12, and on TOT K from K22.

**Is there a control panel?**
TOT K, TOT M and TOT D have one. TOT GT doesn't, and some management operations go through support.

**How long until the VPS is ready?**
TOTHOST states 3 to 24 hours for GT. Provisioning times for the other lines weren't stated on the pages reviewed.

**How can I pay?**
Bank transfer, Visa or credit card, PayPal, and Alipay.

## Before you pay

Confirm two things in the cart: the price for the exact plan you picked, since the store front shows specs and PRE-ORDER status rather than a number, and whether any current TOTHOST campaign applies to your order. Third-party posts from mid-2026 mention seasonal discount codes, none of which can be assumed live now. Enter whatever code you have and watch the total change before completing checkout.

The decision rule in one line: one dual ISP IP on a small box means TOT D; several IPs, dedicated bandwidth, or traffic that would saturate a shared port means TOT GT, with the support queue accepted as part of the deal.

👉 [Start from the TOTHOST billing store and price your plan](https://billing.tothost.vn/aff.php?aff=501)
