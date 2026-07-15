# Range Testing Protocol — Mesh Video Link

Companion to `README.md`. This is a field procedure for characterising how far
the link carries video, where it degrades, and where it dies.

**Read §0 before doing anything else.** If you skip it, every number you collect
may be measuring the wrong radio.

---

## 0. STOP — Verify Which Radio Carries the Mesh

Your bench data says:

```
tx bitrate:  325.0 MBit/s VHT-MCS 7 80MHz short GI VHT-NSS 1
signal:      -26 dBm
expected throughput:  14.648Mbps
```

**`VHT-MCS 7 / 80 MHz` is 802.11ac signalling.** HaLow (802.11ah) uses S1G rates
on 1/2/4/8 MHz sub-GHz channels and tops out near 78 Mbit/s. You should not see
"VHT" or "80MHz" on a HaLow link.

Either:

- **`iw` is misreporting S1G as VHT** (a known limitation of older `iw` builds),
  and the mesh really is on HaLow; or
- **the batman mesh is running on the Pi's onboard 5 GHz radio** and the HaLow
  board isn't in the data path at all.

The 14.6 Mbit/s expected throughput is plausible for *either*, so it doesn't
settle it.

### This decides your entire test plan

| If the mesh is on… | Expect | Test increments | Total range to plan for |
|---|---|---|---|
| **HaLow (sub-GHz)** | Hundreds of metres to km | 100 m → 250 → 500 → 1 km → 2 km | Kilometres |
| **5 GHz 802.11ac** | ~50–150 m LOS | 10 m → 25 → 50 → 75 → 100 m | ~100 m |

Testing a 5 GHz link on a HaLow test plan will make you conclude "HaLow doesn't
work" when you never used HaLow.

### Resolve it

On the Gate:

```bash
iw dev                      # every wiphy and interface
iw dev wlan0 info           # ← THE ANSWER: channel and frequency
iw phy                      # supported bands; look for S1G / sub-GHz
batctl if                   # which interfaces are actually IN the mesh
```

**`iw dev wlan0 info` settles it:**

- Frequency ~**863–928 MHz** (region dependent) → **HaLow**. Proceed.
- Frequency ~**5 GHz** → **onboard Wi-Fi**. The HaLow board is not carrying your
  video. Fix that *before* range testing, or you're characterising the wrong
  radio.

Also check whether both `batmesh0` and `batmesh1` hardifs are active — your
config defines two, and `bonding='1'` is set. If two radios are in the mesh,
batman may be selecting the *better* one (5 GHz at close range), and will only
fall back to HaLow when 5 GHz drops out. **That would make your bench results
5 GHz and your field results HaLow — with a confusing transition in between.**

`batctl if` tells you what's actually enslaved.

**Record the answer in your log before you walk anywhere.**

---

## 1. What You Are Actually Measuring

Four things, and they fail in a specific order:

1. **RF link** — can the radios hear each other? (`signal`, `tx bitrate`)
2. **Path MTU** — what's the largest frame that survives? (`ping -f -l`)
3. **Throughput** — how many bits per second actually land? (`batctl o`)
4. **Application** — does video play, does a JPEG arrive?

The insight from the build: **these do not degrade together.** RF can look fine
while MTU collapses. Ping can succeed at 100% while video is dead. That is
exactly what happened on the bench — `-26 dBm`, perfect ping, dead video.

**Measure all four at every point.** If you only log "video worked / didn't", you
learn nothing about *why*.

---

## 2. Equipment

| Item | Notes |
|---|---|
| STA node + battery | Sized for the full session. A dead node mid-field ends the test. |
| Client laptop | On the STA's AP |
| GPS / phone with GPS | Log actual coordinates, not paced estimates |
| Tripods or masts ×2 | **Antenna height dominates range.** Ground-level = worst case. |
| Tape measure / rangefinder | For short increments |
| Second person + radio/phone | To read Gate-side stats while you're at distance |
| Paper log or laptop CSV | Structured. Not memory. |
| Camera pointed at something moving | A static scene compresses to almost nothing and will flatter your results |

