# Raspberry Pi 5 — Direct SSH

How to reach a Raspberry Pi 5 over SSH **without a router or DHCP server** —
by connecting the Pi directly to your computer with a single Ethernet cable
(or over Wi‑Fi / USB, covered at the end). Useful for headless setup,
field work, or a lab bench with no network.

---

## 1. Enable SSH before first boot

SSH is disabled by default on Raspberry Pi OS. Enable it when you flash the
card, so the Pi comes up reachable.

**Raspberry Pi Imager** (recommended):

1. Choose OS and storage, then click the **gear / Edit Settings** icon.
2. Set a **hostname** (e.g. `raspberrypi`).
3. Under **Services**, tick **Enable SSH** and choose either a password or
   **public‑key authentication** (paste your `~/.ssh/id_ed25519.pub`).
4. Set the **username** (defaults are no longer shipped — pick one, e.g. `pi`).
5. Write the card.

**Manual method** (any imager): after flashing, mount the card's `bootfs`
partition and create an empty file named `ssh`:

```bash
touch /Volumes/bootfs/ssh          # macOS
# or
touch /media/$USER/bootfs/ssh      # Linux
```

To also preset the user, add a `userconf.txt` file with
`username:encrypted-password` (generate the hash with `openssl passwd -6`).

---

## 2. Connect the cable

Plug one Ethernet cable from your computer straight into the Pi's Ethernet
port. The Pi 5 (like all modern Pis) has **Auto‑MDIX**, so a normal
straight‑through cable works — no crossover cable needed.

Power on the Pi and give it ~30 seconds to boot.

---

## 3. Get an IP address on the link

With no DHCP server on the cable, both ends must agree on addressing. Two
easy options:

### Option A — mDNS / hostname (simplest)

Raspberry Pi OS advertises itself over mDNS as `<hostname>.local`. If your
computer has mDNS (macOS built‑in; Linux via `avahi-daemon`; Windows 10+
built‑in), you can often connect straight away once link‑local addressing
kicks in:

```bash
ssh pi@raspberrypi.local
```

### Option B — link‑local / static addresses (always works)

If `.local` resolution fails, assign addresses manually. Both machines just
need to be in the same subnet.

**On your computer** (pick the right interface name):

```bash
# Linux
sudo ip addr add 192.168.50.1/24 dev eth0
sudo ip link set eth0 up

# macOS: System Settings → Network → Ethernet →
#   Configure IPv4: Manually, IP 192.168.50.1, Mask 255.255.255.0
```

**On the Pi**, either rely on IPv4 link‑local (169.254.x.x, automatic on both
ends) and scan for it:

```bash
# from your computer, find the Pi on the link
ping -c1 raspberrypi.local            # if mDNS works
sudo nmap -sn 192.168.50.0/24         # or scan the subnet you chose
ip neigh                              # show discovered neighbours
```

…or set a static IP on the Pi. On Raspberry Pi OS Bookworm (NetworkManager):

```bash
sudo nmcli con mod "Wired connection 1" \
  ipv4.addresses 192.168.50.2/24 ipv4.method manual
sudo nmcli con up "Wired connection 1"
```

Then:

```bash
ssh pi@192.168.50.2
```

---

## 4. First login and hardening

```bash
ssh pi@raspberrypi.local
```

Once in, switch to key‑only auth if you started with a password:

```bash
# from your computer
ssh-copy-id pi@raspberrypi.local
```

Then disable password login on the Pi (`/etc/ssh/sshd_config`):

```
PasswordAuthentication no
```

```bash
sudo systemctl restart ssh
```

Add a `~/.ssh/config` entry on your computer so you never type the details
again. Run this on your computer (adjust `HostName`/`User` to match your Pi):

```bash
cat >> ~/.ssh/config << 'EOF'

Host pi5
  HostName 192.168.68.101
  User radim
  IdentityFile ~/.ssh/id_ed25519
EOF
chmod 600 ~/.ssh/config
```

The `chmod 600` matters — SSH ignores a config file that others can read.

Now just `ssh pi5`.

---

## 5. Sharing your internet with the Pi (optional)

A directly‑connected Pi has no route to the internet. To let it reach the
internet through your computer:

- **macOS:** System Settings → General → Sharing → **Internet Sharing**,
  share from Wi‑Fi to the Ethernet interface.
- **Linux:** enable IP forwarding and NAT:
  ```bash
  sudo sysctl -w net.ipv4.ip_forward=1
  sudo iptables -t nat -A POSTROUTING -o wlan0 -j MASQUERADE
  ```
  (Replace `wlan0` with your upstream interface.)

---

## Alternatives to a direct cable

| Method            | How the Pi is reached                                   |
| ----------------- | ------------------------------------------------------- |
| **Wi‑Fi**         | Preset SSID/password in Imager, then `ssh pi@<host>.local` |
| **USB gadget**    | Not supported on Pi 5 (no USB‑OTG device port like the Zero) |
| **Serial console**| USB‑UART adapter on GPIO 14/15, then `screen /dev/ttyUSB0 115200` |

---

## Troubleshooting

| Symptom                                   | Fix                                                            |
| ----------------------------------------- | ------------------------------------------------------------- |
| `ssh: Could not resolve hostname …local`  | mDNS not working — use the IP directly (Option B).            |
| `Connection refused`                      | SSH not enabled — re‑flash with SSH on, or add the `ssh` file. |
| `No route to host`                        | Ends are on different subnets — check `ip addr` on both.      |
| `Permission denied (publickey)`           | Wrong/absent key — verify `IdentityFile`, or re‑run `ssh-copy-id`. |
| Pi not found by scan                      | Give it more time to boot; confirm the link LED is on.        |
