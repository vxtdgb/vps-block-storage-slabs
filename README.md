# VPS with block storage: what a terabyte actually costs, how far you can grow without a reinstall, and which slabs are worth it (12 sizes compared)

A terabyte of block storage costs **$5.00 a month** at FranTech, and that rate holds across all twelve slab sizes the company sells, from 256 GB up to 10 TB. Set that against the rest of the market and the spread is wide: Spaceship prices bare NVMe volumes at $70 per TB, Vultr works out to roughly $100 per TB, and the bundled "storage VPS" plans that ship a big disk inside the server land near $13 to $14 per TB because the CPU and RAM come along whether you need them or not.

What follows is the full slab lineup with prices, the attachment rules that decide whether a slab is usable for your setup at all, and the workloads where a $5 terabyte is the wrong purchase.

> **The common case:** a 20 GB / 1 GB KVM slice at $3.50 plus a 1 TB slab at $5.00 comes to **$8.50/month** and gives you a separate terabyte you can detach and move later. Slices start at $2.00/month if you need less. Both pieces have to sit in the same facility.
> 👉 Check current FranTech slice and slab prices

## The full slab lineup: 12 sizes, one flat rate

Every size is priced at the same rate per gigabyte, so picking a slab is about how much data you have, not about chasing a volume discount. FranTech sells these under the BuyVM name; the client area at my.frantech.ca handles billing for both.