> **Point the camera at motion.** H.264 on a static scene produces a trickle of
> bits — you'd measure the encoder, not the link. Use a road, foliage, a person
> walking. This matters more than people expect.

---

## 3. Baseline (Do This Before Leaving the Bench)

Nodes side by side, ~1 m apart. This is your control.

**Gate:**

```bash
iw dev wlan0 info
iw dev wlan0 station dump
batctl o
batctl if
```

Record: `signal`, `signal avg`, `tx bitrate`, `rx bitrate`, `tx retries`,
`tx failed`, `expected throughput`, `mesh airtime link metric`, batman
`throughput`.

Bench reference values:

```
signal:                     -26 dBm
tx bitrate:                 325.0 MBit/s (see §0 — verify this)
tx retries:                 42413
tx failed:                  5675
expected throughput:        14.648 Mbps
mesh airtime link metric:   547
batctl o throughput:        14.9
```

> Note the retries/failed counts are **cumulative since association** — they only
> mean something as a *rate*. Record `connected time` alongside them, or reset by
> re-associating, so you can compute retries/second and compare points fairly.

**Client (on STA AP):**

```powershell
ping 10.41.0.1 -n 20
ping 10.41.0.1 -f -l 1472
ping 10.41.0.1 -f -l 1400
Test-NetConnection 10.41.0.1 -Port 8554
```

**Application:**

```powershell
ffmpeg -rtsp_transport tcp -i "rtsp://viewer:Halow000@10.41.0.1:8554/live.sdp" -t 30 -f null -
```

Let it run 30 s. Record the `frame=` count, `fps=`, `bitrate=`, and any
`dropped`/`error` lines. **This is your best single application-layer metric** —
far better than "the video looked OK".

---

## 4. Throughput Test Without iperf3

`iperf3` installs on the Gate but **not** on the STA. Use socat + curl instead —
no packages needed on either side.

**On the Gate:**

```bash
dd if=/dev/zero of=/tmp/test.bin bs=1M count=20
socat TCP-LISTEN:5001,reuseaddr - < /tmp/test.bin
```

**On the client (STA side):**

```powershell
Measure-Command { curl.exe -o NUL http://10.41.0.1:5001 }
```

20 MB = 160 megabits. **Mbps = 160 ÷ seconds.**

> The `socat TCP-LISTEN:5001` above serves **once** and exits. Re-run it on the
> Gate for each measurement. Have your second person do this.

**Interpreting it:** on the bench during the black-hole bug this returned **0
bytes in 14 minutes** — a total stall, not a slow transfer. If you see that
pattern in the field (0 bytes, not slow bytes), suspect MTU, not distance.

If `iperf3` is available on both ends by the time you test, prefer it:

```bash
# Gate
iperf3 -s
```
```powershell
# client
iperf3 -c 10.41.0.1 -t 10
iperf3 -c 10.41.0.1 -t 10 -R      # reverse — uplink and downlink differ
```

---

## 5. The MTU Sweep at Distance — The Non-Obvious One

**This is the step everyone skips and it's the one that bit this project.**

As the link degrades, the radio drops to lower MCS rates. Effective frame
capacity can shift. **Your path MTU is not a constant.**

At **every** test point:

```powershell
ping 10.41.0.1 -f -l 1472 -n 10
ping 10.41.0.1 -f -l 1400 -n 10
ping 10.41.0.1 -f -l 1300 -n 10
ping 10.41.0.1 -f -l 1200 -n 10
ping 10.41.0.1 -f -l 1000 -n 10
ping 10.41.0.1 -f -l 800  -n 10
```

Record the **largest size with 0% loss**. Bench value was between 1400 and 1471.

**If the ceiling drops below 1400 at range, your configured MTU is now too large
and video will fail exactly as it did on the bench** — with perfect ping and a
black screen. That is the single most likely field failure mode, and it will look
like "we're out of range" when you're not.

**If that happens:** re-clamp both nodes to the new measured ceiling minus margin
and retest.

```bash
uci set network.@device[0].mtu='<new value>'
uci commit network
/etc/init.d/network restart      # note: this rebuilds the mesh — allow ~60s
```

Consider whether an **MSS clamp** on the Gate is more robust than chasing MTU:

