---
title: "Two 6K Monitors and 10Gb Ethernet on a Mac: The Thunderbolt Bottleneck I Did Not Expect"
description: "I chained two 6K monitors and a 10Gb Ethernet adapter off one Thunderbolt port on my Mac. NAS writes fell from 606 to 121 MB/s. Here is what I found out."
pubDatetime: 2026-12-09T10:00:00.000Z
draft: false
tags: [monitors, 6k, macos, thunderbolt, thunderbolt-4, thunderbolt-5, networking, 10gbe, performance, benchmarks, hardware]
ogImage: /images/thunderbolt-6k-10gbe-bottleneck-og.png
---

## TL;DR

A reader asked whether my two [6K monitors](/2026/12/07/why-i-replaced-two-4k-monitors-with-two-6k-monitors/) need one cable to the Mac or two, so I tried one: both monitors and my 10Gb Ethernet adapter chained off a single Thunderbolt port. It worked, and writes to my NAS dropped from 606.0 MB/s to 120.8 MB/s. Moving only the Ethernet adapter to its own port fixed it, and [the Mac itself shows why](#what-my-mac-says-about-that-cable).

---

![Two panels. Ethernet on the monitor chain: 120.8 MB/s writing to my NAS. Ethernet on its own port: 606.0 MB/s. Same Mac, same monitors, same adapter.](/images/thunderbolt-6k-10gbe-bottleneck-og.png)

## A question from LinkedIn

Two days ago I wrote about [replacing two 4K monitors with two 6K monitors](/2026/12/07/why-i-replaced-two-4k-monitors-with-two-6k-monitors/). That post was about pixels. I did not say a word about cables.

Justin Grant noticed. He asked on LinkedIn how the monitors connect to the Mac, whether I use a dock, and then the question that started all this: "Do you connect two cables to your Mac or just one?" He runs two 4K monitors through a dock, with a single cable to his MacBook Pro, and likes how convenient that is.

I take Justin's questions seriously. When I was choosing a logo for Connection Road, he wrote up his opinions of the candidates, and I still think about those editorials, including the one about the logo that looked like kids being steamrollered by a bowling pin. A person who can see that in a logo can see a hole in a blog post.

My honest answer at the time was short. Each monitor was plugged into its own port on the Mac. I told him I would try the [daisy chain](https://en.wikipedia.org/wiki/Daisy_chain_(electrical_engineering)) and report back. Thank you, Justin. This post is the report.

## The hardware

- **Computer:** a [16-inch MacBook Pro](https://www.amazon.com/dp/B0DVDZ3J9L?tag=petkelsblo-20) with an M4 Max and 64 GB of memory. Apple's [tech specs](https://support.apple.com/en-us/121554) list three Thunderbolt 5 ports at up to 120 Gb/s, and support for up to three 6K displays at 60 Hz over Thunderbolt.
- **Monitors:** two [ASUS ProArt PA32QCV](https://link.amazon/B0dFwWbOU) displays, 6016 × 3384 at 60 Hz, both set to "looks like 3008 × 1692". ASUS lists the panel as 10-bit and the ports as "[Thunderbolt 4 x 2 (Daisy Chain)](https://www.asus.com/displays-desktops/monitors/proart/proart-display-6k-pa32qcv/techspec/)": one port for the computer, one for the next device.
- **Network adapter:** a [QNAP QNA-T310G1S](https://www.amazon.com/dp/B07KTLP44W?tag=petkelsblo-20), a Thunderbolt 3 adapter with one 10Gb [SFP+](https://en.wikipedia.org/wiki/Small_Form-factor_Pluggable) port. It carries [10Gb Ethernet](https://en.wikipedia.org/wiki/10_Gigabit_Ethernet), but through an SFP+ cable and not the usual Ethernet jack. macOS loads its Aquantia AQC107 driver for it and reports a 10 Gb/s link.
- **Switches:** two of them. A [QNAP QSW-308-1C](https://link.amazon/B0eUn8ZRe) sits between the laptop and the NAS: the adapter and the NAS each plug into one of its 10Gb SFP+ ports, so every file in these tests crosses it. A [TP-Link TL-SX105](https://www.amazon.com/dp/B09CYNHL4S?tag=petkelsblo-20), a 5-port unmanaged 10Gb Ethernet [switch](https://en.wikipedia.org/wiki/Network_switch) that I bought recently, hangs off the QNAP switch and connects the two Mac Studios I use for AI processing, an [M1 Max](https://www.amazon.com/dp/B0DTZNHBY8?tag=petkelsblo-20) and an [M5 Max](https://www.amazon.com/dp/B0HGKSQMX6?tag=petkelsblo-20).
- **Storage:** a [QNAP TS-932X](https://www.amazon.com/s?k=QNAP+TS-932X&tag=petkelsblo-20), a 9-bay [NAS](https://en.wikipedia.org/wiki/Network-attached_storage) with two 10Gb SFP+ ports, mounted as an [SMB](https://en.wikipedia.org/wiki/Server_Message_Block) 3.1.1 share.
- **Benchmark:** [Blackmagic Disk Speed Test](https://apps.apple.com/us/app/blackmagic-disk-speed-test/id425264550), pointed at that share.

The MacBook has three Thunderbolt ports. Two monitors and an Ethernet adapter can use every one of them, which is exactly why one cable is tempting.

## The experiment: two ways to plug in the same three things

### Configuration 1: everything on the monitor chain

One cable from the Mac to the first monitor. A second cable from that monitor to the second monitor. Then, because the second monitor still has a free Thunderbolt port, the Ethernet adapter goes there, at the end of the chain.

![Configuration 1: MacBook Pro to ASUS 6K monitor 1 to ASUS 6K monitor 2 to the 10Gb Ethernet adapter, then over 10 Gb/s SFP+ through the QNAP switch to the QNAP NAS, with a TP-Link Ethernet switch and two Mac Studios on a side branch, all through one Thunderbolt port on the Mac. Measured: write 120.8 MB/s, read 582.2 MB/s.](/postimages2024/2026-12-09-two-6k-monitors-10gbe-thunderbolt/config-1-ethernet-on-monitor-chain.svg)

It is a lovely idea. One cable into the laptop gives you two 6K screens, the wired network and power. Both screens lit up and the network came up. Everything worked.

### Configuration 2: Ethernet on its own port

The monitors stay chained exactly as before. The only change is that the Ethernet adapter's cable moves from the back of the second monitor to a second port on the Mac.

![Configuration 2: port 1 of the MacBook Pro goes to monitor 1 and on to monitor 2. Port 2 goes directly to the 10Gb Ethernet adapter, then over 10 Gb/s SFP+ through the QNAP switch to the QNAP NAS, with a TP-Link Ethernet switch and two Mac Studios on a side branch. Port 3 is free. Measured: write 606.0 MB/s, read 990.8 MB/s.](/postimages2024/2026-12-09-two-6k-monitors-10gbe-thunderbolt/config-2-ethernet-on-own-port.svg)

Same Mac, same monitors, same adapter, same switch, same NAS, same benchmark. One cable moved.

## The results

<div class="pk-pair">
  <figure class="pk-fig">
    <img src="/postimages2024/2026-12-09-two-6k-monitors-10gbe-thunderbolt/blackmagic-ethernet-on-monitor-chain.png" alt="Blackmagic Disk Speed Test showing 120.8 MB/s write and 582.2 MB/s read" width="1100" height="1155" loading="lazy" />
    <figcaption>Network storage performance with the 10Gb Ethernet adapter sharing the Thunderbolt monitor chain.</figcaption>
  </figure>
  <figure class="pk-fig">
    <img src="/postimages2024/2026-12-09-two-6k-monitors-10gbe-thunderbolt/blackmagic-ethernet-on-own-port.png" alt="Blackmagic Disk Speed Test showing 606.0 MB/s write and 990.8 MB/s read" width="1100" height="1119" loading="lazy" />
    <figcaption>Network storage performance after moving the 10Gb Ethernet adapter directly to an unused Thunderbolt port on the MacBook Pro.</figcaption>
  </figure>
</div>

| Configuration | Write (MB/s) | Read (MB/s) |
|---|---:|---:|
| Ethernet on the Thunderbolt monitor chain | 120.8 | 582.2 |
| Ethernet connected directly to the MacBook | 606.0 | 990.8 |

![Bar chart of the four results on a scale from 0 to 1,300 MB/s, with a dashed line at 1,250 MB/s, the most a 10Gb Ethernet link can carry](/postimages2024/2026-12-09-two-6k-monitors-10gbe-thunderbolt/nas-speed-by-configuration.svg)

Put as ratios:

- Writes were **5.02 times faster** with the adapter on its own port. Seen from the other side, sharing the chain cost **80.1%** of my write speed.
- Reads were **1.70 times faster**. Sharing the chain cost **41.2%** of my read speed.

Three notes so these numbers are not oversold:

- Each is a single reading. Disk Speed Test runs in a loop, alternating write and read, and each screenshot is what was on screen when I took it.
- Before any of this, I was used to seeing roughly 400 MB/s write and 900 MB/s read on this NAS. Those are things I remember noticing over the months, not a controlled test. The new direct numbers are better than that, which I did not expect either.
- The dashed line on the chart is the ceiling. A 10 Gb/s link divided by 8 bits is 1,250 MB/s, and no real file copy reaches it, because Ethernet, TCP and SMB all take their share. Reading at 990.8 MB/s is about as good as this gets.

One more thing about that write number: 120.8 MB/s is 0.97 Gb/s, which is suspiciously close to plain gigabit Ethernet. My first thought was that the adapter had fallen back to a 1 Gb link. It had not. The same connection was reading at 582.2 MB/s, which is 4.66 Gb/s, far more than a gigabit link can do. Something was squeezing one direction only.

## Why Blackmagic Disk Speed Test and not iperf3

A network engineer would reach for [iperf3](https://github.com/esnet/iperf), which measures the network and nothing else. It would be the right tool for pinning down the cause, and I have not run it yet.

I used Disk Speed Test because it measures what I actually care about. A file going to my NAS travels through Thunderbolt, the network adapter, the switch, TCP/IP, SMB, the NAS's filesystem and its disks. Disk Speed Test exercises all of that at once and reports the one number that matters to me: how fast my files move.

The weakness is the same as the strength. With that many parts in the path, a single reading can be off because the NAS was busy or a cache was warm. What makes this comparison worth publishing is that every part of the path was identical in both runs except one cable, and a factor of five is not caching noise. More runs would still make it better, and they are on the list [further down](#tests-i-have-not-run-yet).

## Thunderbolt 4 and Thunderbolt 5 in plain terms

[Thunderbolt](https://en.wikipedia.org/wiki/Thunderbolt_(interface)) is a cable that carries other things inside it. Each of those things travels in what the spec calls a tunnel:

- **[DisplayPort](https://en.wikipedia.org/wiki/DisplayPort) tunnels** carry the picture for each monitor.
- **[PCI Express](https://en.wikipedia.org/wiki/PCI_Express) tunnels** carry data for devices that behave like expansion cards. My Ethernet adapter is one: a PCIe network card on the far end of a cable.
- **USB tunnels** carry the USB ports on the back of a monitor or dock.

The generations differ in the size of the cable they all share:

| | Thunderbolt 4 | Thunderbolt 5 |
|---|---|---|
| Link speed | 40 Gb/s each way | 80 Gb/s each way |
| With Bandwidth Boost | not available | up to 120 Gb/s out, 40 Gb/s back |
| PCIe data | 32 Gb/s | double Thunderbolt 4 |
| DisplayPort | 1.4 | 2.1 |

Intel describes [Thunderbolt 5](https://www.intel.com/content/www/us/en/newsroom/news/intel-introduces-thunderbolt-5-standard.html) as 80 Gb/s in both directions, with Bandwidth Boost shifting to as much as 120 Gb/s outbound when it "[detects high-volume video traffic](https://www.intel.com/content/www/us/en/learn/thunderbolt-5-for-gaming.html)". The cable has four high-speed wire pairs. Normally two send and two receive. Boost turns one of them around, so three send and one receives, which is why only 40 Gb/s is left coming back.

None of that happens on my desk, and this is the first surprise. A Thunderbolt link runs at the speed both ends can manage. My Mac's port is Thunderbolt 5. The controller inside each monitor is Thunderbolt 4. So the cable between them is a 40 Gb/s cable, and plugging it into a Thunderbolt 5 computer does not change what the monitor is. macOS says so directly:

```bash
system_profiler SPThunderboltDataType
```

```text
Thunderbolt/USB4 Bus 0:
    Port:
        Status: Device connected
        Speed: 40 Gb/s
      PA32QCV:
        Mode: USB4
        Port (Upstream):
            Speed: 40 Gb/s
          PA32QCV:
            Port (Upstream):
                Speed: 40 Gb/s

Thunderbolt/USB4 Bus 1:
    Port:
        Status: No device connected
        Speed: Up to 120 Gb/s
```

That is trimmed, but the numbers are as printed: 40 Gb/s to the first monitor, 40 Gb/s from the first monitor to the second, and an empty port next to them offering up to 120.

The same goes for the 64 GB of memory in the Mac. It is nice to have and it has nothing to do with this. Memory decides how much the computer can hold. The cable decides how much can leave per second.

A daisy chain makes the sharing worse in a specific way. Everything for every device on the chain has to pass through the first cable. The picture for monitor 2 goes through the cable to monitor 1. In configuration 1, so did every byte headed for the NAS.

## How much data is two 6K monitors?

Here is the arithmetic for one monitor:

- 6016 × 3384 = 20,358,144 pixels per frame
- 60 frames per second
- 30 bits per pixel for 10-bit RGB, or 24 bits for 8-bit

6016 × 3384 × 60 × 30 = **36.64 Gb/s** per monitor at 10-bit, or 29.32 Gb/s at 8-bit. Two monitors at 10-bit come to 73.29 Gb/s. Those figures count only the pixels you see. Real video signals also carry blanking intervals and encoding overhead, so the true numbers are higher.

A 40 Gb/s cable cannot carry 73 Gb/s. It cannot even hand one monitor its 36.64, because Thunderbolt 4 carries DisplayPort 1.4, and the fastest DisplayPort 1.4 mode (called HBR3, on four lanes) has [25.92 Gb/s of room for video](https://en.wikipedia.org/wiki/DisplayPort). So the picture has to be compressed.

The standard way is [Display Stream Compression](https://en.wikipedia.org/wiki/Display_Stream_Compression), or DSC. It squeezes each pixel into fewer bits, quickly enough that it adds almost no delay. [VESA](https://vesa.org/vesa-display-compression-codecs/), which publishes it, calls the result "visually lossless": not identical bit for bit, but meant to be indistinguishable to the eye. VESA's own table lists 3:1 for 8-bit color and 3.75:1 for 10-bit color when compressing to 8 bits per pixel. ASUS lists the monitor's own DisplayPort input as "DisplayPort 1.4 DSC".

If I assume 3:1, the sums look like this:

| Device | Uncompressed 10-bit RGB | Illustrative 3:1 DSC |
|---|---:|---:|
| First 6K monitor | 36.64 Gb/s | 12.21 Gb/s |
| Second 6K monitor | 36.64 Gb/s | 12.21 Gb/s |
| Both monitors | 73.29 Gb/s | 24.43 Gb/s |
| 10Gb Ethernet | 10 Gb/s | 10 Gb/s |
| Combined outbound demand | 83.29 Gb/s | 34.43 Gb/s |

34.43 is less than 40. By this table everything fits, with room to spare, and I should have seen no slowdown at all.

The table is wrong in two ways, and both are instructive. The 3:1 is a number I picked to make the example work. I do not know what ratio my Mac and these monitors settled on, and macOS does not show it. And the table treats the cable like a bucket, where each device pours in what it uses and the rest is free. Thunderbolt does not share bandwidth that way.

## What my Mac says about that cable

A picture cannot wait. If a frame arrives late, you see it. So when a DisplayPort tunnel is set up, the software that manages the link sets bandwidth aside for it in advance, sized from the DisplayPort link the two ends agree on. Microsoft's [USB4 design notes](https://learn.microsoft.com/en-us/windows-hardware/design/component-guidelines/usb4-design-details-and-general-requirements) describe how Windows does it: the connection manager reserves bandwidth for each display tunnel from the capabilities of its two ends, and PCIe and USB share what is not reserved.

macOS keeps its own version of those reservations in the I/O Registry, and you can read them:

```bash
ioreg -lw0 | grep -E '"(Link Bandwidth|Required Bandwidth Allocated)"'
```

The command prints a long list with no labels. I matched lines to ports by walking the full `ioreg -lw0` tree, and these are the four that describe the two cables in my monitor chain. The labels on the left are mine:

```text
MacBook port, facing monitor 1     "Link Bandwidth" = 400   "Required Bandwidth Allocated" = 5
Monitor 1 port, facing the MacBook "Link Bandwidth" = 400   "Required Bandwidth Allocated" = 395
Monitor 1 port, facing monitor 2   "Link Bandwidth" = 400   "Required Bandwidth Allocated" = 3
Monitor 2 port, facing monitor 1   "Link Bandwidth" = 400   "Required Bandwidth Allocated" = 173
```

Apple does not document these fields, so here is my reading and my reasons for it. The units look like tenths of a gigabit: a link that System Information calls 40 Gb/s shows 400, and the Mac's 120 Gb/s-capable adapters show 1200. The 173 on the second monitor matches 17.28 Gb/s, which is exactly the video capacity of a four-lane DisplayPort link at the next speed down from HBR3 (called HBR2). And the big numbers sit on the monitor end of each cable while the small ones sit on the end facing back toward the Mac, which is what you would expect if each port counts what arrives at it, since pictures only travel one way.

Read that way, the cable from my Mac to the first monitor looks like this:

![Two bars, each the full 40 Gb/s link. Toward the monitors, 39.5 Gb/s is set aside for the two displays and 0.5 Gb/s is not. Back toward the Mac, 0.5 Gb/s is set aside and 39.5 Gb/s is not.](/postimages2024/2026-12-09-two-6k-monitors-10gbe-thunderbolt/monitor-link-bandwidth-set-aside.svg)

Of the 40 Gb/s heading toward the monitors, **39.5 Gb/s is set aside for the two displays**: about 22 for the first and 17.3 for the second. Half a gigabit per second is left over. In the other direction almost nothing is set aside.

Those numbers also settle the compression question from the last section. A picture that is 36.64 Gb/s uncompressed is being carried in 17.3 Gb/s to the second monitor and in about 22 Gb/s to the first, so at 10-bit it is being reduced by at least 2.1 to 1 for the second monitor and 1.7 to 1 for the first. That is consistent with DSC. I cannot see DSC named anywhere in the registry, so I am inferring it from the arithmetic.

One caution matters here. I read those values today, with the Ethernet adapter already back on its own port. I do not have the same reading from configuration 1. The display side should not care where the Ethernet adapter is plugged in, but "should not" is not a measurement.

There is a public example of the same squeeze, and it comes from Intel's own engineers. The Linux Thunderbolt driver had to be adjusted so that two displays could both get an HBR2 link on a 40 Gb/s cable, and the [commit message](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=f0b94c1c5c7994a74e487f43c91cfc922105a423) lays out the budget: 17,280 Mb/s for each display tunnel, and 1,350 Mb/s reserved for USB and PCIe together, for a total of 35,910 out of a usable 36,000. That is Linux, not macOS, and I am not claiming the two behave the same. It does show that "two big displays leave about a gigabit for everything else" is a known outcome of the design and not something peculiar to my desk.

## Why writes suffered so much more than reads

Pictures travel one way: from the Mac to the monitors. A write to the NAS travels the same way, out of the Mac and down the chain. So in configuration 1 my file data was competing with two 6K pictures for the same direction of the same cable, and the pictures had first claim on 39.5 of its 40 Gb/s. A write speed of 0.97 Gb/s is the right size for what was left.

A read travels the other way, from the NAS back to the Mac, in the direction where almost nothing is set aside. That fits too: reads were hurt far less.

Reads were still hurt, though, by 41.2%, and a simple "the outbound direction was full" story does not explain that. Data moving toward the Mac needs a steady stream of small messages going the other way, and all of them had to use the crowded direction:

- **TCP acknowledgments.** The Mac has to keep telling the NAS what it has received. If those are delayed, the NAS slows down.
- **PCIe flow control.** A PCIe link has its own bookkeeping in both directions. The far end can only send as fast as the near end confirms it has room.
- **SMB requests.** Every chunk of a file read starts with a request from the Mac.

Other things could be involved, and I cannot rule any of them out from two screenshots:

- How the Thunderbolt 4 controller inside each monitor schedules PCIe traffic next to video
- The monitors' firmware
- How macOS divides a link, which Apple does not document
- The adapter connecting in Thunderbolt 3 mode, two hops down a Thunderbolt 4 chain, on a Thunderbolt 5 computer
- The NAS being busier, or its cache being warmer, during one run than the other
- The two Mac Studios on the same network using the NAS during one run and not the other

So the direction story fits the write result well and the read result only partly. I am comfortable saying the shared cable is the cause, because it is the only thing I changed. I am not comfortable saying which mechanism inside the cable did it.

## Is this expected, or something to report?

I do not think anything here is broken. The monitors showed a perfect picture, which is what the reservations are for, and the network kept working. Nothing I have found suggests a defect in the ASUS monitors, the Mac or the adapter. What I found is that the ASUS daisy chain, with two of these monitors at full resolution, leaves much less room for other devices than "40 Gb/s" suggests.

ASUS does not say that anywhere I could find. Its spec page lists the ports and the daisy-chain feature, and no figure for how fast a device plugged into the monitor will run. These are the questions I would like ASUS to answer:

- With two PA32QCV monitors chained at 6016 × 3384 and 60 Hz, how much bandwidth is left for a device on the second monitor's Thunderbolt port?
- How does the monitor's Thunderbolt controller divide a link between video and PCIe data?
- Is a write speed near 1 Gb/s through the chain what ASUS would expect?
- Are there known differences with Thunderbolt 5 Macs?
- Could a firmware update change any of this?
- Why would traffic coming back toward the computer slow down as well?

Apple and QNAP may have something to say too, since the Mac decides how the link is divided and the adapter connects in the oldest Thunderbolt mode in the chain. I have not contacted any of them yet.

## Would a Thunderbolt 5 dock fix it?

Possibly. There are three different ways to wire this desk, and they are easy to confuse:

- **Chain everything through the monitors.** All traffic shares one 40 Gb/s cable. That is configuration 1.
- **Give Ethernet its own port on the Mac.** That is configuration 2, and it costs a second cable.
- **Put a Thunderbolt 5 dock between the Mac and everything else.** The cable from the Mac to the dock is then a Thunderbolt 5 cable, 80 Gb/s each way, or up to 120 Gb/s out with Bandwidth Boost. Each monitor gets its own port on the dock, and the network card is inside the dock.

The [CalDigit TS5 Plus](https://www.caldigit.com/thunderbolt-5-dock-ts5-plus/) is the obvious candidate because it has 10Gb Ethernet built in. CalDigit says that M4 Max Macs can drive two displays through it, that a 6K display can be a Thunderbolt 4 monitor, and that DSC is required for 6K. On paper, my 39.5 Gb/s of display reservations would fit inside an 80 Gb/s link with about half of it left for the network.

Be careful with that sentence. "Supports two 6K displays and has a 10Gb Ethernet port" is a statement about what you can plug in. It is not a promise that all three run at full speed at once, and CalDigit's page does not make that promise. I have not tested a Thunderbolt 5 dock with these monitors, and after this week I would want to see a benchmark before I believed it.

## Tests I have not run yet

None of these are done. They are the experiments that would turn my guesses into findings:

- Repeat Disk Speed Test several times in each configuration, to see how much the numbers move by themselves.
- Run iperf3 in both directions, to take SMB and the NAS's disks out of the picture.
- Put the adapter on the chain with only one monitor connected.
- Give each monitor its own Mac port and hang the adapter off one of them. That cable would then carry one display's reservation, not two.
- Drop the monitors to 30 Hz, if they offer it, and see whether the write speed recovers.
- Lower the resolution the Mac actually sends to the monitors.
- Read the same I/O Registry values with the adapter on the chain.

One trap in that list: changing "looks like 3008 × 1692" to another scaled setting in System Settings is not the same as lowering the resolution on the cable. As I showed in [the first post](/2026/12/07/why-i-replaced-two-4k-monitors-with-two-6k-monitors/), the "looks like" setting changes what macOS draws, and the monitor can still be sent its full 6016 × 3384. Only a mode that changes what goes down the cable would tell me anything.

These two commands are where to look:

```bash
# The Thunderbolt tree: what is plugged into what, and each link's speed
system_profiler SPThunderboltDataType

# Each display's real resolution, "looks like" setting and refresh rate
system_profiler SPDisplaysDataType
```

They show how things are connected and how fast each link is. They do not show how a link is being divided. For that you need the `ioreg` values above, with the caveat that nobody outside Apple has told us what they mean.

## What I measured, what the specs say, and what I am guessing

**Measured on my desk**

- 120.8 MB/s write and 582.2 MB/s read with the Ethernet adapter at the end of the monitor chain
- 606.0 MB/s write and 990.8 MB/s read with it on its own port
- macOS reporting every link in the monitor chain at 40 Gb/s
- macOS reporting 395 of 400 units allocated on the monitor end of the first cable, read in configuration 2

**Established by specifications and arithmetic**

- Thunderbolt 4 links are 40 Gb/s, and a Thunderbolt 5 computer does not make a Thunderbolt 4 monitor faster
- One 6K picture at 60 Hz is 36.64 Gb/s uncompressed at 10-bit, more than DisplayPort 1.4 can carry, so it is compressed
- 10Gb Ethernet tops out at 1,250 MB/s

**Plausible and not verified**

- That the I/O Registry values are tenths of a gigabit and mean what I think they mean
- That the reservations were the same in configuration 1
- That the compression is DSC, and at what ratio
- That reads slowed down because their return traffic used the crowded direction
- That a Thunderbolt 5 dock would avoid all of this

## Conclusion

My desk is now wired like this, and it is staying that way:

- Both ASUS 6K monitors chained off one Thunderbolt port
- The 10Gb Ethernet adapter on a second port
- The third port free

That gave me 606.0 MB/s writing to the NAS and 990.8 MB/s reading from it, and it freed a port compared with where I started.

None of this changes why I bought the monitors. The sharper text, the exact 2× picture and the honest pixels in Photoshop are all still there, and the daisy chain between the two monitors works well.

What I learned is that the number printed next to a computer's port describes the computer. The speed you get is decided by every device along the cable and by how they divide it, and a monitor that needs most of a 40 Gb/s link for its picture is not a good place to hang a fast network card.

Justin, the short answer to your question is two cables. Thank you for asking it. I would not have found any of this otherwise.

## My Hardware List

This is the hardware from the tests above. Prices move around a lot, so I have not quoted any. The buttons show today's.

<div class="pk-buy">
  <a class="pk-buy-img" href="https://www.amazon.com/dp/B0DVDZ3J9L?tag=petkelsblo-20" target="_blank" rel="sponsored noopener noreferrer">
    <img src="/postimages2024/2026-12-09-two-6k-monitors-10gbe-thunderbolt/macbook-pro-16-m4-max.svg" alt="Illustration of a 16-inch MacBook Pro with three Thunderbolt 5 ports marked" width="1200" height="800" loading="lazy" />
  </a>
  <div class="pk-buy-body">
    <p class="pk-buy-kicker">The computer</p>
    <p class="pk-buy-name">Apple MacBook Pro 16-inch, M4 Max</p>
    <ul class="pk-buy-specs">
      <li class="chip">M4 Max</li>
      <li class="chip">64 GB</li>
      <li class="chip">3 × Thunderbolt 5</li>
    </ul>
    <p class="pk-buy-desc">Three Thunderbolt 5 ports at up to 120 Gb/s, and Apple says it drives up to three 6K displays at 60 Hz over Thunderbolt. In this post it runs two 6K monitors from one port and the network from another.</p>
    <a class="btn pk-buy-btn" href="https://www.amazon.com/dp/B0DVDZ3J9L?tag=petkelsblo-20" target="_blank" rel="sponsored noopener noreferrer">Check Price on Amazon</a>
    <p class="pk-buy-note">No price shown here because it changes often.</p>
  </div>
</div>

<div class="pk-buy">
  <a class="pk-buy-img" href="https://link.amazon/B0dFwWbOU" target="_blank" rel="sponsored noopener noreferrer">
    <img src="/postimages2024/2026-12-07-6k-vs-4k-monitors/asus-proart-pa32qcv-on-desk.jpg" alt="The ASUS ProArt Display PA32QCV on my desk" width="1200" height="800" loading="lazy" />
  </a>
  <div class="pk-buy-body">
    <p class="pk-buy-kicker">The monitors, and I have two</p>
    <p class="pk-buy-name">ASUS ProArt Display PA32QCV</p>
    <ul class="pk-buy-specs">
      <li class="chip">32-inch 6K</li>
      <li class="chip">Thunderbolt 4</li>
      <li class="chip">Daisy chain</li>
    </ul>
    <p class="pk-buy-desc">A 6016 × 3384 panel with two Thunderbolt 4 ports: one for the computer and one for the next device. Chaining the second monitor off the first works well. Hanging a fast network adapter off the second is what this post warns against.</p>
    <a class="btn pk-buy-btn" href="https://link.amazon/B0dFwWbOU" target="_blank" rel="sponsored noopener noreferrer">Check Price on Amazon</a>
    <p class="pk-buy-note">No price shown here because it changes often.</p>
  </div>
</div>

<div class="pk-buy">
  <a class="pk-buy-img" href="https://www.amazon.com/dp/B07KTLP44W?tag=petkelsblo-20" target="_blank" rel="sponsored noopener noreferrer">
    <img src="/postimages2024/2026-12-09-two-6k-monitors-10gbe-thunderbolt/qnap-qna-t310g1s-adapter.svg" alt="Illustration of the QNAP QNA-T310G1S, a small adapter with a Thunderbolt cable on one side and a 10Gb SFP+ port on the other" width="1200" height="800" loading="lazy" />
  </a>
  <div class="pk-buy-body">
    <p class="pk-buy-kicker">The 10Gb network adapter</p>
    <p class="pk-buy-name">QNAP QNA-T310G1S</p>
    <ul class="pk-buy-specs">
      <li class="chip">10Gb SFP+</li>
      <li class="chip">Thunderbolt 3</li>
      <li class="chip">1 port</li>
    </ul>
    <p class="pk-buy-desc">One 10Gb SFP+ port for a laptop that does not have one. It takes an SFP+ cable, not an ordinary Ethernet cable. This is the adapter I moved from the back of the second monitor to its own port on the Mac.</p>
    <a class="btn pk-buy-btn" href="https://www.amazon.com/dp/B07KTLP44W?tag=petkelsblo-20" target="_blank" rel="sponsored noopener noreferrer">Check Price on Amazon</a>
    <p class="pk-buy-note">No price shown here because it changes often.</p>
  </div>
</div>

<div class="pk-buy">
  <a class="pk-buy-img" href="https://www.amazon.com/dp/B09CYNHL4S?tag=petkelsblo-20" target="_blank" rel="sponsored noopener noreferrer">
    <img src="/postimages2024/2026-12-09-two-6k-monitors-10gbe-thunderbolt/tp-link-tl-sx105-switch.svg" alt="Illustration of the TP-Link TL-SX105, a small desktop switch with five 10Gb Ethernet ports" width="1200" height="800" loading="lazy" />
  </a>
  <div class="pk-buy-body">
    <p class="pk-buy-kicker">The 10Gb Ethernet switch</p>
    <p class="pk-buy-name">TP-Link TL-SX105</p>
    <ul class="pk-buy-specs">
      <li class="chip">5 ports</li>
      <li class="chip">10Gb Ethernet</li>
      <li class="chip">Fanless</li>
    </ul>
    <p class="pk-buy-desc">Five Ethernet ports that each run at 100 Mb/s, 1, 2.5, 5 or 10 Gb/s. It is unmanaged, so there is nothing to set up, and it has no fan. Both Mac Studios plug into it, and it links them to the QNAP switch that carries the laptop and the NAS.</p>
    <a class="btn pk-buy-btn" href="https://www.amazon.com/dp/B09CYNHL4S?tag=petkelsblo-20" target="_blank" rel="sponsored noopener noreferrer">Check Price on Amazon</a>
    <p class="pk-buy-note">No price shown here because it changes often.</p>
  </div>
</div>

The rest:

- **SFP+ switch:** a [QNAP QSW-308-1C](https://link.amazon/B0eUn8ZRe), the switch between the adapter and the NAS. It has two 10Gb SFP+ ports, one 10Gb port that takes either SFP+ or an Ethernet cable, and eight gigabit Ethernet ports
- **NAS:** a [QNAP TS-932X](https://www.amazon.com/s?k=QNAP+TS-932X&tag=petkelsblo-20), with nine drive bays and two 10Gb SFP+ ports, shared over SMB
- **AI machines:** two Mac Studios on the TP-Link switch, an [M1 Max](https://www.amazon.com/dp/B0DTZNHBY8?tag=petkelsblo-20) and an [M5 Max](https://www.amazon.com/dp/B0HGKSQMX6?tag=petkelsblo-20)
- **Not on my desk:** the [CalDigit TS5 Plus](https://www.amazon.com/dp/B0F2GQZXVL?tag=petkelsblo-20), the Thunderbolt 5 dock with 10Gb Ethernet that I would test next

<p class="pk-buy-disclosure">As an Amazon Associate I earn from qualifying purchases. The Amazon links in this post are affiliate links: if you buy through one, I may earn a small commission, and you pay the same price.</p>

## Further Reading

- [Why I Replaced Two 4K Monitors With Two 6K Monitors on My Mac](/2026/12/07/why-i-replaced-two-4k-monitors-with-two-6k-monitors/) - the post this one follows
- [ASUS ProArt Display 6K PA32QCV tech specs](https://www.asus.com/displays-desktops/monitors/proart/proart-display-6k-pa32qcv/techspec/) - ports, panel and the daisy-chain listing
- [MacBook Pro (16-inch, 2024) tech specs](https://support.apple.com/en-us/121554) - Apple's list of Thunderbolt 5 ports and supported displays
- [QNAP QSW-308-1C](https://www.qnap.com/en-us/product/qsw-308-1c) - QNAP's page for the SFP+ switch between the adapter and the NAS
- [TP-Link TL-SX105](https://www.tp-link.com/us/business-networking/soho-switch-unmanaged/tl-sx105/) - TP-Link's page for the 5-port 10Gb Ethernet switch the Mac Studios are on
- [Intel Introduces Thunderbolt 5](https://www.intel.com/content/www/us/en/newsroom/news/intel-introduces-thunderbolt-5-standard.html) - 80 Gb/s, Bandwidth Boost and what it is built on
- [USB4 design details and general requirements](https://learn.microsoft.com/en-us/windows-hardware/design/component-guidelines/usb4-design-details-and-general-requirements) - Microsoft's description of how a link is divided between DisplayPort, PCIe and USB
- [VESA display compression codecs](https://vesa.org/vesa-display-compression-codecs/) - what DSC is and how much it compresses
- [thunderbolt: Fix minimum allocated USB 3.x and PCIe bandwidth](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=f0b94c1c5c7994a74e487f43c91cfc922105a423) - the Linux commit with the two-display bandwidth budget
- [CalDigit TS5 Plus](https://www.caldigit.com/thunderbolt-5-dock-ts5-plus/) - a Thunderbolt 5 dock with 10Gb Ethernet built in
