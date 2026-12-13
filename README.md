# Is Evoxt Legit? What the 6.0 GHz Claim, the 7-Day Refund Window and All 11 Plans Actually Tell You (Plus Who Should Skip It)

Evoxt is a real company. It trades as Evoxt Sdn Bhd, a Malaysian corporation with registration number 1512671-D, has been selling since 2020, and leaves a paper trail that includes independent benchmark runs and a 98/100 trust scan. It is also a small budget host with refund rules weighted toward the provider, a 6.0 GHz headline that describes a turbo clock rather than sustained speed, and a plan lineup where two of the eleven options are hard to justify.

So the honest answer to "is Evoxt legit" is yes, with conditions. What follows covers the company record, the CPU claim, the refund terms that decide whether the risk is worth it, and which plan to actually buy.

> **Quick verdict:** most readers should start with **VM-1 at $5.99/month** (1 vCPU, 2 GB RAM, 20 GB storage, 1 TB transfer, weekly backup). It is the cheapest plan where a normal Linux workload fits, and it earned the best price-weighted score of any Evoxt plan in the VPSBenchmarks record (80/100). 👉 [Check VM-1's current price and deploy it](https://console.evoxt.com/aff.php?aff=5783)

## All 11 Evoxt plans, current monthly prices

| Plan | vCPU | RAM | Storage / Transfer | Price/month | Deploy |
| --- | --- | --- | --- | --- | --- |
| VM-0.5 | 1 | 512 MB | 5 GB / 500 GB | $2.99 | [ Deploy VM-0.5](https://console.evoxt.com/aff.php?aff=5783) |
| VM-0.75 | 1 | 1 GB | 10 GB / 750 GB | $4.99 | [ Deploy VM-0.75](https://console.evoxt.com/aff.php?aff=5783) |
| VM-1 | 1 | 2 GB | 20 GB / 1 TB | $5.99 | [ Deploy VM-1](https://console.evoxt.com/aff.php?aff=5783) |
| VM-1.5 | 2 | 2 GB | 20 GB / 1.5 TB | $6.95 | [ Deploy VM-1.5](https://console.evoxt.com/aff.php?aff=5783) |
| VM-2 | 2 | 4 GB | 30 GB / 2 TB | $11.99 | [ Deploy VM-2](https://console.evoxt.com/aff.php?aff=5783) |
| VM-3 | 4 | 4 GB | 30 GB / 3 TB | $14.99 | [ Deploy VM-3](https://console.evoxt.com/aff.php?aff=5783) |
| VM-4 | 4 | 8 GB | 60 GB / 4 TB | $23.99 | [ Deploy VM-4](https://console.evoxt.com/aff.php?aff=5783) |
| VM-6 | 8 | 8 GB | 60 GB / 5 TB | $29.99 | [ Deploy VM-6](https://console.evoxt.com/aff.php?aff=5783) |
| VM-8 | 8 | 16 GB | 80 GB / 6 TB | $47.99 | [ Deploy VM-8](https://console.evoxt.com/aff.php?aff=5783) |
| VM-12 | 16 | 16 GB | 80 GB / 8 TB | $60.95 | [ Deploy VM-12](https://console.evoxt.com/aff.php?aff=5783) |
| VM-16 | 16 | 32 GB | 100 GB / 10 TB | $95.99 | [ Deploy VM-16](https://console.evoxt.com/aff.php?aff=5783) |

Three things the table doesn't show. Every plan includes a 1 Gbps port, IPv6, KVM virtualisation and a weekly offsite backup at no extra cost, billed monthly with prepayment available up to three years. The prices above are the Standard network; Premium routes (Hong Kong, Osaka) and Premium Plus (Malaysia Premium) carry the same plan names and the same prices, with one exception, Premium Plus VM-0.5 at $3.49, and faster routes come with smaller monthly transfer allowances. Add-ons are priced separately: extra IP $3/month, extra vCore $3/month, extra gigabyte of RAM $2/month, extra transfer $3/TB on Standard, $12/TB on Premium, $24/TB on Premium Plus.

## Is Evoxt a real company?

Evoxt Sdn Bhd lists a Kuala Lumpur address and the registration number 1512671-D on its own site, and says it was founded in 2020. The domain was registered the same year, which is the kind of detail a throwaway operation rarely gets right. The product line runs wider than VPS: shared hosting, reseller hosting and dedicated servers are sold under the same brand, and those products have separate policies that don't transfer between them.

The company says it has deployed more than 161,610 virtual machines. That figure is Evoxt's own and isn't audited by anyone, so treat it as a scale indicator rather than a fact.

LegitDetector, which screens for the usual scam fingerprints, scored evoxt.com 98/100 in October 2026. The site wasn't flagged by Google Safe Browsing, came back clean on all five abuse feeds the service checks, had no reader scam reports on file, and its certificate covers the correct domain. Two deductions pulled the score down: six sites already flagged as high-risk share the same IP address (−8), and the domain's registrant details sit behind a privacy service (−3). The shared-IP penalty reflects what else lives on the same Cloudflare address rather than Evoxt's own abuse record, which the same report lists as clean.

Payment methods are credit card, debit card, PayPal, Bitcoin and USDt on the Tron network. Signup asks for little beyond a name.

## Is the 6.0 GHz claim real?

Evoxt's entire pitch rests on single-core clock speed: virtual machines running up to 6.0 GHz turbo, set against AWS at roughly 2.4 GHz, Azure and DigitalOcean at about 2.3, and Google Cloud around 2.2. For web servers, game servers, some compilation work and plenty of database queries, one fast core beats four slow ones, and that argument is sound.

The wording matters. "Up to" and "turbo" describe a peak clock a core can hit, not a frequency it holds under sustained load, and Evoxt's comparison uses the published base or general-purpose figures of much larger clouds.

Independent testing gives a clearer picture than either side's marketing. VPSBenchmarks ran several Evoxt plans, most recently on 24 May 2026, and the spread is wider than the marketing suggests:

- **VM-8:** 62/100 performance, 55 price-weighted
- **VM-4:** 60/100
- **VM-1:** 53/100, 80 price-weighted
- **VM-2:** 34/100

Provisioning across six samples averaged 301 seconds, with a median of 175 seconds and a slowest run of 600. Evoxt advertises "ready within 2.5 minutes", and the median lands almost exactly there. The tail doesn't.

A 62 for the largest plan tested is respectable for a host selling at these prices. The 34 for VM-2 is the number worth remembering, and it lines up with how that plan is positioned in the lineup. One caveat from a review that examined the same evidence: there is no controlled, current benchmark proving sustained CPU performance, disk latency, noisy-neighbour behaviour or network throughput. The 6.0 GHz figure is a specification on a product page.

Community feedback, which is self-selected and should be read that way, tends to say the same thing: cheap, fast for the money at this tier, with occasional complaints about an unpolished control panel, possible disk I/O weaknesses and bandwidth limits.

## Two plans in the lineup are bad value

The pricing ladder has two rungs that don't make sense once you do the arithmetic.

**VM-0.75 at $4.99 buys 1 GB of RAM.** VM-1 at $5.99 buys 2 GB, plus 10 GB more storage, plus 250 GB more transfer. One extra dollar doubles the memory. There is no workload where VM-0.75 is the right answer.

**VM-2 at $11.99** sits in a gap. From VM-1.5 at $6.95 you pay $5.04 more and get no additional cores, only 2 GB more RAM and 500 GB more transfer. From VM-3 at $14.99 you pay $3 less and give up half the cores. It is also the plan that scored 34 in the benchmark. If you need four cores, go to VM-3; if you need two, VM-1.5 already has them.

**VM-1.5 is the quiet bargain.** It costs $0.96 more than VM-1 and adds a second core, 500 GB of transfer and nothing else changed. Buying a vCore as an add-on costs $3/month, so the plan step is cheaper than the add-on.

Above VM-1, RAM works out to roughly $3 per gigabyte across the lineup. The standalone RAM add-on is $2 per gigabyte per month, so if memory is the only thing you're short of, the add-on beats moving up a plan.

There is no discounted first term here. Evoxt publishes one monthly price per plan and bills it, so the figures in the table are what recur. VM-1 at $5.99 works out to $71.88 a year if you pay monthly, with the option to prepay up to three years and let account credits auto-apply to future invoices.

## Uptime and support: a guarantee without a status page

Evoxt promises 99.99% uptime, which works out to about 4.3 minutes of downtime a month. What it doesn't provide is a public status page, third-party uptime history, or a published SLA that attaches service credits to a missed target. The guarantee is a statement on a marketing page, not a contract with teeth.

That doesn't mean the servers are unreliable. It means you have no independent way to check, so build your own record. A free monitor like Uptime Kuma running on a box somewhere else will tell you more in two weeks than any review can.

Support runs 4 to 8 hours for a first response in user reports. That fits a small team and is nowhere near the instant chat you get from the large hosts. Open a real ticket during your first week and judge the answer for yourself. 👉 [Deploy VM-1 and run your own uptime and latency checks](https://console.evoxt.com/aff.php?aff=5783)

## The refund rules decide whether "legit" even matters

This is the part that separates a cheap host from a costly mistake, and it is where Evoxt's terms are least friendly.

- **The refund window is 7 days from first deployment, not from payment.** If you buy on Monday and deploy on Friday, you have two days left. Deploy immediately and start testing the same hour.
- **Account credits are not refundable.** A Trustpilot reviewer found this out in July 2025 with a balance still on the account. Top up only what you will spend this month.
- **An IP blocked by the Great Firewall is treated as your problem.** Buy a Hong Kong or Tokyo address, find it unreachable from mainland China, and the refund will generally be refused. Test connectivity the moment the VM is delivered.
- **Bandwidth overages throttle rather than bill.** This one cuts in your favour: you won't get a surprise invoice for going over, you'll get slower speeds.
- **Invoices more than 24 hours overdue mean deletion.** If a card expires or a PayPal subscription fails, you get one day to fix it before the VM is gone. Most hosts allow three to seven. Keep a valid card on file or enough credit to cover the next invoice.
- **Policies differ by product.** Shared hosting carries a 14-day money-back guarantee. Dedicated servers are non-refundable, and cancelling early within the first year can forfeit the final month's fee.
- **DMCA and fraud screening are strict.** The terms reserve the right to ask "suspicious" customers for additional identification. Irrelevant for most buyers, a real constraint for anyone in a grey area.

The pattern is consistent: Evoxt protects itself at the edges, and the 7-day clock starts earlier than most people assume. 👉 [Deploy the plan you actually intend to keep, then test it inside the 7-day window](https://console.evoxt.com/aff.php?aff=5783)

## What actual users say

Trustpilot showed **3.1 from 7 reviews** in September 2026, only two of them posted in the previous 12 months, with Trustpilot noting that Evoxt hasn't recently invited customers to review it. A snapshot taken a few weeks later showed 3.8 from six reviews. The gap between those two numbers is the real finding: six or seven reviews cannot establish a reputation in either direction.

**Positive reports.** A Singaporean user who had a server in 2025 ran into management problems, contacted support, and had the refund handled "really smooth and fast", adding that they would return if they needed another server. A December 2025 review reads "been with them for over a year now, a very nice service." A 2020 review mentions "pretty solid support" with no major server issues, and a 2022 one praises CPU and disk speed while noting the Malaysia-to-Vietnam connection was "a bit slow but acceptable."

**Negative reports.** The July 2025 credit-refund complaint above. A May 2024 review describes a bandwidth-triggered suspension where extra bandwidth was paid for but not activated two days later, with support described as "slow and irrelevant." A September 2026 post titled "SCAM" accuses the company of withholding affiliate commissions and names a staff member. That one is aimed at marketers rather than buyers, but it exists and shouldn't be hidden.

**HostAdvice** ranks Evoxt around 1,990th of roughly 7,000 listed hosts. A 2021 UK reviewer there reported being invoiced for five servers after ordering one, then suspended the following month despite a PayPal subscription in place. The same reviewer said "you do get good server performance" and confirmed the 4-to-8-hour support window.

**The LowEndTalk case** is the one to read in full. A buyer purchased on 7 June 2026 for a personal Headscale/Tailscale coordination server and got 100% packet loss from mainland China, with the assigned IP apparently blocked before delivery. The refund was refused under the GFW policy, and after the buyer destroyed the instance, support reactivated it without consent. One fair qualification: GFW blocking is not unique to Evoxt, and most budget providers don't guarantee China-optimised IPs on standard plans. The Evoxt-specific problems are the refund policy and the reactivation.

## Who should buy Evoxt, and who shouldn't

**Reasonable fit:**

- Development and test machines you can rebuild from a script if they vanish
- Personal sites, small blogs, lightweight APIs and self-hosted tools
- VPN endpoints, coordination servers and monitoring nodes
- Buyers who need a specific region in Asia-Pacific or Europe at a low monthly cost
- Anyone who wants crypto payment and minimal signup data

**Look elsewhere:**

- Production systems that need a contractual SLA with credits and a public incident history
- Anything serving mainland China, unless you test the IP before committing money
- Teams that need managed administration or instant support
- Services that can't tolerate a suspension during a bandwidth or abuse dispute
- Regulated or sensitive data, unless you've reviewed the compliance side independently

## FAQ

**Is Evoxt a scam?**
No. It is a registered Malaysian company (1512671-D) operating since 2020, with real customers, independent benchmark records and a clean result on LegitDetector's abuse and malware checks. The legitimate complaint against it is strict billing and refund terms, not fraud.

**Is the 6.0 GHz real?**
The hardware runs high-clock CPUs and the "up to 6.0 GHz turbo" claim matches the vendor spec. It does not mean every core holds 6.0 GHz under load. Independent scores put Evoxt in the mid-pack: 62/100 for VM-8, 53 for VM-1, 34 for VM-2.

**Can I get a refund?**
Within 7 days of first deployment, yes. Not after. Account credits are non-refundable, GFW-blocked IPs are not grounds for a refund, and dedicated servers are excluded entirely. Shared hosting has a separate 14-day guarantee.

**Does it work from mainland China?**
Sometimes. Several regions are reachable, but IPs on Hong Kong and Tokyo ranges can arrive already blocked. Test the address the moment it's assigned, and do it inside the refund window.

**Which plan should I start with?**
VM-1 at $5.99 for anything real. VM-0.5 at $2.99 if you only need a tiny node. VM-1.5 at $6.95 if you want a second core. Skip VM-0.75 and VM-2.

## How to choose, and two things to do before you pay

Match the plan to the job. A single small site, a VPN endpoint or a Tailscale node fits VM-0.5 at $2.99, though 512 MB of RAM leaves little room. One real workload, a couple of containers or a low-traffic site with a database belongs on VM-1 at $5.99. Needing a second core costs $0.96 more at VM-1.5. Four cores starts at VM-3 for $14.99, which makes VM-2 pointless. If you're serving mainland China, buy the smallest plan first, test the IP from a Chinese connection, and only then commit to a bigger one or a longer prepay.

Two things before you enter card details. Don't top up account credits beyond the next invoice, because that money doesn't come back. And put day seven in your calendar the moment the VM boots, since the refund clock starts at deployment, not at purchase.

Evoxt is a legitimately registered, genuinely cheap host with a fast single core and terms that reward people who read them. If that trade fits what you're building, 👉 [see all 11 plans and current prices on the deploy page](https://console.evoxt.com/aff.php?aff=5783).