```bash
nft add rule inet fw4 forward tcp flags syn tcp option maxseg size set 1200
```

This forces every TCP connection crossing the Gate to negotiate small segments
regardless of what the interfaces claim. Untested in this build — validate on the
bench before relying on it in a field.

---

## 6. Test Procedure

### 6.1 Setup

- Gate stationary with the camera. Antenna at final deployment height.
- STA on a tripod at the **same height** as the Gate. Height symmetry matters.
- **Match antenna polarisation** at both ends (both vertical, typically). A
  polarisation mismatch costs ~20 dB and will masquerade as distance.
- Keep the client laptop within a metre of the STA — you are testing the
  **Gate↔STA** link, not the laptop's Wi-Fi.

### 6.2 At each distance point

Work through this list every time. Do not shortcut it.

| # | Action | Records |
|---|---|---|
| 1 | GPS coordinates + distance | Ground truth |
| 2 | `iw dev wlan0 station dump` (Gate) | signal, signal avg, tx/rx bitrate, retries, failed, expected throughput, connected time |
| 3 | `batctl o` (Gate) | throughput, last-seen |
| 4 | `ping 10.41.0.1 -n 50` | RTT min/avg/max, loss % |
| 5 | **MTU sweep** (§5) | largest size at 0% loss |
| 6 | Throughput test (§4) | Mbps |
| 7 | `Test-NetConnection ... -Port 8554` | True/False |
| 8 | `ffmpeg ... -t 30 -f null -` | frames, fps, bitrate, drops |
| 9 | Snapshot: `curl --digest --fail -w "%{time_total} %{size_download}\n"` | seconds, bytes, exit code |
| 10 | Subjective note | "smooth" / "stuttering" / "black" / "audio only" |

`curl` timing variant for step 9:

```powershell
curl.exe --digest -u viewer:Halow000 --fail -s -o C:\capture\r_test.jpg -w "%{time_total}s  %{size_download} bytes  http=%{http_code}`n" http://10.41.0.1:8080/cgi-bin/viewer/video.jpg
```

### 6.3 Increments

Use the table from §0 based on which radio you confirmed.

**Method:** move out, take a full reading, move again. When something first
fails, **halve the previous step** and re-test to find the boundary precisely.
Don't jump straight to "the far edge" — the interesting data is at the transition.

### 6.4 Both conditions

Run the whole sweep twice:

1. **Clear line of sight** — best case. Establishes the ceiling.
2. **Obstructed / realistic** — through crops, a treeline, a rise, a building.
   This is what your deployment actually is.

The delta between them is the number that matters for site planning. A farm at
crop height in mid-season is emphatically not LOS.

### 6.5 Fresnel zone

Range is not just distance. The **first Fresnel zone** must be reasonably clear —
crops, ground, and vegetation intruding into it cost you far more than free-space
loss predicts.

Radius at midpoint (metres):

```
r = 8.657 × √(d / f)

  d = total link distance in km
  f = frequency in GHz
