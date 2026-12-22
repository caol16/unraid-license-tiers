# Unraid Starter vs Unleashed: Is the Extra $60 Worth It, How Many Drives Do You Really Get, and When Does Lifetime Beat Both?

Starter costs **$49** and covers six attached storage devices. Unleashed costs **$109** and removes the device cap. If the build you're planning needs a seventh counted device — a second parity drive, a mirrored cache pair, one more data disk — buy Unleashed up front: Starter plus the $69 upgrade fee totals **$118**, nine dollars more than buying Unleashed outright.

> **Quick pick:** if your array will grow past four data drives, buy **Unleashed at $109**. Buy **Starter at $49** only when you can list every drive in the finished build and the count stays at six or below. Both are one-time purchases, and neither stops working if you skip the optional $36 yearly update extension.
> 👉 [Compare all three Unraid licenses at current prices](https://unraid.net/pricing?via=a68991)

## All three licenses side by side

Unraid sells three licenses. Only two things change between them: how many storage devices the license allows, and how long you keep getting new releases.

| License | Price (one-time, USD) | Attached storage devices | Updates included | Buy |
| --- | --- | --- | --- | --- |
| Starter | $49 | Up to 6 total, parity included | 1 year, then optional $36/year | [Starter, $49](https://unraid.net/pricing?via=a68991) |
| Unleashed | $109 | No license cap; array up to 30 (28 data + 2 parity) | 1 year, then optional $36/year | [Unleashed, $109](https://unraid.net/pricing?via=a68991) |
| Lifetime | $249 | No license cap; same limits as Unleashed | Lifetime of the product | [Lifetime, $249](https://unraid.net/pricing?via=a68991) |

Prices are the USD figures shown on Unraid's pricing page; local currency and tax are added at checkout.

## What actually changes between Starter and Unleashed?

The device cap and the price. Everything else is the same software: the parity-protected array, ZFS/BTRFS/XFS pools, Docker containers, virtual machines, Community Apps, and WireGuard or Tailscale remote access all come with every tier. There is no feature on Unleashed that Starter is missing, so a comparison of feature lists won't help you decide.

The limits break down like this:

- **Array devices:** 6 on Starter (parity included), 30 on Unleashed (28 data plus 2 parity).
- **Named pools:** 6 on Starter, 34 on Unleashed.
- **Devices per pool:** 6 on Starter, 200 on Unleashed.
- **Total attached storage devices:** 6 on Starter, no license cap on Unleashed.

"Unlimited" on Unleashed and Lifetime means the license stops counting. Your chassis bays, SATA ports, power supply and cooling still count, and Unraid's own documentation says as much.

## Why six devices run out faster than buyers expect

Unraid counts every storage device attached before the array starts, with two exceptions: one eMMC device and one USB device. That means the boot flash drive doesn't eat a slot, but parity does, and so does every cache or pool SSD.

A fairly ordinary build: four data HDDs, one parity HDD, one NVMe cache drive. That's six. The license is now full. Adding a second parity drive for better fault tolerance, or mirroring the cache so a dead SSD doesn't take recent writes with it, pushes you to seven and requires Unleashed. Starter's pool limits don't rescue you either: you can create up to six pools, but the six-device ceiling applies to the total, not to each pool.

This is the single most common way people end up paying the $69 upgrade fee. Count the drives you want in two years, not the ones in the shopping cart today.

## Buying Starter first costs $9, and that's the whole penalty

Unraid publishes fixed upgrade fees, so the "start small, upgrade later" plan has a known price.

| From | To | One-time upgrade fee | Total spent, versus buying direct |
| --- | --- | --- | --- |
| Starter | Unleashed | $69 | $118 (direct: $109) |
| Starter | Lifetime | $209 | $258 (direct: $249) |
| Unleashed | Lifetime | $149 | $258 (direct: $249) |

Every path that passes through Starter costs $9 more than buying the destination license on day one. That's a cheap option premium if you genuinely don't know whether Unraid will stick in your rack, and a pointless $9 donation if you already know you'll want eight drives. Upgrades are handled in the WebGUI under **Tools → Registration**, or from the account portal by choosing **Upgrade Key**.

👉 [View the current license prices and upgrade fees](https://unraid.net/pricing?via=a68991)

## Where the $36 extension fits, and where it doesn't

Starter and Unleashed both include one year of updates. After that, $36 a year keeps you eligible for new releases. Lifetime includes updates for the life of the product and never asks again.

Skip the extension and nothing shuts off. You keep the license, keep running the installed version, and keep receiving patch releases inside your current minor version while that minor version is still supported. Unraid supports the two most recent publicly released minor versions at any time, and a new stable, beta or release-candidate build can push the oldest one out of support. Once your minor version reaches end of life, you stop getting bug fixes and security patches until you extend and move to a supported release.

Two things follow. First, the $36 fee is identical for Starter and Unleashed, so the update policy tells you nothing about which of those two to pick. Second, a lapsed license is a security question rather than a functionality question: an internet-facing server stuck on an unsupported minor version is not a maintained server.

If you already know you'll want current releases for the next five years and would rather not think about it again, that's the case for paying $249 once. 👉 [See what Lifetime costs today](https://unraid.net/pricing?via=a68991)

## Five to seven years in: where Lifetime catches both

Assuming you extend every year to stay current, and assuming the $36 fee doesn't change:

| Years of updates | Starter ($49 + $36/yr) | Unleashed ($109 + $36/yr) | Lifetime ($249) |
| --- | --- | --- | --- |
| 1 | $49 | $109 | $249 |
| 3 | $121 | $181 | $249 |
| 5 | $193 | $253 | $249 |
| 6 | $229 | $289 | $249 |
| 7 | $265 | $325 | $249 |

Lifetime overtakes Unleashed at year five and Starter at year seven. The $36 figure is what Unraid publishes now; the company states prices can change, so treat the later rows as an illustration rather than a contract. Short-lived builds and machines that stay on an older release never reach the break-even point at all.

## Run the trial on your real hardware first

Unraid's trial lasts 30 days with full functionality and no storage-device limit, and it can be extended twice by 15 days for 60 days total. Initial validation at boot needs an internet connection.

Use that window to install with the drive layout you actually intend to run, including the cache mirror you're unsure about. If six devices is the question, the trial answers it for free. It matters more than usual here because **all sales are final** — there is no refund window to fall back on, so the trial is the return policy.

## Which license should you buy?

- **Fixed, small build:** five or fewer drives with no plan to add parity, cache mirrors or new disks. Starter at $49. Nothing about the OS is reduced.
- **Anything that will grow:** a second parity drive, a mirrored cache, or an expansion you already know is coming. Unleashed at $109, bought once.
- **A server you expect to run for five years or more:** Lifetime at $249. Below that horizon, Unleashed plus a few extensions comes out ahead.
- **Already holding a Basic, Plus or Pro key:** keep it. Those legacy licenses retain lifetime updates, and moving to Unleashed puts the account onto the annual extension model. Check what you'd gain in device capacity against what you'd give up before switching.

One license covers one server. A second backup box needs its own key, so budget for it rather than assuming "unlimited devices" means unlimited machines.

## FAQ

**Does Starter limit Docker or virtual machines?**
No. Containers, VMs, pools, Community Apps and remote access are identical across all three licenses. Only the device count and the update window differ.

**Can I upgrade from Starter to Unleashed later?**
Yes, for a one-time $69 fee from **Tools → Registration** or the account portal. You keep the same boot device and array; the license just raises the ceiling.

**What happens if my USB boot drive dies?**
You don't buy a new license. Install Unraid on new media, boot it, then use **Tools → Registration → Replace Key**. The first transfer can be done at any time; later automated transfers are allowed once every 12 months, with support handling exceptions.

**Does the trial have a device limit?**
No. The 30-day trial runs the full OS without a storage device cap, which makes it the honest way to test whether your planned build fits Starter's six-device ceiling.

**Is the $36 fee mandatory?**
No. It's optional and only buys eligibility for new releases. Decline it and your server keeps running the version it has.
