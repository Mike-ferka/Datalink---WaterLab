# VIVOTEK IP Camera over OpenMANET / batman-adv Mesh — Build & Recreation Guide

Streaming live H.264 video and JPEG snapshots from a PoE IP camera across a
two-node Raspberry Pi mesh network, with **no internet connection required** at
any point during operation.

**Status:** Working. Survives cold boot of all three devices with the WAN uplink
physically removed.

---

## Table of Contents

1. [What This System Does](#1-what-this-system-does)
2. [Architecture](#2-architecture)
3. [Bill of Materials](#3-bill-of-materials)
4. [Address Plan](#4-address-plan)
5. [Part 1 — Camera: Factory Reset and First Login](#5-part-1--camera-factory-reset-and-first-login)
6. [Part 2 — Camera: Stream and Network Configuration](#6-part-2--camera-stream-and-network-configuration)
7. [Part 3 — Gate Pi Configuration](#7-part-3--gate-pi-configuration)
8. [Part 4 — STA Pi Configuration](#8-part-4--sta-pi-configuration)
9. [Part 5 — The MTU Fix (Critical)](#9-part-5--the-mtu-fix-critical)
10. [Part 6 — socat Proxy Services](#10-part-6--socat-proxy-services)
11. [Part 7 — Client Usage: Streaming](#11-part-7--client-usage-streaming)
12. [Part 8 — Client Usage: Recording Video](#12-part-8--client-usage-recording-video)
13. [Part 9 — Client Usage: Snapshots](#13-part-9--client-usage-snapshots)
14. [Part 10 — Acceptance Test (Cold Boot, No Internet)](#14-part-10--acceptance-test-cold-boot-no-internet)
15. [Troubleshooting Decision Tree](#15-troubleshooting-decision-tree)
16. [Things That Do Not Work, and Why](#16-things-that-do-not-work-and-why)
17. [Post-Mortem: What This Build Should Have Taken](#17-post-mortem-what-this-build-should-have-taken)
18. [Known Limitations and Open Items](#18-known-limitations-and-open-items)

---

## 1. What This System Does

A PoE IP camera is wired to a Raspberry Pi ("Gate"). A second Raspberry Pi
("STA") sits somewhere remote, linked to the Gate only by radio through a
batman-adv mesh. A laptop associates to the STA's Wi-Fi access point and views
the camera's live stream, records it to disk, and pulls JPEG snapshots — all
without any router, DHCP server, or internet connection anywhere in the system.

The camera is on its own wired subnet that the mesh clients cannot route to. A
`socat` TCP proxy on the Gate bridges the two.

---

## 2. Architecture

```
  ┌──────────────────┐
  │ VIVOTEK IT9388-HT│  192.168.69.143  (static)
  │  Network Camera  │  RTSP :554   HTTP :80
  └────────┬─────────┘
           │ Cat5e (PoE power + data)
  ┌────────┴─────────┐
  │  5-port PoE+     │  ← WAN uplink here is OPTIONAL.
  │     Switch       │    Remove it entirely in the field.
  └────────┬─────────┘
           │ Cat5e
  ┌────────┴──────────────────────────────┐
  │  GATE  (Raspberry Pi 4)               │
  │  hostname: HalowGate                  │
  │  OpenMANET 24.10 / 1.6.4              │
  │                                       │
  │  eth0       192.168.69.131/24 static  │  ← camera subnet
  │  br-ahwlan  10.41.0.1/16  MTU 1400    │  ← mesh + local AP
  │  bat0       batman-adv (BATMAN_V)     │
  │  wlan0      mesh backhaul radio       │
  │  phy1-ap0   local AP for clients      │
  │                                       │
  │  socat :8554 ──► 192.168.69.143:554   │  (RTSP proxy)
  │  socat :8080 ──► 192.168.69.143:80    │  (HTTP proxy)
  └────────────────┬──────────────────────┘
                   │
                   │  ~~~ batman-adv mesh over radio ~~~
                   │  (measured 14.9 Mbit/s @ -26 dBm, point blank)
                   │
  ┌────────────────┴──────────────────────┐
  │  STA  (Raspberry Pi 4)                │
  │  hostname: HalowClient1               │
  │  OpenMANET 24.10 / 1.6.4              │
  │                                       │
  │  br-ahwlan  10.41.1.1/16  MTU 1400    │
  │  bat0       batman-adv (BATMAN_V)     │
  └────────────────┬──────────────────────┘
                   │  Wi-Fi (local AP)
  ┌────────────────┴──────────────────────┐
  │  Client Laptop   10.41.0.x            │
  │  VLC / ffmpeg / curl                  │
  └───────────────────────────────────────┘
```

### The key idea

The client **never talks to the camera directly**. It talks to the Gate's mesh
address (`10.41.0.1`) on port 8554 or 8080. The Gate's `socat` relays that to the
camera on the wired side. The camera subnet (`192.168.69.0/24`) is invisible to
mesh clients and does not need to be routable from them.

### Why socat instead of firewall NAT

OpenMANET 24.10 is built on OpenWrt 24.10, which **dropped `iptables` entirely**
in favour of `nftables` / `fw4`. Multiple attempts at `uci firewall redirect`
rules (DNAT + masquerade) were silently dropped by fw4 because of OpenMANET's
custom zone structure — the mesh traffic arrives on `br-ahwlan`, which does not
map cleanly to a standard `lan`/`wan` zone. `socat` operates in userspace above
the firewall's zone filtering and sidesteps the problem entirely. It is also
easier to reason about and easier to hand to someone else.

**Do not spend time trying to make the fw4 redirect work.** It was attempted at
length. socat is the right answer here.

---

## 3. Bill of Materials

| Item | Detail |
|---|---|
| Camera | VIVOTEK IT9388-HT turret dome, 5MP, PoE 37–57V, 8.8W |
| | MAC on unit built for this project: `00:02:D1:A1:AF:2A` |
| PoE switch | Any 5-port PoE+ switch (must be **PoE**, not passive) |
| Gate node | Raspberry Pi 4 + mesh radio, OpenMANET 24.10 / 1.6.4 |
| STA node | Raspberry Pi 4 + mesh radio, OpenMANET 24.10 / 1.6.4 |
| Cabling | Cat5e/Cat6 compliant with 3P/ETL. **Avoid CCA** (copper-clad aluminium) cable — VIVOTEK explicitly warns against it for PoE runs. |
| Client | Windows laptop with VLC + ffmpeg + curl |
| Tools | T10 Torx driver (camera housing), paperclip (reset button) |

---

## 4. Address Plan

| Device | Interface | Address | Assignment |
|---|---|---|---|
| Camera | LAN | `192.168.69.143/24` | **Static**, set in camera UI |
| Camera | gateway | `192.168.69.131` | (the Gate) |
| Camera | DNS | *(blank)* | deliberately empty — see §6 |
| Gate | eth0 | `192.168.69.131/24` | **Static**, `uci` |
| Gate | eth0 gateway | `192.168.69.1` | Lab router. Absent in field — harmless. |
| Gate | br-ahwlan | `10.41.0.1/16` | Static (OpenMANET default) |
| STA | br-ahwlan | `10.41.1.1/16` | Static (OpenMANET default) |
| Client | Wi-Fi | `10.41.0.x` | DHCP from the node's AP |

### Service endpoints

| Purpose | URL |
|---|---|
| RTSP live stream | `rtsp://viewer:Halow000@10.41.0.1:8554/live.sdp` |
| JPEG snapshot | `http://10.41.0.1:8080/cgi-bin/viewer/video.jpg` (digest auth) |
| Camera web UI (via proxy) | `http://10.41.0.1:8080/` |
| Camera web UI (direct, on camera subnet) | `http://192.168.69.143/` |

> **Always target the Gate's address `10.41.0.1`, even when your laptop is
> associated to the STA.** The STA does not run a proxy and is not listening on
> 8554 or 8080. A port test against `10.41.1.1:8554` returning `False` is
> **correct and expected** — it is not a fault.

---

## 5. Part 1 — Camera: Factory Reset and First Login

### 5.1 There is no default password

Modern VIVOTEK cameras ship with **no default credentials**. On first power-up
they present a setup page that forces you to create an admin password. Lists of
"VIVOTEK default passwords" (`root` with blank password, `admin/123456`,
`admin/admin`) circulate widely online and apply only to legacy models. They do
not apply to the IT9388-HT.

If the camera was previously configured (as this one was), you must factory
reset it. There is no way to recover the password.

### 5.2 Locating the reset button

The IT9388-HT has **no externally accessible reset button**. It is on the inner
PCB, next to the SD card slot, and requires opening the housing.

1. Separate the turret dome from the base. Use the T10 Torx wrench supplied in
   the box.
2. Locate the small recessed pinhole button on the PCB, beside the SD card slot.

### 5.3 Performing the reset

With the camera **powered via PoE**:

1. Press and hold the reset button for **10 seconds** using a paperclip.
2. LEDs blink rapidly → camera reboots (LEDs stop) → reset process begins
   (LEDs blink again). Wait for it to settle.

If that does not work, use the power-cycle variant:

1. Unplug the PoE cable.
2. Hold the reset button down.
3. Plug PoE back in **while still holding**.
4. Continue holding 15 seconds, then release.

### 5.4 First discovery and login

The camera has **no default IP address**. After reset it requests one via DHCP.

1. Install VIVOTEK **Shepherd** on a laptop on the same wired subnet.
2. Shepherd auto-discovers the camera via Bonjour/UPnP.
3. Click the discovered camera → the first-time setup page opens.
4. **Create the admin password** when prompted.
5. Create a `viewer` account for streaming (this build uses `viewer` /
   `Halow000`).

**If Shepherd finds nothing**, check in this order:

- **PoE power.** The camera needs 37–57V PoE. A regular switch port will not
  power it. This is the single most common failure.
- **APIPA.** With no DHCP server present, the camera self-assigns
  `169.254.x.x`. Set your laptop's Ethernet adapter to a manual
  `169.254.1.10 / 255.255.0.0` to reach it.

---

## 6. Part 2 — Camera: Stream and Network Configuration

### 6.1 Video settings — `Configuration → Media → Video → Stream 1`

| Setting | Value | Reason |
|---|---|---|
| Codec | **H.264** | H.265 decode is less reliable across clients; no benefit here |
| Resolution | `640x480` | Sized for mesh bandwidth |
| Maximum frame rate | `10 fps` | |
| Intra frame period | `1S` | A keyframe every second. Longer periods delay stream lock-on and produce "unspecified size" errors in decoders. |
| Dynamic intra frame period | **off** | Forces regular, predictable keyframes |
| Smart FPS | off | |
| Smart codec | **off** | "Auto tracking" mode causes bitrate bursts |
| Bit rate control | Constrained bit rate | |
| Maximum bit rate | `1–2 Mbps` | Ceiling. See note below. |

> **Note on bitrate.** During this build a great deal of time was spent tuning
> bitrate on the assumption that bandwidth was the problem. **It was not** — see
> §9. At close range the mesh carries 14.9 Mbit/s and even 8 Mbps streamed fine
> once the real bug was fixed. Bitrate becomes genuinely important **at range**,
> not on the bench. Set a sane ceiling and move on.

### 6.2 Audio — know what you have

The camera emits `pcm_mulaw, 8000 Hz, mono, 64 kb/s` alongside video.

This matters for two reasons:

1. **MP4 cannot store `pcm_mulaw`.** Any `ffmpeg -c copy` into `.mp4` will fail
   at the muxer. See §12 for the three ways around it.
2. Audio is small enough to survive link conditions that kill video. During
   debugging, "3 seconds of audio, no video" was the single most diagnostic
   symptom in the entire build. Remember it.

### 6.3 Network settings — `Configuration → Network → General settings`

Select **"Use fixed IP address"** — **not** "Get IP address automatically".

| Field | Value |
|---|---|
| IP address | `192.168.69.143` |
| Subnet mask | `255.255.255.0` |
| Default router | `192.168.69.131` (the Gate) |
| Primary DNS | *(leave blank)* |
| Secondary DNS | *(leave blank)* |
| WINS servers | *(leave blank)* |

Click **Save**.

**Why each of these matters:**

- **Fixed IP is mandatory, not optional.** `socat` hard-targets `.143`. On DHCP,
  the camera's address is granted by a router that will not exist in the field.
  With no DHCP server, the camera falls back to APIPA and `socat` points at
  nothing. The stream "dies" and you waste an hour debugging a network that is
  perfectly healthy.
- **Default router is nearly irrelevant.** The Gate reaches the camera
  `192.168.69.131 → 192.168.69.143` — same subnet, pure ARP, no gateway
  involved. Setting it to the Gate is correct and harmless.
- **DNS must be blank.** The UI auto-populates `192.168.69.1` (the lab router)
  from the DHCP lease you are overriding. That machine will not exist in the
  field. Everything here is reached by raw IP; leaving a pointer to a dead
  resolver only invites boot-time delays.

> **Do this while the lab router is still connected.** Once DHCP is gone, there
> is no reliable way to find the camera's UI to change it.

### 6.4 Subnet collision warning

Your statics (`.131`, `.143`) sit inside the lab router's DHCP pool. On the
bench, the router may lease those addresses to something else and cause an
address conflict. Either reserve both on the router, or move the static pair
above the pool (e.g. `.210` / `.211`). In the field with no router, this cannot
happen.

---

## 7. Part 3 — Gate Pi Configuration

### 7.1 Baseline interfaces

```bash
ip addr
uci show network
```

Expected roles:

| Interface | Role |
|---|---|
| `eth0` | wired camera subnet |
| `bat0` | batman-adv virtual interface |
| `br-ahwlan` | bridge carrying `bat0` — **this is where the mesh IP lives** |
| `wlan0` | mesh backhaul radio (MTU 1532 — batman needs the headroom) |
| `phy1-ap0` | local AP that clients associate to |

> **The mesh IP `10.41.0.1` is on `br-ahwlan`, not on `bat0`.** This trips people
> up constantly. `ifconfig bat0` shows no IPv4 at all. Early firewall rules in
> this build failed partly because they targeted the wrong interface.

### 7.2 Static addressing on eth0

**Inspect first:**

```bash
uci show network.lan
ip route show default
```

**Landmine:** the stock config carries a stale static address under a DHCP proto:

```
network.lan.proto='dhcp'
network.lan.ipaddr='192.168.137.10'    ← inert while proto=dhcp
```

`192.168.137.10` is the Windows Internet Connection Sharing default subnet —
residue from a previous life of this Pi. **If you flip `proto` to `static`
without also setting `ipaddr`, eth0 comes up on `192.168.137.10/24`, the camera
becomes unreachable, and you have made things worse.** Set both in one commit.

**Apply:**

```bash
uci set network.lan.proto='static'
uci set network.lan.ipaddr='192.168.69.131'
uci set network.lan.netmask='255.255.255.0'
uci set network.lan.gateway='192.168.69.1'
uci set network.lan.dns='1.1.1.1'
uci commit network
/etc/init.d/network restart
```

> Substitute your **actual** lab router address for `192.168.69.1` (from
> `ip route show default`). See §16 for what happens if you paste a placeholder.

**Verify — all three must pass:**

```bash
ip addr show eth0        # expect: inet 192.168.69.131/24
ip route                 # expect: 192.168.69.0/24 dev eth0 ... AND default via ...
ping -c 2 192.168.69.143 # expect: replies ~0.4 ms
```

### 7.3 On "no internet" after this change

**This is the goal, not a bug.** The Gate needs internet for exactly one thing:
`opkg install`. Nothing in the camera path uses it. `socat → camera` is
same-subnet ARP; it needs no gateway, no DNS, no router.

In the field you will see `network.wan` fishing for a DHCP lease that never
arrives, and a default route pointing at a router that isn't there. Both are
cosmetically ugly and functionally irrelevant. **Do not "fix" them** — you would
be touching working config for tidiness.

---

## 8. Part 4 — STA Pi Configuration

The STA needs almost nothing. It does **not** run a proxy. It does **not** need
a route to the camera subnet. Its only jobs are to peer with the Gate over
batman-adv and offer an AP for clients.

Two requirements:

1. Mesh peering with the Gate (OpenMANET default config handles this).
2. **`br-ahwlan` MTU set to 1400** — see §9. This is not optional.

Verify peering from the Gate:

```bash
batctl o
```

Expect the STA listed as an originator:

```
Originator            last-seen ( throughput)  Nexthop            [outgoingIF]
 * HalowClient1_wlan0     0.360s (      14.9)  * HalowClient1_wlan0 [    wlan0]
```

If the STA is not listed, the mesh is down and nothing else matters.

---

## 9. Part 5 — The MTU Fix (Critical)

**This is the single most important section in this document. Every other
problem in this build was noise. This was the bug.**

### 9.1 Symptoms

| Test | Result |
|---|---|
| `ping 10.41.0.1` (small packets) | ✅ works |
| `Test-NetConnection 10.41.0.1 -Port 8554` (TCP handshake) | ✅ `True` |
| Audio (`pcm_mulaw`, ~160-byte packets) | ✅ played ~3 seconds |
| H.264 video (full-size ~1500-byte packets) | ❌ black screen |
| Bulk 20 MB HTTP transfer over the mesh | ❌ **0 bytes in 14 minutes** |
| Same stream, laptop on the **Gate's** AP | ✅ perfect |

**Small packets pass. Large packets die.** That signature means MTU. It does not
mean bandwidth, and it does not mean codec.

### 9.2 Why it happens

batman-adv encapsulates every frame with ~30 bytes of its own header. That is
why `wlan0` is MTU **1532** while `bat0` is **1500** — the radio interface
carries the headroom. If the actual over-the-air path cannot carry the full
encapsulated frame, any packet arriving at full 1500 on `bat0` exceeds the limit
after encapsulation and is **silently dropped**. No ICMP "fragmentation needed"
comes back. That is a **path MTU black hole**.

Small packets stay under the ceiling and pass, which is why every
connectivity test looks perfect.

**Why it worked on the Gate's AP:** that path is `camera → Gate (wired) → Gate's
own AP → laptop`. It **never touches the mesh**. Plain 1500 end to end. The mesh
hop is the only new variable when you move to the STA.

### 9.3 Confirming it

From a client associated to the **STA**:

```powershell
ping 10.41.0.1 -f -l 1472    # 1472 payload + 28 header = 1500
ping 10.41.0.1 -f -l 1400
ping 10.41.0.1 -f -l 1300
ping 10.41.0.1 -f -l 1200
```

`-f` = do not fragment. `-l` = payload size.

Measured on this build:

```
1472  →  100% loss          ← the wall
1400  →  0% loss, 37–138 ms
1300  →  0% loss, 24–101 ms
1200  →  0% loss, 16–252 ms
```

The largest size that replies is your real path MTU. Confirmed black hole.

### 9.4 The fix

Clamp the bridge MTU to 1400 on **both** nodes.

**Live (immediate, does not survive reboot):**

```bash
ip link set bat0 mtu 1400
ip link set br-ahwlan mtu 1400
```

**Persistent — do this on the Gate AND the STA:**

Find the device section for `br-ahwlan`:

```bash
uci show network | grep -iE 'bat|@device'
```

On both nodes in this build it was `@device[0]`:

```bash
uci set network.@device[0].mtu='1400'
uci commit network
```

### 9.5 Why you set the bridge and not `bat0`

`bat0` is a batman-adv **interface**; the data path is the **bridge device**
(`br-ahwlan`) that carries `bat0` as a port. The MTU that matters for traffic is
the bridge's. batman-adv sizes `bat0` from its hard interfaces automatically.

More importantly: the Gate's `br-ahwlan` at MTU 1400 means the **Gate's TCP
stack advertises MSS 1360 and cannot emit a full-size packet in the first
place**. Your client honours that advertised MSS in the return direction. Both
directions are capped by the Gate alone. A 1400-byte frame passes through a
1500-MTU bridge without complaint.

That means persisting MTU on the STA is **good hygiene, not the fix**. Do it
anyway so the nodes don't diverge — but if you're debugging, don't expect it to
be the cause.

### 9.6 The finding worth carrying into the field

The STA's config had:

```
network.bat0.fragmentation='1'
```

batman-adv fragmentation was **enabled the whole time** and did not save us. In
theory batman should have split oversized frames and carried them. It didn't —
which proves the drop happened **below** batman-adv, at the 802.11 radio/driver
layer, where batman's fragmentation cannot reach.

**Do not trust `fragmentation=1` to protect you on this radio.** Clamp the MTU.

### 9.7 MTU is not a constant

1400 is a **safe guess**, not a measured optimum. The real ceiling on this link
is somewhere between 1400 and 1471. Not worth chasing for a video stream.

**But:** the effective MTU can shift as the radio drops to lower MCS rates at
distance. **Re-run the ping sweep at every range test point.** See
`RANGE_TESTING.md`.

---

## 10. Part 6 — socat Proxy Services

### 10.1 Why procd and not a manual command

A foreground `socat` dies when the SSH session closes and does not come back on
boot. Running it manually also breeds duplicates — this build accumulated **three
simultaneous socat instances** fighting over port 8554, which caused its own
mysterious failures.

A **procd init script** auto-starts on boot *and* respawns on crash. That is the
difference between a lab demo and something you can leave in a field.

### 10.2 RTSP proxy — port 8554 → camera 554

On the **Gate**:

```bash
cat > /etc/init.d/camera-proxy << 'EOF'
#!/bin/sh /etc/rc.common

START=99
USE_PROCD=1

start_service() {
    procd_open_instance
    procd_set_param command /usr/bin/socat TCP-LISTEN:8554,reuseaddr,fork TCP:192.168.69.143:554
    procd_set_param respawn
    procd_set_param stdout 1
    procd_set_param stderr 1
    procd_close_instance
}
EOF

chmod +x /etc/init.d/camera-proxy
/etc/init.d/camera-proxy enable
/etc/init.d/camera-proxy start
```

### 10.3 HTTP proxy — port 8080 → camera 80

Needed for JPEG snapshots and for reaching the camera's web UI from the mesh
side.

```bash
cat > /etc/init.d/camera-http << 'EOF'
#!/bin/sh /etc/rc.common

START=99
USE_PROCD=1

start_service() {
    procd_open_instance
    procd_set_param command /usr/bin/socat TCP-LISTEN:8080,reuseaddr,fork TCP:192.168.69.143:80
    procd_set_param respawn
    procd_close_instance
}
EOF

chmod +x /etc/init.d/camera-http
/etc/init.d/camera-http enable
/etc/init.d/camera-http start
```

### 10.4 Verify the binary path

The scripts hard-code `/usr/bin/socat`. Confirm:

```bash
which socat
```

If it differs, edit the `command` line to match.

### 10.5 Managing the services

```bash
/etc/init.d/camera-proxy start | stop | restart
/etc/init.d/camera-http  start | stop | restart
ps | grep socat
```

Expect exactly **two** socat processes (8554 and 8080) plus the `grep` line.

> **You cannot `kill` these.** `respawn` means procd relaunches the process with
> a new PID within seconds. This is correct behaviour, not a fault. To actually
> stop one, use `/etc/init.d/camera-proxy stop`. **Never type `socat` directly
> again** — manage it only through the init scripts, or you will recreate the
> duplicate-instance mess.

### 10.6 Note on `reuseaddr`

`reuseaddr` lets socat rebind the port immediately after a crash instead of
waiting out `TIME_WAIT`. Without it, a respawn can fail with "address already in
use" and the service flaps.

### 10.7 socat availability

`socat` installs on the **Gate** (`opkg update && opkg install socat`).

On the **STA** it is not available — `opkg install socat` returns
`Unknown package 'socat'`. The same applies to `iperf3`. The STA's package feed
is incomplete. **This does not matter** — the STA needs no proxy. Do not go down
the rabbit hole of fixing its opkg feeds.

---

## 11. Part 7 — Client Usage: Streaming

Associate the laptop to the **STA's** Wi-Fi AP.

### 11.1 VLC — GUI

`Media → Open Network Stream`, then in the **URL box only**:

```
rtsp://viewer:Halow000@10.41.0.1:8554/live.sdp
```

To add options: tick **"Show more options"** and put them in the **Edit Options**
box that appears — **a separate field**:

```
:rtsp-tcp :network-caching=3000 :avcodec-hw=none
```

> **Do not paste options into the URL box.** VLC URL-encodes the spaces and
> produces `live.sdp%20:rtsp-tcp%20:network-caching=10000`, then fails with
> "unable to open the MRL". This wasted time during the build.

### 11.2 VLC — command line (preferred, repeatable)

```powershell
& "C:\Program Files\VideoLAN\VLC\vlc.exe" --rtsp-tcp --network-caching=3000 "rtsp://viewer:Halow000@10.41.0.1:8554/live.sdp"
```

| Flag | Purpose |
|---|---|
| `--rtsp-tcp` | Force RTSP over TCP. UDP fares badly on a lossy mesh. |
| `--network-caching=3000` | Buffer 3 s. Absorbs jitter (RTT swung 16–252 ms on this link). |
| `--avcodec-hw=none` | Force software decode; sidesteps GPU codec quirks. |

### 11.3 VLC preferences (if you prefer persistent settings)

`Tools → Preferences → Show settings: All → Input/Codecs → Advanced`

- Network caching (ms): `3000`–`5000`
- Live caching (ms): `3000`–`5000`

---

## 12. Part 8 — Client Usage: Recording Video

### 12.1 VLC recording (fine for ad-hoc, poor for unattended)

1. `View → Advanced Controls` — a red record button appears in the toolbar.
2. Press it while the stream plays; press again to stop.
3. Files land in your `Videos` folder.

Or play and record simultaneously from the CLI:

```powershell
& "C:\Program Files\VideoLAN\VLC\vlc.exe" --rtsp-tcp --network-caching=3000 "rtsp://viewer:Halow000@10.41.0.1:8554/live.sdp" --sout "#duplicate{dst=display,dst=std{access=file,mux=ts,dst=C:\capture\feed.ts}}"
```

**Limitation:** VLC produces one large file. If anything interrupts it, the whole
file may be unusable. It is a viewer that grudgingly records.

### 12.2 ffmpeg recording (use this for anything unattended)

Install:

```powershell
winget install ffmpeg
```

Find it if it isn't on PATH:

```powershell
Get-ChildItem -Path "$env:LOCALAPPDATA\Microsoft\WinGet\Packages" -Filter "ffmpeg.exe" -Recurse -ErrorAction SilentlyContinue | Select-Object -ExpandProperty FullName
```

Add to PATH permanently via `System Properties → Environment Variables`, or for
the current session:

```powershell
$env:Path += ";C:\Users\<you>\AppData\Local\Microsoft\WinGet\Packages\Gyan.FFmpeg_Microsoft.Winget.Source_8wekyb3d8bbwe\ffmpeg-8.1.2-full_build\bin"
```

**Create the output directory first — ffmpeg will not:**

```powershell
mkdir C:\capture
```

**Record, segmented, no audio (recommended):**

```powershell
ffmpeg -rtsp_transport tcp -i "rtsp://viewer:Halow000@10.41.0.1:8554/live.sdp" -an -c:v copy -f segment -segment_time 300 -reset_timestamps 1 C:\capture\cam_%03d.mp4
```

| Flag | Purpose |
|---|---|
| `-rtsp_transport tcp` | TCP, same reasoning as VLC |
| `-an` | **Drop audio.** Required for MP4 (see below), and saves 64 kbps on a fragile link. |
| `-c:v copy` | **No decode, no re-encode.** Writes the camera's H.264 bytes straight to disk. Near-zero CPU, zero quality loss. |
| `-f segment -segment_time 300` | New file every 5 minutes. A link drop costs you one segment, not the whole recording. |
| `-reset_timestamps 1` | Each segment starts at t=0 so it plays standalone |

### 12.3 The MP4 / audio trap

The camera's audio is `pcm_mulaw`. **MP4 has no way to store it.** `-c copy` into
`.mp4` fails at the muxer. Three ways out:

| Option | Command fragment | Trade-off |
|---|---|---|
| **A — drop audio** *(recommended)* | `-an -c:v copy ... cam_%03d.mp4` | Simplest, most portable, saves bandwidth |
| **B — Matroska** | `-c copy ... cam_%03d.mkv` | Keeps audio, container accepts anything |
| **C — transcode audio** | `-c:v copy -c:a aac ... cam_%03d.mp4` | Keeps audio in MP4, small CPU cost, video untouched |

### 12.4 Diagnostic use of ffmpeg

ffmpeg's error output is vastly more informative than VLC's "unable to open the
MRL". When debugging, always ask ffmpeg first:

```powershell
ffmpeg -rtsp_transport tcp -i "rtsp://viewer:Halow000@10.41.0.1:8554/live.sdp" -t 5 -f null -
```

Healthy output on this build:

```
Input #0, rtsp, from 'rtsp://viewer:Halow000@10.41.0.1:8554/live.sdp':
  Stream #0:0: Video: h264 (Main), yuvj420p, 640x480, 10 fps, 20 tbr, 90k tbn
  Stream #0:1: Audio: pcm_mulaw, 8000 Hz, mono, s16, 64 kb/s
```

This distinguishes `401 Unauthorized` from `Connection refused` from a timeout —
three unrelated problems that VLC renders as one identical dialog box.

---

## 13. Part 9 — Client Usage: Snapshots

### 13.1 Why snapshots, not frame-grabs

**Do not pull the RTSP stream to extract a still.** That drags the entire video
stream across the mesh to keep one frame — the exact thing that breaks on a weak
link.

The camera serves a single JPEG over HTTP: one small request, one small
response, no stream at all. A few tens of KB. It succeeds on links that cannot
carry video. **That is your bad-connection mode.**

### 13.2 VLC snapshot

`Shift+S` while playing, or `Video → Take Snapshot`. Destination set in
`Tools → Preferences → Video → Video snapshots`.

### 13.3 curl snapshot (the real method)

Requires the HTTP proxy from §10.3.

```powershell
$ts = Get-Date -Format "yyyyMMdd_HHmmss"
curl.exe --digest -u viewer:Halow000 --fail --remove-on-error -o "C:\capture\snap_$ts.jpg" http://10.41.0.1:8080/cgi-bin/viewer/video.jpg
```

**Every flag here exists for a reason learned the hard way:**

| Flag | Why |
|---|---|
| `--digest` | **VIVOTEK's web CGI requires Digest auth.** `curl -u` alone sends *Basic*, and the camera returns 401. RTSP and HTTP negotiate auth **separately** — which is why `viewer:Halow000` works on 554 and is rejected on 80. Use `--anyauth` if unsure. |
| `--fail` | Without it, curl **saves the HTTP error page to disk and exits 0**. This build produced a 190-byte file named `snap.jpg` whose contents were `<HTML><HEAD><TITLE>401 Unauthorized</TITLE>...`. A script cannot tell that from a real image. |
| `--remove-on-error` | curl creates the output file *before* it knows the request failed. This deletes the zero-byte remnant. Failures should leave **nothing**. |
| `$ts` in filename | `-o` takes a literal name — reusing it overwrites every time. Timestamped names also sort chronologically. |

### 13.4 Verify you actually got a JPEG

Never trust the extension:

```powershell
Get-Content C:\capture\snap.jpg -TotalCount 1 -Encoding Byte
```

- Starts with `255 216` (`0xFFD8`) → real JPEG
- Starts with `60` (`<`) → it's HTML again

### 13.5 Snapshot loop — `C:\capture\snaploop.ps1`

```powershell
while ($true) {
    $ts  = Get-Date -Format "yyyyMMdd_HHmmss"
    $out = "C:\capture\snap_$ts.jpg"
    curl.exe --digest -u viewer:Halow000 --fail --remove-on-error -s -o $out "http://10.41.0.1:8080/cgi-bin/viewer/video.jpg"
    if ($LASTEXITCODE -eq 0) {
        Write-Host "$ts  OK   $((Get-Item $out).Length) bytes"
    } else {
        Write-Host "$ts  FAIL curl=$LASTEXITCODE" -ForegroundColor Red
    }
    Start-Sleep -Seconds 10
}
```

Run: `powershell -File C:\capture\snaploop.ps1` — Ctrl+C stops it.

The `$LASTEXITCODE` check is the point. `--fail` makes curl return non-zero on
HTTP errors, so the loop **knows** when a grab failed instead of silently
accumulating gaps. At range, that console output is your first real dataset on
link reliability.

**Useful curl exit codes seen in this build:**

| Code | Meaning | What it told us |
|---|---|---|
| `22` | HTTP error ≥400 (with `--fail`) | Auth or path problem |
| `52` | **Empty reply from server** | socat accepted the TCP connection, then could not reach the camera, and closed. **Not a mesh problem.** |

### 13.6 Storage math

640×480 JPEG ≈ 30–50 KB. At 10 s intervals: **8,640 files/day, ~350 MB/day**.
Fine on a laptop. On a Pi SD card you would fill it in weeks and wear the card
out. Add retention now:

```powershell
Get-ChildItem C:\capture\snap_*.jpg | Where-Object { $_.LastWriteTime -lt (Get-Date).AddDays(-7) } | Remove-Item
```

### 13.7 Better architecture for the field

Fixed-interval polling captures mostly empty frames. The IT9388-HT has
**motion detection and event triggers built in** (`Configuration → Event`). It
can push a JPEG via FTP/HTTP **only when something moves** — dramatically less
traffic on the link that is already your bottleneck.

The polling loop is right for **range characterisation**, where you want a steady
heartbeat to measure against. Do not carry it into the production design.

Also consider the standard surveillance architecture: **record full-resolution
locally to the camera's SD card, stream a low-resolution Stream 2 over the mesh
for monitoring, retrieve full-res later.** Never fight the radio for archival
quality. The camera supports Streams 1/2/3 at independent settings.

---

## 14. Part 10 — Acceptance Test (Cold Boot, No Internet)

**Nothing is proven until this passes.** Every fix in this build lives in `uci`
config or a procd service, and the failure modes stack: bridge MTU on both nodes,
socat auto-start on both ports, camera static IP, Gate static IP. Any one failing
silently produces a black screen identical to the others.

### Procedure

1. **Physically remove the WAN uplink** from the PoE switch.
2. Power-cycle **all three**: Gate, STA, and camera.
3. Wait ~90 seconds for boot and mesh re-establishment.
4. Associate the laptop to the **STA's** Wi-Fi.
5. Run:

```powershell
& "C:\Program Files\VideoLAN\VLC\vlc.exe" --rtsp-tcp --network-caching=3000 "rtsp://viewer:Halow000@10.41.0.1:8554/live.sdp"
```

**Pass = video appears with no internet, no DHCP server, and no manual commands.**

Anything less is a lab demo with a router in the room.

> **Do not test by rebooting only the Gate.** If the STA keeps a live-only MTU
> setting, the test passes and you walk away believing the system is boot-proof —
> until the first STA power-cycle in a field drops you back into the black hole.
> A false pass is worse than a failure.

---

## 15. Troubleshooting Decision Tree

Run these three from the client, in order. They split the problem cleanly.

```powershell
ping 10.41.0.1                             # 1. mesh alive?
ping 10.41.0.1 -f -l 1400                  # 2. MTU still clamped?
Test-NetConnection 10.41.0.1 -Port 8554    # 3. socat listening?
```

| Result | Layer | Go to |
|---|---|---|
| Ping fails | Mesh / radio | `batctl o`, `iw dev wlan0 station dump` on the Gate |
| Ping OK, 1400 ping fails | MTU didn't persist | §9.4 |
| Ping OK, port `False` | socat not running | `ps \| grep socat`, restart the init script |
| Ping OK, port `True`, VLC black screen | Throughput / MTU | §9 — connection is fine, packets are dying |
| Ping OK, port `True`, VLC "**unable to open the MRL**" | **Connection layer** — different from black screen | §15.1 |

### 15.1 `TcpTestSucceeded: True` proves less than you think

socat accepts your TCP connection **first**, then tries to reach the camera. If
*that* fails, socat closes your session — but the handshake already completed, so
PowerShell reports `True`.

**`True` means socat is listening. It does not mean the camera is reachable.**

Distinguish with the differential test — same socat, same mesh, same camera,
different port:

```powershell
curl.exe --digest -u viewer:Halow000 --fail -o C:\capture\test.jpg http://10.41.0.1:8080/cgi-bin/viewer/video.jpg
```

- **JPEG arrives** → mesh, socat, and Gate↔camera all fine. Problem is
  RTSP-specific.
- **`curl: (52) Empty reply from server`** → socat cannot reach the camera.
  Everything upstream is fine. **Go check the Gate's eth0.**

Then on the Gate:

```bash
ip addr show eth0                  # does eth0 have an IPv4 address at all?
ip route                           # is there a 192.168.69.0/24 route?
ping -c 2 192.168.69.143           # "Network unreachable" = no route, not a dead camera
arp -n | grep 192.168.69.143       # MAC should be 00:02:d1:a1:af:2a
logread | grep netifd              # ← config validation errors appear here
```

Probe the camera's ports directly, bypassing socat:

```bash
socat -T3 - TCP:192.168.69.143:80 <<< $'GET /cgi-bin/viewer/video.jpg HTTP/1.0\r\n\r\n' | head -c 200
socat -T3 - TCP:192.168.69.143:554 <<< $'OPTIONS rtsp://192.168.69.143:554/live.sdp RTSP/1.0\r\nCSeq: 1\r\n\r\n'
```

Expect an HTTP header (even a 401) and `RTSP/1.0 200 OK`. `Connection refused`
means nothing is listening. Silence means wrong device or filtered.

### 15.2 `ping: sendto: Network unreachable`

This is **not** "the camera didn't answer". It means the kernel has **no route to
that subnet** and never sent anything. `arp -n` returns nothing for the same
reason — it never tried. eth0 has lost its address. Go to §16.1.

---

## 16. Things That Do Not Work, and Why

### 16.1 A placeholder in a `uci set` breaks the *entire* interface

This cost an hour. The Gate's config ended up with:

```
network.lan.gateway='<the address from step 1>'
```

netifd **validates every option before bringing the interface up**. One invalid
value causes the **whole `lan` config to be rejected** — not just that line.
Result: eth0 had no IPv4 address at all, only link-local IPv6. No address → no
`192.168.69.0/24` route → `Network unreachable` → socat couldn't reach the camera
→ `curl: (52)` on both ports → VLC "unable to open the MRL".

**Every symptom, one bad string.**

**`logread | grep netifd` shows the validation error explicitly** and would have
skipped the entire detour. When an OpenWrt interface silently has no address
despite a config that looks correct, netifd rejected it — and the log says why.
Look there **first**, not last.

### 16.2 `iptables` does not exist on OpenWrt 24.10

```
-ash: iptables: not found
```

24.10 uses `nftables` / `fw4`. Every `iptables` tutorial you find will fail.

### 16.3 `uci firewall redirect` (DNAT) rules were silently dropped

Multiple variants were tried — `src='*'`, `src_ip='10.41.0.0/16'`, `src='lan'`
with `dest='lan'`, plus `zone[0].forward='ACCEPT'` / `input='ACCEPT'`. All
committed cleanly. **All were ignored by fw4**, because mesh traffic arrives on
`br-ahwlan`, which doesn't map to a standard zone in OpenMANET's custom
structure. `Test-NetConnection` stayed `False` throughout.

**socat bypasses this entirely.** Do not repeat this experiment.

### 16.4 OpenMANET's ffmpeg cannot decode H.264

```
configuration: ... --disable-decoder=h264 --disable-decoder=hevc --disable-decoder=vc1
[h264_v4l2m2m] Could not find a valid device
[rtsp] Could not find codec parameters for stream 0 (Video: h264, none): unspecified size
```

The bundled ffmpeg was **deliberately compiled without H.264/HEVC decoders**.

**This is a red herring for streaming** — socat passes raw bytes and nothing on
the Pi decodes anything. It only matters if you try to transcode or analyse video
**on the Pi**, which you should not. It is, however, a useful reminder that
diagnostics run *on the Gate* will lie to you about codecs. **Run ffmpeg
diagnostics from the laptop instead**, which has a real decoder.

### 16.5 The STA's package feed is incomplete

`socat` and `iperf3` both return `Unknown package`. The STA doesn't need either.
Don't fix the feed; work around it.

### 16.6 `Test-NetConnection 10.41.1.1 -Port 8554` returning `False` is correct

The STA runs no proxy. Always target `10.41.0.1`. This is not a bug and does not
need fixing.

### 16.7 Bitrate tuning did not fix anything

Substantial time went into lowering the camera's max bitrate from 8 Mbps to
512 kbps on the theory that HaLow bandwidth was the wall. It changed nothing —
because 125 KB/s of *full-size packets* hits the same MTU wall as 1 MB/s of them.
**Packet size was the problem, not packet rate.**

---

## 17. Post-Mortem: What This Build Should Have Taken

The working system is roughly **six commands**. It took an evening because the
diagnosis chased the wrong layer for hours.

**The tell was present early and was read wrong:** *3 seconds of audio, no
video.* Audio is 64 kbps in ~160-byte packets. Video is H.264 in ~1500-byte
packets. Audio survived; video didn't. **Small packets pass, large packets die
= MTU.** Not bandwidth. Not codec. Not firewall.

Time was instead spent on:

- Bitrate tuning (irrelevant — §16.7)
- Codec switching (irrelevant — camera was already H.264)
- VLC caching flags (irrelevant)
- fw4 firewall rules (dead end — §16.3)
- The ffmpeg decoder discovery (interesting, but a red herring — §16.4)

**The discipline to adopt:**

> When a mesh link "sort of works" — ping fine, TCP handshake fine, small things
> pass, big things fail — run `ping -f -l` **before touching anything at the
> application layer**. Five minutes instead of an evening.

Second lesson, from §16.1: **when an interface has no address despite correct-looking
config, read `logread | grep netifd` immediately.** Don't infer, don't guess. The
daemon already told you what it rejected.

---

## 18. Known Limitations and Open Items

| Item | Status |
|---|---|
| **MTU 1400 is a guess** | Real ceiling is between 1400 and 1471. Not worth optimising for video. **Re-measure at range** — it can shift with MCS rate. |
| **Validated at point-blank only** | `-26 dBm`, 14.9 Mbit/s. Says nothing about field performance. See `RANGE_TESTING.md`. |
| **Which radio actually carries the mesh is unverified** | See warning below. **Resolve this before range testing.** |
| **Single-hop only** | Two nodes. Multi-hop batman-adv behaviour untested. |
| **`network.lan.masq='1'`** | Residue from the failed firewall attempts. Irrelevant to socat (which originates traffic from the Pi itself). Harmless — leave it. |
| **Stale `192.168.137.10`** | Still in config history. Landmine if `ipaddr` is ever unset while `proto=static`. |
| **Credentials in plaintext** | `viewer:Halow000` appears in every URL, in shell history, and in this document. Acceptable for a lab. Not acceptable for deployment. |
| **No watchdog on the client side** | ffmpeg exits on stream loss and does not retry. Wrap it in a loop for unattended capture. |
| **Statics sit inside the lab DHCP pool** | Conflict risk on the bench (§6.4). Non-issue in the field. |

### ⚠ Verify which radio is carrying the mesh

`iw dev wlan0 station dump` on the Gate reports:

```
tx bitrate:  325.0 MBit/s VHT-MCS 7 80MHz short GI VHT-NSS 1
signal:      -26 dBm
expected throughput:  14.648Mbps
mesh plink:  ESTAB
```

**`VHT-MCS 7 / 80 MHz` is 802.11ac signalling — not 802.11ah (HaLow).** HaLow
uses S1G rates on 1/2/4/8 MHz channels and tops out around 78 Mbit/s.

Two possible explanations, and they have **opposite implications for range
testing**:

1. **`iw` is misreporting.** Older `iw` builds do not understand S1G rate info
   and can fall back to interpreting it as VHT. The measured 14.6–14.9 Mbit/s is
   entirely plausible for HaLow at close range, which supports this reading.
2. **The batman mesh is riding on the Pi's onboard 5 GHz radio**, and the HaLow
   board is not actually in the data path. Note `batmesh0` and `batmesh1` both
   exist as batadv hardifs — two radios were intended to be in the mesh.

**This must be resolved before range testing, because it determines everything.**
If the mesh is on 5 GHz, you will measure 5 GHz range (~100 m LOS) and conclude
HaLow doesn't work. If it's HaLow, you should see kilometres.

Resolve it with:

```bash
iw dev                      # list all wiphys and interfaces
iw phy                      # look for S1G / sub-GHz channel support
batctl if                   # which interfaces are actually in the mesh
iw dev wlan0 info           # channel and frequency — sub-GHz or 5 GHz?
```

**The frequency in `iw dev wlan0 info` settles it.** Sub-GHz (roughly 863–928 MHz
depending on region) = HaLow. ~5 GHz = onboard Wi-Fi.

---

## Quick Reference Card

```bash
# ---- GATE (HalowGate, 10.41.0.1) ----
ps | grep socat                       # expect 2 instances: 8554 + 8080
batctl o                              # mesh peers + throughput
iw dev wlan0 station dump             # signal, bitrate, retries
ip addr show eth0                     # expect 192.168.69.131/24
ip addr show br-ahwlan                # expect 10.41.0.1/16, mtu 1400
ip route                              # expect 192.168.69.0/24 dev eth0
ping -c 2 192.168.69.143              # camera alive
logread | grep netifd                 # config validation errors
/etc/init.d/camera-proxy restart      # RTSP proxy
/etc/init.d/camera-http restart       # HTTP proxy

# ---- STA (HalowClient1, 10.41.1.1) ----
ip link show br-ahwlan | grep mtu     # expect mtu 1400
uci show network | grep -iE 'bat|@device'
```

```powershell
# ---- CLIENT (on STA Wi-Fi) ----
ping 10.41.0.1
ping 10.41.0.1 -f -l 1400
Test-NetConnection 10.41.0.1 -Port 8554

# stream
& "C:\Program Files\VideoLAN\VLC\vlc.exe" --rtsp-tcp --network-caching=3000 "rtsp://viewer:Halow000@10.41.0.1:8554/live.sdp"

# diagnose (better errors than VLC)
ffmpeg -rtsp_transport tcp -i "rtsp://viewer:Halow000@10.41.0.1:8554/live.sdp" -t 5 -f null -

# record, segmented, no audio
ffmpeg -rtsp_transport tcp -i "rtsp://viewer:Halow000@10.41.0.1:8554/live.sdp" -an -c:v copy -f segment -segment_time 300 -reset_timestamps 1 C:\capture\cam_%03d.mp4

# snapshot
curl.exe --digest -u viewer:Halow000 --fail --remove-on-error -o C:\capture\snap.jpg http://10.41.0.1:8080/cgi-bin/viewer/video.jpg
```

---

*Built and documented July 2026. OpenMANET 24.10 / 1.6.4, batman-adv
2025.4-openwrt-2 (BATMAN_V), VIVOTEK IT9388-HT firmware 0223b.*
