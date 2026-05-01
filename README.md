# Arch Linux Bluetooth Headset Mic Fix (PipeWire / WirePlumber)

This repo is about an issue I've had with my bluetooth headset on my Arch puter for a while, and how I finally managed to fix it.

---

## The Problem

The problem is that Bluetooth earphones in Arch (and most other Linux distros) connect in A2DP mode (great audio but no microphone support) and it gets sorta tricky switching to HSP/HFP for mic input.

---

## Why this happens

**Bluetooth headsets have two mutually exclusive audio profiles:**

| Profile | Audio quality | Microphone support | Use case |
|---------|---------------|------------|----------|
| A2DP (Advanced Audio Distribution Profile) | High | No | Music, videos (listening) |
| HSP/HFP (Headset/Hands-Free) | Low (telephone quality) | Yes | Calls, meetings, recording (anything that requires mic input) |

> PipeWire defaults to A2DP for high-quality sound. So, to use the mic, we must switch to HSP/HFP, but that switch often fails. While WirePlumber can auto‑switch when an app requests the mic, sometimes it doesn't work.

---

## The quick fix I figured out (using manual commands)

First, check the current profile to see what mode the headset is in:

```bash
pactl list cards | grep -E "bluez_card|Active Profile:"
```

> [!NOTE]  
> We gotta replace the `AB_CD_EF_GH_IJ_KL`/`AB:CD:EF:GH:IJ:KL` with our headset's MAC (can be found via `pactl list cards short | grep bluez`) for the commands provided below.

```bash
# 1. Switch to HSP/HFP (CVSD codec, most compatible)
pactl set-card-profile bluez_card.AB_CD_EF_GH_IJ_KL headset-head-unit-cvsd
    
# 2. Unmute the microphone source
pactl set-source-mute bluez_input.AB:CD:EF:GH:IJ:KL 0
    
# 3. Set volume to 80% (or any percentage, really)
pactl set-source-volume bluez_input.AB:CD:EF:GH:IJ:KL 80%
    
# 4. Test the mic (record, Ctrl+C, then play back)
parecord --format=s16le --rate=44100 --channels=1 /tmp/test.raw
paplay --format=s16le --rate=44100 --channels=1 /tmp/test.raw
```

To switch back to high‑quality A2DP after using the mic:

``` bash
pactl set-card-profile bluez_card.AB_CD_EF_GH_IJ_KL a2dp-sink
```

---

## Making Things Easier

### Option A: Using Shell Aliases

In `~/.bashrc` or `~/.zshrc`:

```bash
alias btmic='pactl set-card-profile $(pactl list cards short | grep bluez | cut -f2) headset-head-unit-cvsd && pactl set-source-mute $(pactl list sources short | grep bluez_input | cut -f2) 0 && pactl set-source-volume $(pactl list sources short | grep bluez_input | cut -f2) 80%'

alias bta2dp='pactl set-card-profile $(pactl list cards short | grep bluez | cut -f2) a2dp-sink'
```

So, when mic's needed -> type `btmic`. When listening to something and there's no use of the mic -> `bta2dp`. 

### Option B: WirePlumber auto‑switch (one-time)

```bash
wpctl settings --save bluetooth.autoswitch-to-headset-profile true
```

To make this permanent across reboots without `wpctl`, create `~/.config/wireplumber/wireplumber.conf.d/51-bluetooth-policy.conf` with:

```conf
wireplumber.settings = {
    bluetooth.autoswitch-to-headset-profile = true
}
```

### Option C: udev rule (runs on connection)

Create a script:
```bash
sudo tee /usr/local/bin/bt-headset-mic << 'EOF'
#!/bin/bash
sleep 2
export PULSE_RUNTIME_PATH=/run/user/$(id -u)/pulse
pactl set-card-profile "$(pactl list cards short | grep bluez | cut -f2)" headset-head-unit-cvsd
pactl set-source-mute "$(pactl list sources short | grep bluez_input | cut -f2)" 0
pactl set-source-volume "$(pactl list sources short | grep bluez_input | cut -f2)" 80%
EOF
sudo chmod +x /usr/local/bin/bt-headset-mic
```

Then create a udev rule (triggers on any Bluetooth audio device):
```bash
sudo tee /etc/udev/rules.d/99-bt-mic.rules << 'EOF'
ACTION=="add", SUBSYSTEM=="bluetooth", ENV{DEVTYPE}=="link", RUN+="/usr/local/bin/bt-headset-mic"
EOF
sudo udevadm control --reload-rules
```

---

## References

- **Arch Wiki:** [Bluetooth headset](https://wiki.archlinux.org/title/Bluetooth_headset) and [PipeWire](https://wiki.archlinux.org/title/PipeWire) pages (mainly) really helped.
- **Man pages:** `man pactl`, `man wpctl` (mainly).

---

## Author

Saptaparno Chakraborty

---

