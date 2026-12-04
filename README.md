# Vast.ai alternatives: is the $0.13/hr 4090 real, when do you actually need an SLA, and who wins for training vs inference? (price tables inside)

Vast.ai's marketplace listed an RTX 4090 at a floor of $0.13/hr and a median of $0.47/hr in the 2 November 2026 snapshot. The floor is real; the median is what a typical rental costs, and the gap between them is where most budgets break. If your job dies when a host disappears, RunPod publishes $0.34/hr for the same card on its Community tier, under Vast's median, and $0.89/hr on Secure when you cannot afford an interruption.

Below: what Vast's snapshot actually says, what the monthly bill looks like once storage and bandwidth land on it, a same-day comparison of the fixed-rate providers, and a rule for each job type.

> **The short version**
> - Experiments you checkpoint, and you will watch the bill: stay on Vast.ai, rent interruptible, delete instances when done. 👉 [Check what Vast.ai hosts are charging right now](https://cloud.vast.ai/?ref_id=893641)
> - Anything that answers requests or must run overnight: RunPod Community at $0.34/hr for a 4090 or $1.99/hr for an H100 PCIe. Secure Cloud at $0.89 and $2.89 when a restart costs you more than the premium.
> - You want to spend nothing to find out: DigitalOcean GPU Droplets, $5 credit valid 90 days, billed per second with a five-minute minimum.
> - You want the marketplace model but a different pool of hosts: TensorDock, consumer GPUs from $0.12/hr, 4090 at $0.35/hr, prepaid balance starting at $5.

## What Vast.ai actually charges, and why there is no plan table

Vast.ai is a marketplace, not a plan-based cloud. Hosts set their own prices, the platform lists 67 GPU models, and rates move with real-time supply and demand, updating hourly. Any "Vast.ai plans and pricing" table you see is either a dated snapshot or invented. This one is dated.

| GPU | Lowest listed | Median | Billing | Live listings |
| --- | --- | --- | --- | --- |
| RTX 4090 | $0.13/hr | $0.47/hr | Per second | [See current rates](https://cloud.vast.ai/?ref_id=893641) |
| H100 SXM | $2.16/hr | $2.40/hr | Per second | [See current rates](https://cloud.vast.ai/?ref_id=893641) |

Snapshot: 2 November 2026. Interruptible instances ran more than 50% below on-demand at the same reading. The other 65 models are not listed here because their numbers would be stale by the time you read this, and a stale number is worse than no number.

The floor and the median are two different products. A $0.13 4090 is a specific machine at a specific moment, often an unverified host with a short window. The $0.47 median is what you get when you need a card this afternoon and cannot wait for the cheap row to reappear.

## Why people leave Vast.ai after the first surprise bill

Reliability on Vast is priced in. The platform scores each host and states that higher reliability usually correlates with higher prices, which means the cheapest rows and the rows you actually want are frequently different machines. Reviewers on Trustpilot describe instances going offline mid-job, bandwidth slower than the listing claimed, and traffic charges they did not see coming.

Three charges sit outside the $/hr figure you compared:

- **Storage keeps billing while an instance is stopped.** It ends only when you delete the instance, not when you shut it down.
- **Bandwidth is charged per byte, at each host's own rate.** Pulling a 20 GB checkpoint costs different amounts on two machines advertising the same hourly price, and it never appears in the $/hr or $/day estimate on the listing card.
- **A zero balance stops every instance you have.** Your GPU is released and running work is interrupted.

The environment varies by listing too. Network, disk and CUDA stack differ from machine to machine, so your Dockerfile pins your code but not the driver underneath it. There is no native serverless product; an idle pod is a rented pod.

👉 [See what Vast.ai hosts are charging per GPU right now, including the reliability tier behind each price](https://cloud.vast.ai/?ref_id=893641)

## Floor versus median: the monthly bill at 730 hours

730 hours is a month of continuous uptime. Every figure below excludes storage, bandwidth and egress, which is exactly where the difference between a $95 month and a $400 month hides.

| Configuration | Hourly | 730 hours |
| --- | --- | --- |
| Vast.ai RTX 4090, floor | $0.13 | $94.90 |
| Vast.ai RTX 4090, median | $0.47 | $343.10 |
| RunPod RTX 4090, Community | $0.34 | $248.20 |
| RunPod RTX 4090, Secure | $0.89 | $649.70 |
| Vast.ai H100 SXM, floor | $2.16 | $1,576.80 |
| Vast.ai H100 SXM, median | $2.40 | $1,752.00 |
| Lambda H100 PCIe | $3.29 | $2,401.70 |
| Thunder Compute A100 80GB | $1.09 | $795.70 |

Two things fall out of that table.

On a 4090, the fixed rate can beat the marketplace. Vast's floor and median differ by 3.6x, and RunPod Community at $0.34 sits below Vast's median. If you rent a 4090 for a week without hunting listings, Vast is the more expensive option, not the cheaper one.

On an H100, the comparison breaks on SKU. Vast's snapshot is H100 SXM at $2.16 to $2.40. RunPod's $1.99 and Lambda's $3.29 are PCIe cards. SXM and PCIe are not the same part, so line up the form factor and the interconnect before you line up the price.

## The alternatives worth comparing, by published rate

Every figure here was read from the provider's own pricing page on 2 November 2026, the same day as the Vast snapshot. Hardware differs by row; the dates do not.

| Provider | Representative rate | What changes versus Vast.ai | Best fit |
| --- | --- | --- | --- |
| RunPod | RTX 4090 $0.34/hr Community, $0.89/hr Secure; H100 PCIe $1.99/hr Community, $2.89/hr Secure; serverless 4090 $1.34/hr; A100 PCIe $1.19/hr Community | Published rates that do not move with demand, a Secure tier for work that cannot be interrupted, serverless endpoints from the same account | Endpoints, demos, jobs you cannot babysit |
| TensorDock | Consumer GPUs from $0.12/hr; RTX 4090 $0.35/hr; H100 SXM5 from $2.25/hr; A100 SXM4 $1.80/hr | Same marketplace shape, second pool of hosts, prepaid balance from $5 | Price-comparing host listings with a small deposit |
| SaladCloud | RTX 4090 $0.16/hr at lowest priority, $0.44/hr at High; RTX 3090 $0.09 to $0.20/hr | vCPU and RAM included in the GPU price, priority chosen per job | Stateless batch and queue-based inference |
| Lambda | H100 PCIe $3.29/hr; A100 40GB from $1.99/hr; Quadro RTX 6000 $0.69/hr per GPU; 8x B200 $6.69 per GPU-hour | One operator's own data-center hardware at a flat per-GPU rate, with reserved contracts for multi-month work | Teams that want a rate card and a named operator |
| Thunder Compute | RTX A6000 $0.35/hr; A100 80GB $1.09/hr, billed per minute | Per-minute billing, no data egress fee listed on the pricing page | Development and fine-tuning on A100 hours |
| DigitalOcean GPU Droplets | RTX 4000 Ada $0.76/hr per GPU; L40S or RTX 6000 Ada $1.57/hr | Per-second billing with a five-minute minimum, $5 credit for 90 days, GPUs next to your existing app servers and storage | Teams already running on DigitalOcean |

The cheapest cell in this table is not automatically the right one. A $0.16/hr 4090 on SaladCloud's lowest priority is a great deal for a rendering queue that can be retried and a poor one for a training run that must keep its place in line.

## Which one fits your job

**A fine-tune with checkpoints goes to Vast.ai, on interruptible instances.** Interruptible capacity ran more than 50% below on-demand in the same snapshot. That discount is compensation for the fact that a higher bidder can take the machine, so the only workloads that should touch it are the ones that can resume from the last checkpoint.

**A live endpoint goes to RunPod.** Serverless 4090s are $1.34/hr, a Community pod is $0.34/hr, and Secure is $0.89/hr when a restart costs you customers. If you want the deployment target in the same account as the training run, this is the shortest path.

**A multi-day pretrain you cannot snapshot, or anything needing a named facility, goes to a fixed-rate provider.** Lambda's H100 PCIe is $3.29/hr, RunPod Secure is $2.89/hr, DigitalOcean's L40S or RTX 6000 Ada is $1.57/hr. You are paying for the fact that no individual host can vanish with your run.

**Rendering, batch and other stateless work goes to SaladCloud or TensorDock.** $0.16/hr at lowest priority or $0.35/hr for a 4090 respectively. The work does not care which machine finishes it, so priority tiers are free money.

## What has to be true for you to stay on Vast.ai

- You can tolerate a host disappearing, because you checkpoint often enough that losing one costs minutes.
- You use interruptible instances for anything that can resume, and accept that a higher bid can end your run.
- You delete instances instead of stopping them, since storage bills until the instance is gone.
- You budget bandwidth as a separate line at the host's rate, not just the hourly GPU rate.
- You keep the balance funded, because a zero balance stops every instance at once.
- You check the listing's reliability score and read the disk and network details, understanding that the higher-scoring hosts charge more.

Miss two or more of those and the marketplace discount gets eaten by the operational overhead within a month.

👉 [Compare Vast.ai's live per-second prices for the exact card you need](https://cloud.vast.ai/?ref_id=893641)

## FAQ

**Is Vast.ai actually cheaper than RunPod?**

On a 4090, only if you catch the floor. Vast's 2 November 2026 snapshot showed $0.13/hr at the bottom and $0.47/hr at the median; RunPod Community publishes $0.34/hr. At the median, Vast is the more expensive of the two. On H100 the comparison is not valid as stated: Vast's $2.16 floor and $2.40 median are SXM cards, while RunPod's $1.99 is a PCIe card.

**Which alternative is most reliable?**

Providers that run their own or partner data centers at fixed rates avoid per-host variation entirely: Lambda at $3.29/hr for an H100 PCIe, RunPod Secure at $2.89/hr, DigitalOcean GPU Droplets. The premium is the price of not having to vet the machine.

**Is there a free credit anywhere?**

DigitalOcean is the only one in this set: $5 valid for 90 days. RunPod, TensorDock, SaladCloud, Lambda and Thunder Compute listed no free credit on their pricing pages.

**Per second or per hour?**

Vast.ai bills per second. RunPod bills per second for pods and serverless. Thunder Compute bills per minute. DigitalOcean bills per second with a five-minute minimum. A ten-minute Vast.ai rental costs ten minutes, which is one of the genuine advantages of the marketplace model.

**Can I run serverless on Vast.ai?**

No native serverless product. Serverless 4090s at $1.34/hr are a RunPod feature, and that is the main reason an inference workload ends up there instead.

## The decision rule, and two checks before you rent

Only experiments with checkpoints and a bill you will actually watch belong on Vast.ai. Anything carrying an uptime promise belongs on a fixed rate, and the premium is $0.87/hr on a 4090 (Secure at $0.89 versus the $0.34 Community rate) or about $0.50/hr on an H100 PCIe.

Before you provision, confirm two numbers on the listing itself: the current median for your card, not the floor, and the storage and bandwidth rates that the $/hr figure leaves out. Both are visible before you launch, and both decide whether the month costs $95 or something considerably larger.

👉 [Open Vast.ai's live GPU list and check the median for your card](https://cloud.vast.ai/?ref_id=893641)