| Slab | Price per month | Price per TB | Order |
| --- | --- | --- | --- |
| 256 GB | $1.25 | $5.00 | [ 256 GB slab](https://my.frantech.ca/aff.php?aff=7343) |
| 512 GB | $2.50 | $5.00 | [ 512 GB slab](https://my.frantech.ca/aff.php?aff=7343) |
| 1 TB | $5.00 | $5.00 | [ 1 TB slab](https://my.frantech.ca/aff.php?aff=7343) |
| 2 TB | $10.00 | $5.00 | [ 2 TB slab](https://my.frantech.ca/aff.php?aff=7343) |
| 3 TB | $15.00 | $5.00 | [ 3 TB slab](https://my.frantech.ca/aff.php?aff=7343) |
| 4 TB | $20.00 | $5.00 | [ 4 TB slab](https://my.frantech.ca/aff.php?aff=7343) |
| 5 TB | $25.00 | $5.00 | [ 5 TB slab](https://my.frantech.ca/aff.php?aff=7343) |
| 6 TB | $30.00 | $5.00 | [ 6 TB slab](https://my.frantech.ca/aff.php?aff=7343) |
| 7 TB | $35.00 | $5.00 | [ 7 TB slab](https://my.frantech.ca/aff.php?aff=7343) |
| 8 TB | $40.00 | $5.00 | [ 8 TB slab](https://my.frantech.ca/aff.php?aff=7343) |
| 9 TB | $45.00 | $5.00 | [ 9 TB slab](https://my.frantech.ca/aff.php?aff=7343) |
| 10 TB | $50.00 | $5.00 | [ 10 TB slab](https://my.frantech.ca/aff.php?aff=7343) |

The line that matters most is in the product description, not the price: every listing reads "Attachable Block Storage for Active KVM Slices in **Las Vegas Only**." A slab is an add-on. It does nothing by itself, and it will not attach to a slice running in New York or Luxembourg. If you plan to run the server somewhere else, the slab catalog is irrelevant to you until that changes.

Two more mechanics worth knowing before you buy. Slabs attach over an InfiniBand RDMA fabric with NVMe read and write buffers in front of the spinning disks, and they can be detached from one slice and reattached to another inside the same facility without rebooting either machine. Third-party writeups of the lineup put the ceiling at eight slabs per server, with slabs upgradeable but never shrinkable.

## How a slab differs from a storage VPS with a big disk

A storage VPS puts the disk inside the plan. Buy 2 TB and you buy whatever CPU and RAM come bundled with 2 TB, and the two stay welded together for the life of the server. Contabo's own documentation spells out the consequence: moving to a different storage plan requires a **server reinstall**, and changing storage type requires a reinstall plus a full backup first.

That single constraint is where most buyers get caught, because it only shows up in documentation, never on the pricing page. The same pattern appears across the market:

- **Vultr** lets you resize a block volume, but the resize requires a reboot of the attached instance. In-place downgrades are not supported at all; shrinking means migrating files to a smaller subscription.
- **Spaceship** limits you to three volumes per VM, which caps a single server at 1.5 TB no matter how much you are willing to spend.
- **Contabo** caps its Storage VPS 50 at 1.4 TB of SSD and requires a reinstall to move between storage tiers.
- **FranTech** lets you add capacity by attaching another slab, up to the reported eight-slab ceiling, and detach it later if you move the workload elsewhere.

Decoupling storage from compute is the actual product here. A slice with 1 GB of RAM can carry 10 TB of slab, and the RAM bill stays at $3.50. The reverse is also true: a heavy compute slice can run with no slab at all and you pay nothing for storage beyond its system disk.

## What a terabyte costs when storage is sold on its own

Per-TB pricing only compares cleanly when you know what sits inside the number. Bundled plans hide compute in the rate; bare volumes don't.

| Option | What the per-TB rate covers | $/TB/month |
| --- | --- | --- |
| FranTech Block Storage Slab | Bare HDD-backed storage with NVMe cache; KVM slice billed separately | **$5.00** |
| DartNode Storage VPS | Slab plus vCPU, RAM, SSD boot disk, 1 Gbps unmetered bandwidth | $12.95–$14.44 |
| Spaceship VPS Volumes | Bare NVMe volumes; VM billed separately | $70.00 |
| Vultr Block Storage | Bare NVMe volumes; instance billed separately | ~$100 (from $1 per 10 GB) |

Synteq's page advertises block storage "from $4/TB per month" but publishes no configurations to check that number against, so treat it as a claim rather than a price you can plan around.

The 5x to 7x gap between the top and bottom rows is mostly about what else is in the box. DartNode's $13.90 entry plan includes a vCPU, 1 GB of RAM, a 10 GB boot disk and unmetered 1 Gbps transfer alongside the 1 TB of block storage, so you are buying a working server, not a disk. FranTech's $5 buys a disk and expects you to bring the server. Neither number is wrong; they answer different questions.

The billing details matter as much as the rate. Vultr bills hourly up to a monthly cap calculated on 672 hours, and a stopped instance keeps incurring charges until you destroy it. Spaceship bills volumes separately from the VM, and a volume survives cancellation of the VM it was attached to. Budget for the storage line and the compute line as two separate commitments.

## Where the $5 terabyte stops being a bargain

The client area labels these slabs as HDD, and that is the honest headline. NVMe read and write buffers absorb bursts and make attach/detach feel local, but sustained random I/O on a spinning backend will not match an all-flash volume. For scale: Vultr's NVMe block storage is rated at 10,000 IOPS and 400 MiB/s with a burst of up to 50% for 60 seconds, and Spaceship quotes 40,000 random read IOPS and 4,000 MB/s sequential read on its volumes.

If your workload is a database doing steady random writes, or anything where a slow disk stalls the application, the cheap slab is a false economy. Media libraries, backup targets, log archives and Nextcloud-style file sync do not care about IOPS, and those are exactly the workloads where paying $70 or $100 per TB for flash is money spent on nothing.

Stock is the other caveat, and it is real. Popular slice configurations at popular locations sell out regularly, and the slab catalog is Las Vegas only as currently listed. If you need a server in Europe this week, plan around that.

👉 See which FranTech slabs and slices are currently in stock

## What you pair a slab with

The slice is the part that runs your software, and the entry pricing is low enough that the pairing math stays simple. Slices start at **$2.00/month**, and a dedicated KVM slice with a 20 GB SSD system disk and 1 GB of RAM is **$3.50/month**. That tier handles Plex, a small Nextcloud instance, an rsync target or a seedbox without strain.

Every service includes a free DirectAdmin license, and the add-on list prices a few things people ask about constantly: a DDoS-filtered IP at $3.00/month per IP, automated nightly backups at 10% of the base plan per month, and five free snapshots per location. Bandwidth is unmetered on a 1 Gbps port, which is the reason storage-heavy workloads concentrate here rather than at providers that meter egress.

Slices run in Las Vegas, New York and Roost, Luxembourg. Remember the attachment rule: a slab bought today pairs with a Las Vegas slice, so the region decision comes first and the storage decision comes second.

## Who should buy a bundled storage VPS instead

Three cases where the slab model is the wrong shape.

**You want one server, one bill, one disk.** DartNode's VPS-1 gives you 1 TB of block storage plus a vCPU, 1 GB RAM and 10 GB SSD boot for $13.90/month, or roughly $9/month more than the equivalent FranTech pairing. That premium buys a provisioned server with RAID redundancy, automatic volume attachment on deploy and no second purchase decision. Contabo's Storage VPS 10 runs 300 GB of SSD with 2 vCPU and 4 GB RAM on a 200 Mbit/s port, with the same all-in-one logic. Contabo does not publish pricing in its product documentation, so check the current rate before comparing.

**You need flash performance.** A database, a busy container host or anything measuring latency belongs on NVMe. Buy the smallest volume that fits and accept the $70 to $100 per TB rate, or run the workload on local NVMe storage instead of a network volume.

**You cannot tolerate a stockout.** Budget hosts that refuse to oversell run out of capacity. If a launch date is fixed, a provider with guaranteed instant inventory is worth the premium.

Everyone else, and that includes most people searching for a VPS with block storage, is paying for capacity they will fill slowly and read back rarely. That is the case the slab pricing was built for.

## Questions that come up before ordering

**Can I attach a volume to a server in a different region?** No, and this is universal rather than FranTech-specific. FranTech's slabs are listed as Las Vegas only. Vultr requires the volume and instance to be in the same region. Spaceship states plainly that a volume created in the US cannot attach to a VM in Singapore.

**Does adding storage require a reboot or reinstall?** At FranTech, slabs detach and reattach within a facility without rebooting either server. At Vultr, resizing a volume requires an instance reboot. At Contabo, changing storage plan requires a full reinstall.

**Am I charged for a stopped server?** At Vultr, yes, until you destroy the instance. Check the equivalent policy at whichever host you pick, because "powered off" and "not billed" are different states at most providers.

**How many volumes can one server hold?** Spaceship allows three per VM. FranTech's reported limit is eight slabs.

**Can I shrink a slab later?** No. Slabs are upgrade-only, and Vultr likewise does not support in-place downgrades. Size for the data you expect in twelve months, not the data you have on day one. That is also why the 256 GB slab at $1.25 is a reasonable first purchase: the cost of being wrong is a dollar and a quarter a month.

## Picking a size

Match the slab to the dataset, not to the server spec. A media library or backup target under 2 TB on a Las Vegas slice: take the 1 TB or 2 TB slab and the $3.50 slice, which lands at $8.50 or $13.50 per month. Between 3 TB and 10 TB: one large slab beats several small ones because the rate is identical and you use fewer of the eight slots. Past 10 TB: stack slabs and confirm the count with support before you commit, since the per-server ceiling is the binding constraint, not the price.

Two things to confirm at checkout. The slice and the slab must be in the same facility, and the slab size you pick should be the size you expect to need in a year, because there is no path back down.

👉 Start with a Las Vegas slice and add the slab size you actually need
