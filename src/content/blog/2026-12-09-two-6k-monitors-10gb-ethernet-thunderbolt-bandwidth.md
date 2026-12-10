---
title: "Two 6K Monitors and 10Gb Ethernet on a Mac: The Thunderbolt Bottleneck I Did Not Expect"
description: "I chained two 6K monitors and a 10Gb network adapter off one Thunderbolt port on my Mac. Sending fell from 9.2 Gb/s to 0.92. Here is what I measured and why."
pubDatetime: 2026-12-09T10:00:00.000Z
draft: false
tags: [monitors, 6k, macos, thunderbolt, thunderbolt-4, thunderbolt-5, networking, 10gbe, performance, benchmarks, hardware]
ogImage: /images/thunderbolt-6k-10gbe-bottleneck-og.png
---

## TL;DR

A reader asked whether my two [6K monitors](/2026/12/07/why-i-replaced-two-4k-monitors-with-two-6k-monitors/) need one cable to the Mac or two, so I tried one: both monitors and my 10Gb network adapter chained off a single Thunderbolt port. It worked, and the Mac could then send data at only 0.92 Gb/s, against 9.23 Gb/s with the adapter on its own port. The pictures for the two monitors fill the cable, and I know that because [sending the monitors less picture](#proving-it-send-the-monitors-less-picture) gave the network its speed back.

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
- **Switches:** two of them. A [QNAP QSW-308-1C](https://link.amazon/B0eUn8ZRe) sits between the laptop and the NAS: the adapter and the NAS each plug into one of its 10Gb SFP+ ports. A [TP-Link TL-SX105](https://www.amazon.com/dp/B09CYNHL4S?tag=petkelsblo-20), a 5-port unmanaged 10Gb Ethernet [switch](https://en.wikipedia.org/wiki/Network_switch) that I bought recently, hangs off the QNAP switch and connects the two Mac Studios I use for AI processing, an [M1 Max](https://www.amazon.com/dp/B0DTZNHBY8?tag=petkelsblo-20) and an [M5 Max](https://www.amazon.com/dp/B0HGKSQMX6?tag=petkelsblo-20).
- **Storage:** a [QNAP TS-932X](https://www.amazon.com/s?k=QNAP+TS-932X&tag=petkelsblo-20), a 9-bay [NAS](https://en.wikipedia.org/wiki/Network-attached_storage) with two 10Gb SFP+ ports, mounted as an [SMB](https://en.wikipedia.org/wiki/Server_Message_Block) 3.1.1 share.
- **Measuring tools:** [Blackmagic Disk Speed Test](https://apps.apple.com/us/app/blackmagic-disk-speed-test/id425264550) pointed at that share, [iperf3](https://github.com/esnet/iperf) between the MacBook and the M5 Mac Studio, and a short script that writes and reads a 4 GB file on the share.

The MacBook has three Thunderbolt ports. Two monitors and a network adapter can use every one of them, which is exactly why one cable is tempting.

## Two ways to plug in the same three things

### Configuration 1: everything on the monitor chain

One cable from the Mac to the first monitor. A second cable from that monitor to the second monitor. Then, because the second monitor still has a free Thunderbolt port, the network adapter goes there, at the end of the chain.

<figure class="pk-fig">
  <picture>
    <source media="(max-width: 620px)" srcset="/postimages2024/2026-12-09-two-6k-monitors-10gbe-thunderbolt/config-1-ethernet-on-monitor-chain-phone.svg" width="360" height="834" />
    <img src="/postimages2024/2026-12-09-two-6k-monitors-10gbe-thunderbolt/config-1-ethernet-on-monitor-chain.svg" alt="Configuration 1: MacBook Pro to ASUS 6K monitor 1 to ASUS 6K monitor 2 to the 10Gb network adapter, then over 10 Gb/s SFP+ through the QNAP switch to the QNAP NAS, with a TP-Link Ethernet switch and two Mac Studios on a side branch, all through one Thunderbolt port on the Mac. Measured over the network: send 0.92 Gb/s, receive 5.50 Gb/s." width="784" height="676" loading="lazy" />
  </picture>
</figure>

It is a lovely idea. One cable into the laptop gives you two 6K screens, the wired network and power. Both screens lit up and the network came up. Everything worked.

### Configuration 2: the adapter on its own port

The monitors stay chained exactly as before. The only change is that the adapter's cable moves from the back of the second monitor to a second port on the Mac.

<figure class="pk-fig">
  <picture>
    <source media="(max-width: 620px)" srcset="/postimages2024/2026-12-09-two-6k-monitors-10gbe-thunderbolt/config-2-ethernet-on-own-port-phone.svg" width="360" height="834" />
    <img src="/postimages2024/2026-12-09-two-6k-monitors-10gbe-thunderbolt/config-2-ethernet-on-own-port.svg" alt="Configuration 2: port 1 of the MacBook Pro goes to monitor 1 and on to monitor 2. Port 2 goes directly to the 10Gb network adapter, then over 10 Gb/s SFP+ through the QNAP switch to the QNAP NAS, with a TP-Link Ethernet switch and two Mac Studios on a side branch. Port 3 is free. Measured over the network: send 9.23 Gb/s, receive 9.41 Gb/s." width="784" height="676" loading="lazy" />
  </picture>
</figure>

Same Mac, same monitors, same adapter, same switches, same NAS. One cable moved.

## What I saw first

I noticed the problem in Blackmagic Disk Speed Test, pointed at the NAS.

<div class="pk-pair">
  <figure class="pk-fig">
    <img src="/postimages2024/2026-12-09-two-6k-monitors-10gbe-thunderbolt/blackmagic-ethernet-on-monitor-chain.png" alt="Blackmagic Disk Speed Test showing 120.8 MB/s write and 582.2 MB/s read" width="1100" height="1155" loading="lazy" />
    <figcaption>Configuration 1: the adapter at the end of the monitor chain.</figcaption>
  </figure>
  <figure class="pk-fig">
    <img src="/postimages2024/2026-12-09-two-6k-monitors-10gbe-thunderbolt/blackmagic-ethernet-on-own-port.png" alt="Blackmagic Disk Speed Test showing 606.0 MB/s write and 990.8 MB/s read" width="1100" height="1119" loading="lazy" />
    <figcaption>Configuration 2: the adapter on its own Thunderbolt port.</figcaption>
  </figure>
</div>

Writes to the NAS went from 120.8 MB/s to 606.0 MB/s when I moved the cable. Reads went from 582.2 to 990.8.

Those are two screenshots, one reading each. A factor of five is hard to blame on chance, but two screenshots cannot tell you where the time went. A file going to my NAS passes through Thunderbolt, the adapter, a switch, TCP/IP, SMB, the NAS's filesystem and its disks. Any of them could have been slow that day. So I put the adapter back on the chain and measured it properly.

## The same tests in both configurations

I ran one set of tests with the adapter on the chain, moved the one cable, and ran the same set again a few minutes later:

- **Network only.** iperf3 sends data from one computer's memory to another's and counts it. No disks and no file sharing are involved. I ran it between the MacBook and the M5 Mac Studio, three times in each direction.
- **Files on the NAS.** A script wrote a 4 GB file of random data to the share and read it back, four times, with the Mac's file cache turned off.

<figure class="pk-fig">
  <picture>
    <source media="(max-width: 620px)" srcset="/postimages2024/2026-12-09-two-6k-monitors-10gbe-thunderbolt/speed-by-configuration-phone.svg" width="360" height="846" />
    <img src="/postimages2024/2026-12-09-two-6k-monitors-10gbe-thunderbolt/speed-by-configuration.svg" alt="Two bar charts. Network only: with the adapter on the monitor chain the Mac sends at 0.92 Gb/s and receives at 5.50 Gb/s; on its own port it sends at 9.23 and receives at 9.41. Files on the NAS: on the chain, write 105 MB/s and read 558 MB/s; on its own port, write 527 and read 929." width="800" height="642" loading="lazy" />
  </picture>
</figure>

| Test | Adapter on the monitor chain | Adapter on its own port |
|---|---:|---:|
| Network send, 3 runs (Mb/s) | 915, 920, 921 | 9,250, 9,164, 9,280 |
| Network receive, 3 runs (Mb/s) | 5,495, 5,506, 5,505 | 9,410, 9,410, 9,411 |
| NAS write, 4 runs (MB/s) | 104.8 to 105.8 | 509.5 to 545.5 |
| NAS read, 4 runs (MB/s) | 521.1 to 580.6 | 919.1 to 936.2 |

Four things stand out:

- **The slowdown is in the network path, not the NAS.** iperf3 shows it with no disk and no SMB in the picture.
- **Sending is hurt far more than receiving.** On the chain the Mac sends at a tenth of the speed and receives at a bit more than half.
- **The numbers repeat.** Three sending runs on the chain landed within 6 Mb/s of each other. This is a ceiling, not noise.
- **On its own port, the link is as fast as it can be.** A 10 Gb/s link carries a little under 10 Gb/s of real data once Ethernet and TCP take their share. My two Mac Studios, talking to each other through the TP-Link switch, managed 9,185 and 9,408 Mb/s. The MacBook matched them.

Network sending is 10 times faster on its own port, and writing files to the NAS is only 5 times faster. The reason is that the bottleneck changes. On the chain, the cable is the limit: 0.92 Gb/s is 115 MB/s, and files went over at 105. On its own port the network can carry about 1,150 MB/s, the NAS took 527, and so the NAS's disks are the limit.

The Blackmagic numbers from the first day agree with all of this. They were single readings, and the repeated runs landed close to them. The ceiling on the chain is not exactly the same every time the monitors reconnect: most of my sending runs showed 0.92 Gb/s, and one showed 1.02.

## It behaves like a narrow pipe, not a faulty one

A slow network can be slow because data is getting lost and sent again, or because something is only letting a fixed amount through. I ran four more tests on the chain to see which this was.

| Test | Adapter on the monitor chain | Adapter on its own port |
|---|---:|---:|
| Sending on 4 connections at once, total | 907 Mb/s | 9,280 Mb/s |
| Asking for 3,000 Mb/s of [UDP](https://en.wikipedia.org/wiki/User_Datagram_Protocol) | 1,062 Mb/s left the Mac | 3,000 Mb/s |
| [Ping](https://en.wikipedia.org/wiki/Ping_(networking_utility)) time while sending | 14.0 ms | 0.85 ms |
| Sending and receiving at once | 906 out, 197 in | 8,177 out, 9,400 in |

- **More connections do not help.** Four connections shared the same 0.9 Gb/s that one connection had. Eight did the same.
- **The Mac itself is held back.** UDP has no brakes: a program that asks for 3,000 Mb/s gets it sent whether or not anything arrives. On the chain, only 1,062 Mb/s made it out of the Mac at all. The data was not sent and lost. It was never allowed out.
- **A queue builds up.** Ping time is normally under a millisecond on this network. While the Mac was sending on the chain it was 14 ms, which is what waiting in line looks like.
- **Sending starves receiving.** This one matters later. With traffic going both ways, receiving dropped from 5,500 Mb/s to 197.

So nothing is broken or dropping data. Something lets about one gigabit per second out of the Mac toward the network, and no more.

## Thunderbolt 4 and Thunderbolt 5 in plain terms

[Thunderbolt](https://en.wikipedia.org/wiki/Thunderbolt_(interface)) is a cable that carries other things inside it. Each of those things travels in what the spec calls a tunnel:

- **[DisplayPort](https://en.wikipedia.org/wiki/DisplayPort) tunnels** carry the picture for each monitor.
- **[PCI Express](https://en.wikipedia.org/wiki/PCI_Express) tunnels** carry data for devices that behave like expansion cards. My network adapter is one: a PCIe network card on the far end of a cable.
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
              QNA-T310G1S:
                Mode: Thunderbolt 3

Thunderbolt/USB4 Bus 1:
    Port:
        Status: No device connected
        Speed: Up to 120 Gb/s
```

That is trimmed, and it is configuration 1: 40 Gb/s to the first monitor, 40 Gb/s from the first monitor to the second, the network adapter behind both, and an empty port next to them offering up to 120.

The same goes for the 64 GB of memory in the Mac. It is nice to have and it has nothing to do with this. Memory decides how much the computer can hold. The cable decides how much can leave per second.

A daisy chain makes the sharing worse in a specific way. Everything for every device on the chain has to pass through the first cable. The picture for monitor 2 goes through the cable to monitor 1. In configuration 1, so did every byte headed for the network.

## How much data is two 6K monitors?

Here is the arithmetic for one monitor:

- 6016 × 3384 = 20,358,144 pixels per frame
- 60 frames per second
- 30 bits per pixel for 10-bit RGB, or 24 bits for 8-bit

6016 × 3384 × 60 × 30 = **36.64 Gb/s** per monitor at 10-bit, or 29.32 Gb/s at 8-bit. Two monitors at 10-bit come to 73.29 Gb/s. Those figures count only the pixels you see. Real video signals also carry blanking intervals and encoding overhead, so the true numbers are higher.

A 40 Gb/s cable cannot carry 73 Gb/s. It cannot even hand one monitor its 36.64, because Thunderbolt 4 carries DisplayPort 1.4, and the fastest DisplayPort 1.4 mode (called HBR3, on four lanes) has [25.92 Gb/s of room for video](https://en.wikipedia.org/wiki/DisplayPort). So the picture has to be compressed.

The standard way is [Display Stream Compression](https://en.wikipedia.org/wiki/Display_Stream_Compression), or DSC. It squeezes each pixel into fewer bits, quickly enough that it adds almost no delay. [VESA](https://vesa.org/vesa-display-compression-codecs/), which publishes it, calls the result "visually lossless": not identical bit for bit, but meant to be indistinguishable to the eye. VESA's own table lists 3:1 for 8-bit color and 3.75:1 for 10-bit color when compressing to 8 bits per pixel. ASUS lists the monitor's own DisplayPort input as "DisplayPort 1.4 DSC".

It is tempting to do the sums with that 3:1:

| Device | Uncompressed 10-bit RGB | If compressed 3:1 |
|---|---:|---:|
| First 6K monitor | 36.64 Gb/s | 12.21 Gb/s |
| Second 6K monitor | 36.64 Gb/s | 12.21 Gb/s |
| Both monitors | 73.29 Gb/s | 24.43 Gb/s |
| 10Gb network | 10 Gb/s | 10 Gb/s |
| Everything leaving the Mac | 83.29 Gb/s | 34.43 Gb/s |

34.43 is less than 40. By this table everything fits with room to spare, and the network should not have slowed down at all.

It slowed down by a factor of ten, so 3:1 is not the ratio in use on my desk. Nothing obliges the Mac to compress that hard. If about 1 Gb/s was left for the network, the pictures were taking close to 39 of the 40, and 73.29 squeezed into 39 is a compression of roughly 1.9:1. The next section shows where the Mac says the same thing.

## What my Mac says about that cable

macOS keeps a record of every Thunderbolt port in the I/O Registry, and two of the fields are about bandwidth:

```bash
ioreg -lw0 | grep -E '"(Link Bandwidth|Required Bandwidth Allocated)"'
```

The command prints a long list with no labels. I matched lines to ports by walking the full `ioreg -lw0` tree. These are the ports on the two cables of my monitor chain, read in both configurations. Every one of them reports a "Link Bandwidth" of 400, and this is the "Required Bandwidth Allocated" of each:

| Port | Adapter on the chain | Adapter on its own port |
|---|---:|---:|
| MacBook port, facing monitor 1 | 6 | 5 |
| Monitor 1 port, facing the MacBook | 396 | 395 |
| Monitor 1 port, facing monitor 2 | 4 | 3 |
| Monitor 2 port, facing monitor 1 | 174 | 173 |

Inside the Mac, the two DisplayPort outputs that feed the chain report 221 and 171 in both configurations.

Apple does not document these fields, so here is my reading and my reasons for it. The units look like tenths of a gigabit: a link that System Information calls 40 Gb/s shows 400, and the Mac's own 120 Gb/s-capable controller shows 1200. The 171 for the second monitor is close to 17.28 Gb/s, which is the video capacity of a four-lane DisplayPort link at the next speed down from HBR3 (called HBR2). The big numbers sit on the monitor end of each cable, which is what you would expect if each port counts what arrives at it, since pictures only travel one way. And 221 plus 171 is 392, which with a few units for PCIe and USB makes the 396.

Read that way, the cable from my Mac to the first monitor looks like this:

<figure class="pk-fig">
  <picture>
    <source media="(max-width: 620px)" srcset="/postimages2024/2026-12-09-two-6k-monitors-10gbe-thunderbolt/monitor-link-bandwidth-set-aside-phone.svg" width="360" height="540" />
    <img src="/postimages2024/2026-12-09-two-6k-monitors-10gbe-thunderbolt/monitor-link-bandwidth-set-aside.svg" alt="Two bars, each the full 40 Gb/s link. Toward the monitors, 39.5 Gb/s is allocated to the two displays and 0.5 Gb/s is not. Back toward the Mac, 0.5 Gb/s is allocated and 39.5 Gb/s is not." width="800" height="393" loading="lazy" />
  </picture>
</figure>

Of the 40 Gb/s heading toward the monitors, about 22 is allocated to the first monitor's picture and about 17 to the second. Half a gigabit per second is left over. In the other direction almost nothing is allocated.

That matches the measurement about as well as unlabeled numbers can: the Mac says nearly all of the outbound direction belongs to the pictures, and iperf3 found about one gigabit per second left in that direction.

Two more observations about these fields, because they matter in the next section:

- **They are the same in both configurations**, give or take one unit. Moving the network adapter does not change what the pictures are given. It only changes whether the network has to live in what is left.
- **They do not move under load.** I read them while iperf3 was sending and while it was receiving, and every value was unchanged. They are allocations, not a meter of what is passing through.

There is a public example of the same squeeze, and it comes from Intel's own engineers. The Linux Thunderbolt driver had to be adjusted so that two displays could both get an HBR2 link on a 40 Gb/s cable, and the [commit message](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=f0b94c1c5c7994a74e487f43c91cfc922105a423) lays out the budget: 17,280 Mb/s for each display tunnel, and 1,350 Mb/s reserved for USB and PCIe together, for a total of 35,910 out of a usable 36,000. That is Linux, not macOS, and I am not claiming the two behave the same. It does show that "two big displays leave about a gigabit for everything else" is a known outcome of the design and not something peculiar to my desk.

## Proving it: send the monitors less picture

Everything so far says the pictures and the network are competing for one direction of one cable. That is still only a story that fits. To test it, change the pictures and see whether the network changes.

macOS lists a 30 Hz mode for these monitors at the same 6016 × 3384. Half the frames should mean about half the picture data. With the adapter on the chain, I switched each monitor to 30 Hz in turn, then both, and ran iperf3 each time.

<figure class="pk-fig">
  <picture>
    <source media="(max-width: 620px)" srcset="/postimages2024/2026-12-09-two-6k-monitors-10gbe-thunderbolt/speed-by-refresh-rate-phone.svg" width="360" height="744" />
    <img src="/postimages2024/2026-12-09-two-6k-monitors-10gbe-thunderbolt/speed-by-refresh-rate.svg" alt="Bar chart with the adapter on the monitor chain. Both monitors at 60 Hz: send 0.92 Gb/s, receive 5.50. One monitor at 30 Hz: send 1.81, receive 9.41. The other monitor at 30 Hz: send 3.95, receive 9.38. Both at 30 Hz: send 4.83, receive 9.41." width="800" height="560" loading="lazy" />
  </picture>
</figure>

| Monitors | Send (Mb/s) | Receive (Mb/s) |
|---|---:|---:|
| Both at 60 Hz | 917 | 5,498 |
| One at 30 Hz | 1,807 | 9,409 |
| The other at 30 Hz | 3,954 | 9,381 |
| Both at 30 Hz | 4,834 | 9,410 |

These are single 6-second readings, so trust the pattern more than the last digit. The pattern is clear:

- **Less picture, more network.** No cable moved. The only thing that changed was what the monitors were being sent, and sending speed rose by up to five times.
- **The gains add up.** One monitor at 30 Hz gave back 0.89 Gb/s. The other gave back 3.04. Together, 0.92 + 0.89 + 3.04 is 4.85, and I measured 4.83.
- **Receiving recovered completely** with either monitor at 30 Hz.

That is the cause, tested directly: the two 60 Hz pictures were using almost all of the outbound half of the cable.

One more thing came out of this test. I read the allocation numbers from the last section again in every state, and **they never changed**. They said 396, 174, 221 and 171 with both monitors at 30 Hz, exactly as at 60 Hz, while the network was running five times faster.

So the allocations are not what the pictures use. My reading is that each one is a ceiling, sized from the DisplayPort link the monitor agreed to when it was plugged in, and that the network gets whatever the pictures leave unused under that ceiling. At 60 Hz these pictures use nearly all of it. At 30 Hz they use less, and the network picks up the difference.

I also have to say plainly that 30 Hz is not a fix. Nobody wants a 30 Hz desktop. It is a test.

## Why receiving slowed down too

Pictures travel one way: from the Mac to the monitors. Sending to the network travels the same way, so it competes with the pictures. Receiving travels the other way, in the direction where almost nothing is allocated. So why was receiving cut from 9.41 Gb/s to 5.50?

Because nothing on a network only receives. Data coming toward the Mac needs a steady stream of small messages going back out, and all of them have to squeeze through the crowded direction:

- **TCP acknowledgments.** The Mac has to keep telling the sender what it has received. If those are delayed, the sender slows down.
- **PCIe flow control.** A PCIe link has its own bookkeeping in both directions. The far end can only send as fast as the near end confirms it has room.
- **SMB requests.** Every chunk of a file read starts with a request from the Mac.

Two of the tests above support this:

- **Sending and receiving at once.** When I filled the outbound direction with data, receiving fell from 5,500 Mb/s to 197. The return messages were stuck in line behind the outgoing data.
- **The 30 Hz test.** With one monitor at 30 Hz the outbound room only grew from 0.92 to 1.81 Gb/s, and that was enough for receiving to go back to full speed.

I have not measured which of the three kinds of return message is the one that runs out of room. The tests show that receiving is limited by the outbound direction. They do not show which message is waiting.

## Is this expected, or something to report?

I do not think anything here is broken. The monitors showed a perfect picture the whole time and the network kept working. Nothing I have found suggests a defect in the ASUS monitors, the Mac or the adapter. What I found is that the ASUS daisy chain, with two of these monitors at full resolution and 60 Hz, leaves about one gigabit per second for anything else plugged into it.

ASUS does not say that anywhere I could find. Its spec page lists the ports and the daisy-chain feature, and no figure for how fast a device plugged into the monitor will run. These are the questions I would like ASUS to answer:

- With two PA32QCV monitors chained at 6016 × 3384 and 60 Hz, how much bandwidth is left for a device on the second monitor's Thunderbolt port?
- Is about 1 Gb/s outbound what ASUS would expect?
- Does the monitor or the computer decide how hard the picture is compressed, and could it be compressed harder to leave more room?
- Are there known differences with Thunderbolt 5 Macs?
- Could a firmware update change any of this?

Apple may have something to say too, since the Mac decides how the link is divided. I have not contacted either of them yet.

## Would a Thunderbolt 5 dock fix it?

Possibly. There are three different ways to wire this desk, and they are easy to confuse:

- **Chain everything through the monitors.** All traffic shares one 40 Gb/s cable. That is configuration 1.
- **Give the network adapter its own port on the Mac.** That is configuration 2, and it costs a second cable.
- **Put a Thunderbolt 5 dock between the Mac and everything else.** The cable from the Mac to the dock is then a Thunderbolt 5 cable, 80 Gb/s each way, or up to 120 Gb/s out with Bandwidth Boost. Each monitor gets its own port on the dock, and the network card is inside the dock.

The [CalDigit TS5 Plus](https://www.caldigit.com/thunderbolt-5-dock-ts5-plus/) is the obvious candidate because it has 10Gb Ethernet built in. CalDigit says that M4 Max Macs can drive two displays through it, that a 6K display can be a Thunderbolt 4 monitor, and that DSC is required for 6K. On paper, 39 Gb/s of pictures would fit inside an 80 Gb/s link with about half of it left for the network.

Be careful with that sentence. "Supports two 6K displays and has a 10Gb Ethernet port" is a statement about what you can plug in. It is not a promise that all three run at full speed at once, and CalDigit's page does not make that promise. I have not tested a Thunderbolt 5 dock with these monitors, and after this week I would want to see a benchmark before I believed it.

## How I ran the tests

iperf3 needs a second computer on the same network. I ran the server on the M5 Mac Studio and the client on the MacBook, using the Studio's address on the 10Gb network so that nothing went over Wi-Fi:

```bash
# On the Mac Studio
iperf3 -s

# On the MacBook: send for 10 seconds, then receive for 10 seconds
iperf3 -c studio-10gb-address -t 10
iperf3 -c studio-10gb-address -t 10 -R

# Four connections, both directions at once, and UDP at 3,000 Mb/s
iperf3 -c studio-10gb-address -t 10 -P 4
iperf3 -c studio-10gb-address -t 10 --bidir
iperf3 -c studio-10gb-address -t 10 -u -b 3000M
```

The file test was a short Python script. It writes 4 GB of random data to the share in 4 MB pieces with the Mac's file cache switched off, waits until the NAS has all of it, reads it back the same way, and repeats that four times. Random data matters, because a file of zeros can be compressed along the way and flatter the result.

These two commands show how things are plugged in:

```bash
# The Thunderbolt tree: what is plugged into what, and each link's speed
system_profiler SPThunderboltDataType

# Each display's real resolution, "looks like" setting and refresh rate
system_profiler SPDisplaysDataType
```

One trap if you try the refresh-rate test yourself: changing "looks like 3008 × 1692" to another scaled setting in System Settings is not the same as sending the monitor less. As I showed in [the first post](/2026/12/07/why-i-replaced-two-4k-monitors-with-two-6k-monitors/), the "looks like" setting changes what macOS draws, and the monitor can still be sent its full 6016 × 3384. The refresh rate is the setting that changes what goes down the cable.

## What I measured, what the specs say, and what I am guessing

**Measured on my desk**

- With the adapter on the monitor chain: sending at 0.92 Gb/s and receiving at 5.50 Gb/s, with NAS writes at 105 MB/s and reads at 558 MB/s
- With the adapter on its own port: sending at 9.23 Gb/s and receiving at 9.41 Gb/s, with NAS writes at 527 MB/s and reads at 929 MB/s
- The limit on the chain is the same for one connection or eight, holds data back inside the Mac, and adds 13 ms of waiting
- Sending at 1.81, 3.95 and 4.83 Gb/s on the chain with one, the other and both monitors at 30 Hz
- macOS reporting every link in the monitor chain at 40 Gb/s
- macOS reporting 396 of 400 units allocated on the monitor end of the first cable, and that number staying put under load and at 30 Hz

**Established by specifications and arithmetic**

- Thunderbolt 4 links are 40 Gb/s, and a Thunderbolt 5 computer does not make a Thunderbolt 4 monitor faster
- One 6K picture at 60 Hz is 36.64 Gb/s uncompressed at 10-bit, more than DisplayPort 1.4 can carry, so it is compressed
- A 10 Gb/s link tops out at 1,250 MB/s before overhead

**Plausible and not verified**

- That the I/O Registry values are tenths of a gigabit, and are ceilings for each picture
- That the compression is DSC, at roughly 1.9:1 across the two monitors. I get that from the arithmetic. Nothing in macOS names it
- That the Mac compresses each picture only as much as it must to fit its link, which would explain why two pictures fill the cable when 3:1 would leave it a third empty
- Why the two monitors gave back such different amounts at 30 Hz. One guess: a 10-bit 6K picture at 30 Hz is 18.32 Gb/s uncompressed, small enough to send without compression on the faster of the two links, and 22.1 minus the 3.04 I got back is 19.1. I could not tell which monitor was which in that test, so I cannot check it
- Which return message limits receiving
- That a Thunderbolt 5 dock would avoid all of this

## What I did not test

- **One monitor on the chain with the adapter behind it.** One picture should leave about half the cable free, so I expect it to be fine. That is a reasonable assumption and not a measurement.
- **Each monitor on its own Mac port, with the adapter behind one of them.** Same reasoning, also not measured.
- **A Thunderbolt 5 dock.**
- **Lower resolutions.** Only the refresh rate was changed.
- **A different network adapter**, or the same setup on Windows or Linux.

## Conclusion

My desk is now wired like this, and it is staying that way:

- Both ASUS 6K monitors chained off one Thunderbolt port
- The 10Gb network adapter on a second port
- The third port free

That gives me a network link running at everything 10Gb can do in both directions, with the NAS writing at about 527 MB/s and reading at about 929 MB/s, and it freed a port compared with where I started.

None of this changes why I bought the monitors. The sharper text, the exact 2× picture and the honest pixels in Photoshop are all still there, and the daisy chain between the two monitors works well.

What I learned is that the number printed next to a computer's port describes the computer. The speed you get is decided by every device along the cable and by how they share it, and two 6K pictures at 60 Hz take almost all of a 40 Gb/s cable. A monitor like that is not a good place to hang a fast network card.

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
- [iperf3](https://github.com/esnet/iperf) - the network speed test used here, which measures the network and nothing else
- [Intel Introduces Thunderbolt 5](https://www.intel.com/content/www/us/en/newsroom/news/intel-introduces-thunderbolt-5-standard.html) - 80 Gb/s, Bandwidth Boost and what it is built on
- [USB4 design details and general requirements](https://learn.microsoft.com/en-us/windows-hardware/design/component-guidelines/usb4-design-details-and-general-requirements) - Microsoft's description of how a link is divided between DisplayPort, PCIe and USB
- [VESA display compression codecs](https://vesa.org/vesa-display-compression-codecs/) - what DSC is and how much it compresses
- [thunderbolt: Fix minimum allocated USB 3.x and PCIe bandwidth](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=f0b94c1c5c7994a74e487f43c91cfc922105a423) - the Linux commit with the two-display bandwidth budget
- [CalDigit TS5 Plus](https://www.caldigit.com/thunderbolt-5-dock-ts5-plus/) - a Thunderbolt 5 dock with 10Gb Ethernet built in