```

At 900 MHz (HaLow) over 1 km: `r = 8.657 × √(1 / 0.9) ≈ 9.1 m`.
At 5 GHz over 100 m: `r = 8.657 × √(0.1 / 5) ≈ 1.2 m`.

**Practical consequence:** a 1 km HaLow link wants ~9 m of clearance at the
midpoint, and you should aim for at least 60% of that. Mounting nodes on
2 m poles over a 1 km span of crops means the Fresnel zone is substantially
blocked, and you will underperform theory badly. **Height is not a nicety — it's
the dominant variable.** Budget for masts.

---

## 7. Data Log Template

Keep it as CSV. You want to plot this.

```csv
point,dist_m,los,gps_lat,gps_lon,ant_ht_m,signal_dbm,signal_avg,tx_bitrate,rx_bitrate,tx_retries,tx_failed,connected_s,expected_tput,batctl_tput,rtt_min,rtt_avg,rtt_max,loss_pct,mtu_ceiling,tput_mbps,port8554,ffmpeg_fps,ffmpeg_drops,snap_time_s,snap_bytes,verdict
0,1,LOS,,,1.0,-26,-24,325,325,42413,5675,3436,14.648,14.9,8,9,12,0,1400+,,True,10,0,,,smooth
1,,,,,,,,,,,,,,,,,,,,,,,,,
```

`verdict` vocabulary — be disciplined about this, it's your primary output:

- `smooth` — full fps, no visible drops
- `stutter` — plays but drops frames
- `audio-only` — **the MTU signature. Investigate, do not record as "out of range."**
- `black` — connects, no picture
- `no-connect` — port test False
- `no-link` — mesh down, ping fails

---

## 8. Deriving Your Operating Thresholds

The point of all this is to answer the question you asked during the build:
*"stream when the connection is good, snapshot when it isn't"* — with a **number**
instead of a vibe.

From your logged data, find:

| Threshold | Definition |
|---|---|
| **T_video** | Largest distance / lowest throughput at which `verdict = smooth` |
| **T_degraded** | Where `stutter` starts |
| **T_image** | Furthest point where a snapshot still arrives (curl exit 0) |
| **T_dead** | Where the mesh drops |

Pick your switching metric from what actually correlates in your data. Candidates,
roughly in order of usefulness:

1. **`batctl o` throughput** — batman's own estimate, cheap to poll, directly
   about the mesh
2. **`signal` from `station dump`** — RF only; may not predict application
   behaviour (it certainly didn't on the bench: `-26 dBm` and dead video)
3. **ping loss %** — cheap, but the black hole taught you ping lies
4. **ffmpeg fps** — the ground truth, but you can only measure it by streaming

**Do not pick `signal`.** The whole lesson of this build is that RF health and
application health decouple.

Then the controller writes itself:

```
poll batctl o every 30 s
  throughput > T_video      → run ffmpeg segmented recording
  T_image < tput < T_video  → kill ffmpeg, run snapshot loop
  tput < T_image            → back off, retry every 60 s, log the gap
```

Add **hysteresis** — different thresholds for switching up vs down — or the
system will oscillate at the boundary. Roughly 20% gap is a reasonable start.

> **Do not build this controller before you have the data.** You would be tuning
> thresholds against numbers you don't have. That is exactly backwards, and it's
> the same mistake that made the original debugging take an evening: acting on
> assumption instead of measurement.

---

## 9. Field Safety and Practicalities

- **Don't lose the node.** If the STA drops off the mesh at distance, you have no
  remote access. Know its physical location. Consider a serial console or a
  known-good fallback config before you walk out.
- **Watch battery.** Log voltage at each point. A sagging supply degrades RF and
  will look exactly like distance.
- **Weather matters.** Rain, humidity, and foliage moisture all cost dB.
  Record conditions.
- **Time of day.** Crops move, people move, and 2.4/5 GHz bands get busy. Sub-GHz
  is quieter but not empty.
- **Regulatory.** Confirm your sub-GHz band and duty cycle limits for the
  deployment country. Ghana and the US differ; 902–928 MHz is not universally
  available.
- **Take the bench-known-good with you.** If everything fails at 500 m, you want
  to prove the system still works at 1 m *right there*, not discover on the drive
  home that a cable came loose.

---

## 10. What to Do With the Results

You are building toward autonomous agricultural robots for smallholder farms.
The range data feeds three decisions:

1. **Node spacing** — how far apart mesh nodes must sit for coverage. This is the
   number that determines hardware cost per hectare.
2. **Stream budget** — resolution/fps/bitrate that works at your *worst* required
   distance, not your best.
3. **Architecture** — if the data shows video is marginal at required range, stop
   fighting it. Go to the design flagged in `README.md` §13.7: **record
   full-res to the camera's SD card, stream a low-res Stream 2 over the mesh for
   monitoring, retrieve full-res later.** Never fight the radio for archival
   quality.

Option 3 is very likely the right answer for a real deployment. The range test's
job is to tell you *how much* low-res you can afford — and to prove it with
numbers rather than assumption.

---

*Companion to `README.md`. Bench baseline: OpenMANET 24.10 / 1.6.4,
batman-adv 2025.4-openwrt-2 (BATMAN_V), VIVOTEK IT9388-HT, single hop,
-26 dBm, 14.9 Mbit/s.*
